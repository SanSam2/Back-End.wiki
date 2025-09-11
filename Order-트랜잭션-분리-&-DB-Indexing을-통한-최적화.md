## 결제 트랜잭션의 분리 ##

앞서, 보상로직을 만들게 되며, 결제의 경우, 자연스럽게 트랜잭션 분리가 일어나게 되었습니다. 
이전의 트랜잭션 범위는 아래와 같았습니다.
<img width="799" height="337" alt="image" src="https://github.com/user-attachments/assets/8bcb48a1-4784-498c-8c3b-7eec45ea099a" />


하지만, 결제 실패에 대한 보상처리를 생각하게 되며 아래와 같이 변경하게 되었습니다.
<img width="811" height="351" alt="image" src="https://github.com/user-attachments/assets/f3040477-8082-4179-b38d-8799e3ce6a0b" />

결제에 대해서 외부 API 호출부를 먼저 분리하게 되었고 자연스럽게 DB Write하게 되는 부분만 따로 Transactional하게 분리하게 되었습니다.

그러나, 여전히 Order의 경우, 하나의 큰 트랜잭션으로 묶여있게 되었고 이는 아래와 같은 문제를 일으켰습니다.

## 맞닥뜨리게된 HikariCP ConnectionPoolError ##

로컬에서 jar파일로 빌드한 후, Docker로 감싸서 배포 후 진행해본 테스트에서 나오게 된 결과입니다.
![image.png](attachment:c6c5c699-3d4f-4335-ba0b-fdebf4633012:image.png)

<img width="640" height="514" alt="image" src="https://github.com/user-attachments/assets/bf7be874-ab65-407c-84b6-0e3ab6e4c892" />

위 HikariCP 에러가 발생하게 된 이유는 딱 3가지였습니다.
1. Order의 너무 긴 트랜잭션으로 인한, 반납이 되지 않은 문제
2. HikariCP 설정을 건드리지 않았기에 Pool의 크기 문제 (당시 Hikari Pool사이즈는 10이었습니다...)
3. DB 내부에서 받는 쓰레드의 수량으로 인한 DB 문제 (Max_used_connections는 152였습니다.)

HikariCP를 늘린다고 해도, 대기열만 늘어나게 만드는 것일 뿐이지 어플리케이션 내부에서는 결국 시간을 잡아먹을대로 잡아먹는 상황이라는 생각이 들어
우선적으로 트랜잭션의 범위 분리부터 시작하였습니다.

## OrderTransaction 분리 여정기 ##
Order트랜잭션의 경우 주문에 대한 검증, 읽기, 쓰기가 모두 하나의 트랜잭션 범위 내부에 있게 되는데 이렇게 되면 다음과 같은 문제가 발생됩니다.
1. 주문 검증 / 재고 차감 / 주문서 DB Write / 주문서 정보에 대한 응답처리 중 하나라도 실패하게 되면, 주문 자체가 전체 롤백이됩니다.
    (즉, 주문서 정보에 대해서 응답 나가는 도중에 에러가 발생하게 되더라도 전체 롤백이 되는 굉장히 비효율적인 과정이었습니다.)
2. 트랜잭션의 범위 자체가 길기 때문에, 동시에 수많은 요청이 들어오게 될 경우에 잡아먹는 쓰레드의 수량이 많아지게 되고, 반납까지 시간이 굉장히 오래걸리는 문제가 발생됩니다.

위와 같은 문제를 해결하기 위해, 어떻게 나눌 수 있을지에 대해서 고민하게 되었습니다. 

우선, DB에 쓰는 시간이 가장 오래걸리게될 것 같다 생각하여 아래처럼 분리하여 봤습니다.
<img width="764" height="259" alt="image" src="https://github.com/user-attachments/assets/9ba331de-2e6c-4008-8fd7-26b79bc6144e" />

