### **결제 트랜잭션의 분리**

앞서, 보상로직을 만들게 되며, 결제의 경우, 자연스럽게 트랜잭션 분리가 일어나게 되었습니다. 이전의 트랜잭션 범위는 아래와 같았습니다.

<img width="1598" height="674" alt="image" src="https://github.com/user-attachments/assets/f6092584-2877-4561-bee9-46bf74457504" />
--
하지만, 결제 실패에 대한 보상처리를 생각하게 되며 아래와 같이 변경하게 되었습니다. 
<img width="1622" height="702" alt="image" src="https://github.com/user-attachments/assets/05d63ded-0035-4f7f-994c-428a0f7b0e60" />

결제에 대해서 외부 API 호출부를 먼저 분리하게 되었고 자연스럽게 DB Write하게 되는 부분만 따로 Transactional하게 분리하게 되었습니다.
그러나, 여전히 Order의 경우, 하나의 큰 트랜잭션으로 묶여있게 되었고 이는 아래와 같은 문제를 일으켰습니다.
--
### **HikariCP ConnectionPoolError**

테스트 환경 : Docker에서 순수 jar파일 배포 
VUser : 400명
Ramp-up : 5분

<img width="1280" height="1028" alt="image" src="https://github.com/user-attachments/assets/cfea929f-1911-4150-8bdc-49041564e44d" />

제가 생각을 해 본 HikariCP 에러가 발생하게 된 이유는 딱 3가지였습니다.

1. Order의 너무 긴 트랜잭션으로 인한, 반납이 되지 않은 문제
2. HikariCP 설정을 건드리지 않았기에 Pool의 크기 문제 (당시 Hikari Pool사이즈는 10이었습니다...)
3. DB 내부에서 받는 쓰레드의 수량으로 인한 DB 문제 (Max_used_connections는 152였습니다.)

HikariCP를 늘린다고 해도, 대기열만 늘어나게 만드는 것일 뿐이지 어플리케이션 내부에서는 결국 시간을 잡아먹을대로 잡아먹는 상황이라는 생각이 들어 우선적으로 트랜잭션의 범위 분리부터 시작하였습니다.

--

### **OrderTransaction 분리 여정기**

Order트랜잭션의 경우 주문에 대한 검증, 읽기, 쓰기가 모두 하나의 트랜잭션 범위 내부에 있게 되는데 이렇게 되면 다음과 같은 문제가 발생됩니다.

1. 주문 검증 / 재고 차감 / 주문서 DB Write / 주문서 정보에 대한 응답처리 중 하나라도 실패하게 되면, 주문 자체가 전체 롤백이됩니다. (즉, 주문서 정보에 대해서 응답 나가는 도중에 에러가 발생하게 되더라도 전체 롤백이 되는 굉장히 비효율적인 과정이었습니다.)
2. 트랜잭션의 범위 자체가 길기 때문에, 동시에 수많은 요청이 들어오게 될 경우에 잡아먹는 쓰레드의 수량이 많아지게 되고, 반납까지 시간이 굉장히 오래걸리는 문제가 발생됩니다.

위와 같은 문제를 해결하기 위해, 어떻게 나눌 수 있을지에 대해서 고민하게 되었습니다.
우선, DB에 쓰는 시간이 가장 오래걸리게될 것 같다 생각하여 아래처럼 분리하게 되었습니다.

<img width="1528" height="518" alt="image" src="https://github.com/user-attachments/assets/d2c4c42f-6baa-49c6-aeb7-a772ca020bec" />

더 이상 분리할 수 있는 부분이 없을까에 대해 고민
-> 재고 차감의 경우, DB에 쓰는 로직이기에 재고차감도 DB Write Transaction에 들어가게 됩니다. 
주문 검증의 경우 DB에서 읽는 로직이 대부분이기에 그럼 DB Read Transaction과 DB Write Transaction을 나누면 어떻게 될까에 대해 고민하기 시작합니다. 
결과적으로 아래와 같이 Transaction의 범위를 나눌 수 있었습니다.

### **최종 분리**
<img width="1564" height="720" alt="image" src="https://github.com/user-attachments/assets/2d8411cc-9a59-4671-835e-51161def2fc7" />

--
### **DB Indexing으로 응답속도 해결하기**

