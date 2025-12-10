**Prometheus + Grafana + K6 + InfluxDB를 사용한 테스트 그리고 병목 확인을 위한 Jaeger 사용**

위에서 소개한 스택을 사용하여, 피크테스트를 진행하게 되었습니다. 

테스트 환경 : Docker위 Jar파일
피크 테스트 : 이전에 가벼운 스모크 테스트를 진행하여 급격한 부하 방지
시나리오 : (e2e) 주문 -> 1s sleep -> 결제 -> MockAPI 요청받고 1s sleep -> 응답

**피크테스트 이전 스모크 테스트를 진행하며 Jaeger에서 발견한 병목(feat. DB Indexing)**
**멱등성보장 : 같은 paymentKey면 기존 결과 반환**

```java
    Payments existing = paymentsRepository.findByPaymentKey(normalizePayment.paymentKey()).orElse(null);
    if (existing != null)
        return paymentMapper.toTossPaymentResponse(existing);
```
<img width="1620" height="57" alt="상대적병목Indexing" src="https://github.com/user-attachments/assets/7282203d-ba9a-4721-8f88-471c09fc10e5" />

Jaeger Trace 상에서 전체 요청 흐름 중, paymentKey 조회 구간이 상대적으로 가장 긴 지연 구간으로 관측되었습니다.
절대적인 쿼리 비용은 크지 않았지만, 동시 요청 환경에서 반복적으로 호출되며 병목 지점으로 작용할 가능성이 있다고 판단하였습니다.

--
### **VUser 500명으로 500명이 동시에 주문 ~ 결제까지 한번에 피크테스트**

<img width="2286" height="834" alt="image" src="https://github.com/user-attachments/assets/b14afe68-d960-4307-9da9-3782218540df" />

sleep 구간(요청 의도적 대기)을 고려하더라도, 실제 비즈니스 로직 처리 시간만으로도 목표 응답시간(2~3초)을 크게 초과하고 있었음을 확인했습니다.

-- 
### **1차 HikariCP 튜닝**

Transaction의 범위 분리에서는 건드릴 수 있는 부분에 대해서는 다 건드렸기에, HikariCP 튜닝을 진행하게 되었습니다. 
HikariCP는 아래와 같이 튜닝하는 과정을 거치게 되었습니다.

우선,maximum-pool-size: 30, connection-timeout: 30000, idle-timeout: 600000, max-lifetime: 1800000, keepalive-time: 300000로 설정하였습니다.

근거는 아래와 같습니다.

1. Hikari CP를 늘리기만 한다고 좋은 것은 아니다. (HikariCP가 아무리 많이 늘어난다고 하더라도 결국에는 대기열이 늘어나는 임시방편일 뿐이다.)
2. idle 상태에서 DB 또는 네트워크 레벨의 커넥션 종료로 인해 예기치 않게 풀 내부 커넥션이 무효화되는 상황을 최소화하고자 idle-timeout, max-lifetime, keepalive-time을 함께 고려하여 설정하였습니다.

<img width="2992" height="850" alt="image" src="https://github.com/user-attachments/assets/ef8a0f0b-b351-4df0-a2f8-f01b92315566" />

VUser 500명까지는 p95(95%가 처리되는데에 걸리는 시간) 수치가 9.79s로 상당히 여유로운 편임을 확인할 수 있습니다. 
이후, VUser 600명을 진행해본 결과는 아래와 같습니다.

<img width="2306" height="830" alt="image" src="https://github.com/user-attachments/assets/3c051c1b-4c30-48f6-94b5-1404fbb54b67" />

테스트 결과상으로 보기에도, HTTP_req_duration(p95)의 수치가 15.31s로 15초가 넘어가게 되는 것을 확인할 수 있습니다. 
또한 Max 수치는 18.11s로 아주 느려지는 것을 확인할 수 있었습니다.

--
### **2차 HikariCP 튜닝**

MaximumPoolSize만 40으로 늘린 후, 다시 테스팅을 진행해보았습니다.
<img width="2704" height="850" alt="image" src="https://github.com/user-attachments/assets/7b7ef15e-b34b-4004-8f74-4c4d7544faff" />
동일하게 VUser 600명으로 진행하였습니다. 

보시는 바와 같이, P95가 14.55s 정도로 나름 개선된 수치를 보이기는했으나, 큰 개선이 되지 않는 점을 확인할 수 있습니다. 
커넥션 풀 확장은 일시적으로 대기열을 흡수할 수는 있으나, 트랜잭션 처리 시간 자체가 개선되지 않는 이상 응답 지연 문제의 근본적인 해결책이 될 수 없다는 점을 확인하였습니다.

--
위 과정을 진행해보며, 전체 어플리케이션이 돌아가는 흐름에 대해 이해할 수 있었습니다.

1. 요청이 수신되면 Tomcat의 작업스레드가 하나의 요청을 잡고 서블릿 필터체인 -> DispatcherServlet으로 진입하게 됩니다.
2. 컨트롤러에 진입하게 되는데 이때, RestController가 실행됩니다.
3. 서비스 계층에 진입하면서 트랜잭션 AOP 프록시를 통해 Transaction이 시작되고, 해당 트랜잭션 범위 내에서 HikariCP로부터 커넥션을 대여받게 됩니다.
5. 정상 종료시 Commit 되며, Commit 완료 후 커넥션을 Hikari Pool로 반납하게 됩니다. (이때, 예외 상황이 발생하게 되면 트랜잭션 안에서 롤백됩니다.)
6. 컨트롤러에서 응답객체가 반환되고 DispatcherServlet이 HTTP 응답을 작성하여 HTTP 통신을 통해 응답을 보내주게 됩니다.
7. 완료 된 후 Tomcat 쓰레드는 다시 쓰레드풀로 복귀하여 다른 요청 처리를 대기하게 됩니다.

요청 1개당 톰캣 스레드 1개가 잡히게 되며, 트랜잭션 구간에서 커넥션 1개를 빌려쓰게 되고 Commit/Rollback을 한 이후 반납하게 됩니다.

이번 테스트를 통해, 응답 지연의 주요 원인이 커넥션 수 부족이 아니라 트랜잭션 길이, 외부 의존성 I/O, DB 접근 비용에 있음을 명확히 이해할 수 있었습니다.