더 이상 분리할 수 있는 부분이 없을까에 대해 고민하다가 재고 차감의 경우, DB에 쓰는 로직이기에 재고차감도 DB Write Transaction에 들어가게 됩니다.
주문 검증의 경우 DB에서 읽는 로직이 대부분이기에 그럼 DB Read Transaction과 DB Write Transaction을 나누면 어떻게 될까에 대해 고민하기 시작합니다.
결과적으로 아래와 같이 Transaction의 범위를 나눌 수 있었습니다.

<img width="782" height="360" alt="image" src="https://github.com/user-attachments/assets/521bff90-94bc-450a-bdcd-f4ea6882d5c7" />

그렇게 나눠놓고 VUser 1500명까지 (피크테스트 RamUp 쓰레드 사용, 순간적으로 피크타임에 1500명으로 VUser 갑자기 증가) 테스트를 진행해본 결과, HikariError는  터지지 않았습니다.

## DB Indexing으로 응답속도 해결하기 ##

<img width="1225" height="407" alt="hikariError해결후나온Error" src="https://github.com/user-attachments/assets/1f101e3b-a937-4f3f-b076-814cb6ed8c1c" />


그러나, 위 사진에서 보는 것과 같이 에러는 발생되고 있었습니다.
ReadTimeOutError가 NGrinder Agent에서 발생한 것입니다. 당시 ReadTimeOut시간 설정은 30초였는데 30초안에 응답이 안오고 있어 병목을 확인해서 해결해야했습니다.

AOP를 전부 찍어본 결과, 아래와 같은 병목을 발견할 수 있었습니다.

END : execution(TossPaymentResponse org.example.sansam.payment.service.PaymentService.confirmPayment(TossPaymentRequest)) 7329ms

Payment를 확인하여 승인시키는데 7초가 소요되고 있었습니다.
내부 로그를 다 찍어본 결과
2025-09-05T17:50:45.109+09:00 ERROR 66321 --- [SanSam] [0-8080-exec-117] o.e.s.payment.service.PaymentService     : orderNumber로 order를 조회해오기 = 2550

OrderNumber 조회에만 2.5초가 걸리는 상황이었습니다.
조회의 기준인 orderNumber에 인덱스가 걸려있지 않아, DB단에서 풀스캔을 돌게되어 위와 같은 에러가 발생한 것을 확인할 수 있습니다.

OrderNumber의 생성은 날짜와 시간 + UUID를 섞어 만들어 겹치지 않는 OrderNumber를 만들어놓은 상황인지라
아래의 SQL 쿼리문으로 인덱스 설정을 해주었습니다.
'''mysql
ALTER TABLE orders
    ADD UNIQUE KEY uk_orders_order_number (order_number)
    , ALGORITHM=INPLACE, LOCK=NONE;
'''

이후 총 소요시간을 확인해본 결과, 
2025-09-05T18:34:12.483+09:00 ERROR 67861 --- [SanSam] [0-8080-exec-184] o.e.s.payment.service.PaymentService     : orderNumber로 order를 조회해오기 = 703
END : execution(TossPaymentResponse org.example.sansam.payment.service.PaymentService.confirmPayment(TossPaymentRequest)) 3038ms

주문번호로 주문을 조회해 오는데에 걸리는 시간 0.7초 (최대로 걸린시간 측정),
결제 승인하는데에 걸리는 총 시간 3초 (최대로 찍힌 confirmPayment AOP)가 걸리는 것을 확인할 수 있습니다.

<img width="1226" height="424" alt="DBIndexing이후" src="https://github.com/user-attachments/assets/158fed53-00f2-4e79-bb21-fb639118e2a5" />

VUser 3000명일때까지 무난하게 잘 버티는 것을 확인할 수 있습니다. (똑같이, Docker위에서 jar파일로 돌아가고 있으며, 10초부터 한번에 VUser를 3000명으로 찍는 Ram-up을 사용하였습니다.)

Ngrinder의 경우 최대 VUser 수가 3000명이었기에 K6로 변경하여 피크테스트를 진행하기로 하였습니다.