### **결제 트랜잭션 분리와 성능 병목 개선 과정**

보상 로직을 도입하면서, 결제 플로우 전반에 대한 재검토가 필요해졌습니다.
특히 결제는 외부 PG API 호출이 포함되기 때문에, 기존과 같이 하나의 큰 트랜잭션으로 묶는 구조는 위험하다고 판단했습니다.

---
### **기존 결제 트랜잭션 구조**
초기 결제 플로우는 다음과 같이 구성되어 있었습니다.

- 주문 검증
- 재고 차감
- 결제 승인 요청 (외부 PG API)
- 주문/결제 정보 DB 저장
- 응답 반환

이 모든 과정이 하나의 트랜잭션 범위에 포함되어 있었습니다.

<img width="1598" height="674" alt="image" src="https://github.com/user-attachments/assets/f6092584-2877-4561-bee9-46bf74457504" />

**문제점**

- 외부 API 호출이 지연되면 트랜잭션 전체가 길어짐
- 하나의 단계라도 실패하면 주문 전체가 롤백
- 트랜잭션 동안 DB 커넥션이 오래 점유됨
특히 결제 실패 보상 로직을 고려하게 되면서, 외부 API 호출을 트랜잭션 안에 포함하는 구조는 더 이상 적절하지 않다고 판단했습니다.

---
### **1차 개선 – 결제 외부 API 호출 분리**

첫 번째로, 결제 승인에 대한 외부 API 호출을 DB 트랜잭션과 명확히 분리했습니다.

- 외부 API 호출: 트랜잭션 외부
- DB Write(결제 상태 반영): 트랜잭션 내부
<img width="1622" height="702" alt="image" src="https://github.com/user-attachments/assets/05d63ded-0035-4f7f-994c-428a0f7b0e60" />
이로 인해 결제 실패 시 보상 로직을 구성하기 훨씬 수월해졌지만, 여전히 Order 트랜잭션은 과도하게 큰 범위를 가지고 있었습니다.
--
### **문제 발생 – HikariCP Connection Pool Exhaustion**

해당 구조에서 부하 테스트를 진행하던 중,
다음과 같은 HikariCP ConnectionPool 에러를 확인했습니다.

환경: Docker에서 JAR 직접 실행
VUser: 400명
Ramp-up: 5분

<img width="1280" height="1028" alt="image" src="https://github.com/user-attachments/assets/cfea929f-1911-4150-8bdc-49041564e44d" />

**원인에 대한 가설**

당시 발생한 문제에 대해 다음 세 가지 원인을 가설로 설정했습니다.

1. Order 트랜잭션이 너무 길어 커넥션이 장시간 반납되지 않음
2. HikariCP 기본 설정 유지(당시 Pool Size = 10)
3. DB 내부에서 허용 가능한 동시 커넥션 수 대비 과도한 요청 (Max_used_connections ≈ 152)

하지만 단순히 HikariCP 풀 사이즈를 늘리는 것은 대기열을 늘리는 임시방편일 뿐, 트랜잭션이 길다는 근본적인 문제를 해결하지 못한다고 판단했습니다.
이에 따라, 가장 먼저 트랜잭션 범위 자체를 줄이는 작업에 착수했습니다.

---

### **OrderTransaction 분리 여정기**

**기존 문제 분석**

Order 트랜잭션은 다음의 모든 작업을 포함하고 있었습니다.
- 주문 검증
- 재고 차감
- 주문서 DB 저장
- 응답 데이터 생성

이 구조에서 발생하는 문제는 명확했습니다.

1. 응답 생성 중 에러가 발생해도 전체 주문이 롤백
2. 트랜잭션 범위가 길어질수록
    - 점유 스레드 수 증가
    - DB 커넥션 반납 지연
    - Pool 고갈 위험 증가
---
### **1차 분리 – DB Write 중심 분리**

우선 DB Write가 가장 무거운 작업이라고 판단하여, 다음과 같이 분리했습니다.

<img width="1528" height="518" alt="image" src="https://github.com/user-attachments/assets/d2c4c42f-6baa-49c6-aeb7-a772ca020bec" />

그러나 재고 차감 또한 DB Write에 해당하고, 주문 검증 단계는 대부분 DB Read라는 점에서
Read와 Write를 더 명확히 분리할 수 있겠다는 판단이 들었습니다.


### **최종 분리 – Read / Write 트랜잭션 분리**
최종적으로 트랜잭션 범위를 아래와 같이 정리했습니다.

<img width="1564" height="720" alt="image" src="https://github.com/user-attachments/assets/2d8411cc-9a59-4671-835e-51161def2fc7" />