![image.png](attachment:23147f36-fcc7-418f-9bf3-c7fc90365ac6:image.png)

(Ngrinder로 테스트를 진행했을때 나온 결과는 위와 같습니다.)
ReadTimeOutError가 NGrinder Agent에서 발생한 것입니다. 
당시 ReadTimeOut시간 설정은 30초였는데 30초안에 응답이 안오고 있어 문제가 발생하였습니다.

AOP를 전부 찍어본 결과, 아래와 같은 병목을 발견할 수 있었습니다.

```java
END : execution(TossPaymentResponse org.example.sansam.payment.service.PaymentService.confirmPayment(TossPaymentRequest)) 7329ms
```

Payment를 확인하여 승인시키는데 7초가 소요되고 있었습니다. 
내부 로그를 다 찍어본 결과 아래와 같았습니다.

```java
2025-09-05T17:50:45.109+09:00 ERROR 66321 --- [SanSam] [0-8080-exec-117] o.e.s.payment.service.PaymentService : orderNumber로 order를 조회해오기 = 2550
```

OrderNumber 조회에만 2.5초가 걸리는 상황이었습니다. 
조회의 기준인 orderNumber에 인덱스가 걸려있지 않아, DB에서 풀스캔을 돌게되어 위와 같은 에러가 발생한 것을 확인할 수 있습니다.

OrderNumber의 생성은 날짜와 시간 + UUID를 섞어 만들어 겹치지 않는 OrderNumber를 만들어놓은 상황인지라 아래의 SQL 쿼리문으로 인덱스 설정을 해주었습니다.
```sql
ALTER TABLE orders ADD UNIQUE KEY uk_orders_order_number (order_number) , ALGORITHM=INPLACE, LOCK=NONE; 
```

이후 총 소요시간을 확인해본 결과, 
```sql
2025-09-05T18:34:12.483+09:00 ERROR 67861 --- [SanSam] [0-8080-exec-184] o.e.s.payment.service.PaymentService : orderNumber로 order를 조회해오기 = 703 END : execution(TossPaymentResponse org.example.sansam.payment.service.PaymentService.confirmPayment(TossPaymentRequest)) 3038ms
```

주문번호로 주문을 조회해 오는데에 걸리는 시간 0.7초 (최대로 걸린시간 측정), 결제 승인하는데에 걸리는 총 시간 3초 (최대로 찍힌 confirmPayment AOP)가 걸리는 것을 확인할 수 있습니다.

<img width="2048" height="708" alt="image" src="https://github.com/user-attachments/assets/732f37f1-c716-42fa-ad93-efe78cf85052" />

위 테스트는 3,000명 VUser가 Ramp-Up으로 순차 투입 각자 1~수회 요청하고 종료하는 테스트입니다.
위 결과를 해석해보면, 서버가 돌아가고는 있으나 아래와 같은 문제를 발견할 수 있습니다.
- 평균 응답시간 약 26초
- 터지기 직전까지 버티다 queue에 쌓인 테스트
- 과연 정말 VUser 3,000명사용자가 동시에 지속적으로 요청을 보내는 상황을 재현하고 있는가?

동일한 수치 설정에도 불구하고 실제 생성되는 부하의 형태가 기대와 다르다는 점을 확인했다.
nGrinder의 부하 모델은 기본적으로 Closed Model입니다. 스크립트를 실행하고 요청이 끝날 때까지 대기한 뒤 다시 다음 요청을 수행하는 구조입니다.
즉, 응답 시간이 길어질수록 요청 발생 속도는 자동으로 감소하게 됩니다. 동시 사용자 수는 유지되지만, 실제 트래픽 압박은 점점 약해지는 형태인 것입니다.
의도치 않게 서버 보호 시나리오와 유사한 테스트 결과를 만들어낸 것입니다.

허나, 제가 원하는 부하모델은 Open Model에 해당하기에 K6로의 테스트 툴 변경을 결정하게 되었습니다. 
k6에서는 constant-arrival-rate, ramping-arrival-rate 시나리오를 통해 Open Model 기반 부하를 명시적으로 구성할 수 있습니다.
즉, 실제 트래픽 유입 상황을 훨씬 현실에 가깝게 재현 가능하기에 K6로 테스트 툴을 변경하였습니다.