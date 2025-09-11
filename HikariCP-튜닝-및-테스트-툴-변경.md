## Prometheus + Grafana + K6 + InfluxDB를 사용한 테스트 그리고 병목 확인을 위한 Jaeger 사용 ##

위에서 소개한 스택을 사용하여, 피크테스트를 진행하게 되었습니다
아래에 제가 테스트를 진행하며 성능을 개선한 여정기에 대해 이야기하기 전에 몇가지 기본 사항을 깔겠습니다.
- 모든 피크테스트 이전에 가벼운 스모크 테스트를 진행하여 급격한 부하를 방지하였습니다.
- 모든 피크테스트의 시나리오는 동일하게 주문 -> 1s sleep -> 결제 -> MockAPI 요청받고 1s sleep -> 응답 으로 진행하였습니다.

### 피크테스트 이전 스모크 테스트를 진행하며 Jaeger에서 발견한 병목(feat. DB Indexing) ###

'''
// 멱등성보장 : 같은 paymentKey면 기존 결과 반환
        Payments existing = paymentsRepository.findByPaymentKey(normalizePayment.paymentKey()).orElse(null);
        if (existing != null)
            return paymentMapper.toTossPaymentResponse(existing);
'''
<img width="1620" height="57" alt="상대적병목Indexing" src="https://github.com/user-attachments/assets/6598180a-c76d-4eb3-994a-db168377c3d4" />

Jaeger로 보니 위 코드가 실행되는 과정에서, 상대적 병목이 발생하는 것을 확인하였습니다.
같은 paymentKey로 조회가 들어올 경우, 기존 결과를 반환하는 로직에서 발견된 병목인데 '엄청 느린것'은 아니지만, 
단순 조회임에도 긴 막대를 보이는 것으로 보아 속도 개선을 진행할 수 있다면 진행하는 것이 맞다고 생각하여
PaymentKey도 멱등함이 보장되는 key이기에 인덱스를 걸게 되었습니다.

### VUser 500명으로 500명이 동시에 주문 ~ 결제까지 한번에 피크테스트(1차) ###

테스트 환경
- 서버 : Docker위에 올라간 jar파일

█ **THRESHOLDS**
http_req_duration
✓ 'p(95)<10000' p(95)=8.61s
http_req_failed
✓ 'rate<0.01' rate=0.00%
<img width="1143" height="417" alt="첫K6테스트" src="https://github.com/user-attachments/assets/4ccd7441-8786-4c64-9709-91c2842cb9db" />

뭔가 문제가 있다고 느끼게 되었습니다. 
sleep으로 쓰레드를 재워서 작동안하게 하는 시간 2초 제외하면, 주문 결제 각각 5~6초 이상씩 걸리게 되는 것입니다.
한 메소드당 2~3초 안으로 끊는 것이 목표였는데, 단일 서버에서 건드릴 수 있는 부분을 다 건드렸음에도 불구하고, 500명 피크테스트에서 견디지를 못하는 것입니다.

### HikariCP 튜닝(1) ###
Transaction의 범위 분리에서는 건드릴 수 있는 부분에 대해서는 다 건드렸기에, HikariCP 튜닝을 진행하게 되었습니다.
HikariCP는 아래와 같이 튜닝하는 과정을 거치게 되었습니다.

우선,maximum-pool-size: 30, connection-timeout: 30000, idle-timeout: 600000, max-lifetime: 1800000, keepalive-time: 300000로
설정하였습니다.

근거는 아래와 같습니다.
1. Hikari CP를 늘리기만 한다고 좋은 것은 아니다. (HikariCP가 아무리 많이 늘어난다고 하더라도 결국에는 대기열이 늘어나는 임시방편일 뿐이다.)
2. Idle은 존재하는데, Timeout이 나버리게 되어 생기는 고아를 예방해야한다. (대기 중이다가 연결이 갑자기 끊
겨서 사라져버리는 고아를 최대한 예방하고자 하였습니다.)

#### 결과 ####
<img width="1496" height="425" alt="HikariCP1차튜닝VUser500" src="https://github.com/user-attachments/assets/077a5b3e-58cd-4d18-9f01-78516c5195fa" />

VUser 500명까지는 p95(95%가 처리되는데에 걸리는 시간) 수치가 9.79s로 상당히 여유로운 편임을 확인할 수 있습니다.
이후, VUser 600명을 진행해본 결과는 아래와 같습니다.

<img width="1153" height="415" alt="HikariCP1차VUser600" src="https://github.com/user-attachments/assets/648af593-ca3a-4dad-92c1-6fb4087dbc93" />

테스트 결과상으로 보기에도, HTTP_req_duration(p95)의 수치가 15.31s로 15초가 넘어가게 되는 것을 확인할 수 있습니다.
또한 Max 수치는 18.11s로 아주 느려지는 것을 확인할 수 있었습니다.

### HikariCP 튜닝(2) ###
MaximumPoolSize만 40으로 늘린 후, 다시 테스팅을 진행해보았습니다.

#### 결과 ####
<img width="1352" height="425" alt="2차HikariCP튜닝" src="https://github.com/user-attachments/assets/a8b51d60-d2f2-45a5-b67c-34050e8a7901" />

동일하게 VUser 600명으로 진행하였습니다. 보시는 바와 같이, P95가 14.55s 정도로 나름 개선된 수치를 보이기는했으나,
큰 개선이 되지 않는 점을 확인할 수 있습니다. 대기열이 늘어난다고 해서 근본적인 문제가 해결되는 것이 아님을 알 수 있는 것입니다.

위 과정을 진행해보며, 전체 어플리케이션이 돌아가는 흐름에 대해 이해할 수 있었습니다.
1. 요청이 수신되면 Tomcat의 작업스레드가 하나의 요청을 잡고 서블릿 필터체인 -> DispatcherServlet으로 진입하게 됩니다.
2. 컨트롤러에 진입하게 되는데 이때, RestController가 실행됩니다.
3. 서비스 계층에 이후 진입하게 되고, Transaction이 시작됩니다.
    - 이때, Spring AOP 프록시가 생성이 되고, HikariDataSource.getConnection()을 호출하여
      HikariCP가 커넥션을 대여하게 됩니다.
4. 이후, Repository 계층에 진입하게 되고 온 요청을 DB에 전달
5. 정상 종료시 Commit 되며, Commit 완료 후 커넥션을 Hikari Pool로 반납하게 됩니다.
    (이때, 예외 상황이 발생하게 되면 트랜잭션 안에서 롤백됩니다.)
6. 컨트롤러에서 응답객체가 반환되고 DispatcherServlet이 HTTP 응답을 작성하여 HTTP 통신을 통해 응답을 보내주게 됩니다.
7. 완료 된 후 Tomcat 쓰레드는 다시 쓰레드풀로 복귀하여 다른 요청 처리를 대기하게 됩니다.

요청 1개당 톰캣 스레드 1개가 잡히게 되며, 트랜잭션 구간에서 커넥션 1개를 빌려쓰게 되고 Commit/Rollback을 한 이후 반납하게 됩니다.

결론적으로 HikariCP의 사이즈를 늘린다고 하여, Response Time에 있어 큰 성능향상을 기대하기는 어려울 수 밖에 없다는 결론이 나게 되었습니다.