Read Transaction
- 주문 검증
- 상품/재고 상태 조회

Write Transaction
- 재고 차감
- 주문/결제 상태 변경

외부 결제 API 호출: 트랜잭션 외부

이를 통해 트랜잭션 점유 시간 단축, DB 커넥션 반환 시점 앞당김, HikariCP 풀 고갈 위험 완화라는 효과를 얻을 수 있었습니다.

---
### **추가 병목 발견 – DB 인덱싱 문제**
트랜잭션 구조를 개선한 이후에도, nGrinder 기반 테스트에서 ReadTimeoutError가 다시 발생했습니다.
<img width="2450" height="814" alt="image" src="https://github.com/user-attachments/assets/028dd3ca-ebfd-4823-94e1-ba2057642b9e" />


(Ngrinder로 테스트를 진행했을때 나온 결과는 위와 같습니다.)
당시 설정된 Read Timeout은 30초였으며, 그 안에 응답이 완료되지 않아 에러가 발생했습니다.

AOP 로그를 통해 병목 구간을 추적한 결과, 다음 코드에서 비정상적으로 긴 시간이 소요되는 것을 확인했습니다.

```java
END : execution(TossPaymentResponse org.example.sansam.payment.service.PaymentService.confirmPayment(TossPaymentRequest)) 7329ms
```

세부 로그를 확인한 결과:

```java
2025-09-05T17:50:45.109+09:00 ERROR 66321 --- [SanSam] [0-8080-exec-117] o.e.s.payment.service.PaymentService : orderNumber로 order를 조회해오기 = 2550
```

OrderNumber 조회에만 2.5초가 걸리는 상황이었습니다. 

**원인**
주문 조회 조건인 order_number 컬럼에 인덱스가 존재하지 않아 Full Table Scan이 발생하고 있었습니다.

---
### **조치 – OrderNumber 인덱싱**

order_number 는 날짜 + 시간 + UUID 기반으로 생성되며 전역적으로 유니크함이 보장되는 값이었습니다.
이에 따라 다음과 같이 Unique Index를 추가했습니다.

```sql
ALTER TABLE orders ADD UNIQUE KEY uk_orders_order_number (order_number) , ALGORITHM=INPLACE, LOCK=NONE; 
```

이후 총 소요시간을 확인해본 결과, 
```sql
2025-09-05T18:34:12.483+09:00 ERROR 67861 --- [SanSam] [0-8080-exec-184] o.e.s.payment.service.PaymentService : orderNumber로 order를 조회해오기 = 703 END : execution(TossPaymentResponse org.example.sansam.payment.service.PaymentService.confirmPayment(TossPaymentRequest)) 3038ms
```

**개선 결과**
- orderNumber 조회: 최대 0.7초
- 결제 승인 전체 처리 시간: 최대 3초 내외로 단축

---
### **부하 테스트 결과 해석과 한계 인식 (nGrinder)**

<img width="2048" height="708" alt="image" src="https://github.com/user-attachments/assets/732f37f1-c716-42fa-ad93-efe78cf85052" />

위 테스트는 3,000명 VUser가 Ramp-Up으로 순차 투입 각자 1~수회 요청하고 종료하는 테스트입니다.
위 결과를 해석해보면, 서버가 돌아가고는 있으나 아래와 같은 문제를 발견할 수 있습니다.
- 평균 응답시간 약 26초
- 터지기 직전까지 버티다 queue에 쌓인 테스트
- 과연 정말 VUser 3,000명사용자가 동시에 지속적으로 요청을 보내는 상황을 재현하고 있는가?

조사 결과, 마지막 질문에 대한 답은 nGrinder의 부하 모델 특성 때문이었습니다.

---
### **nGrinder 한계와 K6로의 전환**

nGrinder는 기본적으로 Closed Model을 사용합니다.

요청 → 응답 대기 → 다음 요청

응답이 느려질수록 요청 발생률은 자동으로 감소합니다.

즉, 결과적으로 서버가 느려질수록 부하가 자연스럽게 완화되는 서버 보호 시나리오와 유사한 테스트가 수행되고 있었습니다.
그러나 이번 테스트의 목적은 동시에 지속적으로 요청이 유입되는 환경(Open Model) 재현이었기 때문에, 부하 모델 자체를 바꿀 필요가 있었습니다.

이에 따라, constant-arrival-rate, ramping-arrival-rate 와 같은 시나리오로 Open Model 부하를 명확히 구성할 수 있는 K6로 테스트 툴을 전환했습니다.