메시지큐에는 대표적으로 RabbitMQ와 Kafka가 존재한다.
확장성의 관점에서 보자고 하면, Kafka가 RabbitMQ에 비해서 여러 장점들이 존재한다.

- RabbitMQ: 브로커가 클라이언트에 자기 주소를 광고하지 않음
- Kafka: 클라이언트가 최초 연결 후 브로커가 “내 주소는 XXX”라고 광고(ADVERTISED_LISTENERS)

소개 글도 두 메시지큐가 각각 차이를 보인다.
RabbitMQ의 경우 AMQP를 구현한 오픈소스 메세지 브로커라고 소개를 하고 있는 반면,
Kafka의 경우 고성능 데이터 파이프라인, 스트리밍 분석, 데이터 통합 ​​및 미션 크리티컬 애플리케이션을 위해 사용되는 오픈 소스 분산 이벤트 스트리밍 플랫폼
이라고 소개하고 있습니다.

RabbitMQ와 Kafka 모두 메시지큐의 기능을합니다. 다만, RabbitMQ의 경우 트랜잭션을 보장하고 Kafka의 경우 트랜잭셔널하게 보장하지는 않으나, 모든 백로그를 남겨주며, 메시지 큐 외적으로도 데이터 처리를 쉽게할 수 있도록 여러가지 라이브러리를 제공해줍니다.

현재로서는 서버가 재고 서버만 분리되어있으나 전체 서버 모두 분리를 진행하게 될 경우, Kafka 클러스터링을 사용하고,
여러가지 브로커를 놓고 KafkaStreams로 해당 데이터를 RocksDB와 같은 내장 DB에 저장하여 데이터를 가지고 작업을 진행할 수도 있습니다.
많은 회사들에서 Kafka를 많이 사용하는 이유가 이에 있다고 판단하였습니다.


고로, Kafka로 변경하며 아래와 같은 흐름으로 설계하게 되었습니다.

## Kafka Streams를 사용한 아키텍처 설계도 (주문 ~ 결제)
<img width="3258" height="3840" alt="kafkaStreams도입이후_아키텍처" src="https://github.com/user-attachments/assets/284ed880-0ccf-4115-8d99-9710cc4f1f7d" />

RabbitMQ와 달리 자체 Transaction보장이 어려운, Kafka의 성격 특성에 따라, 재고에 대한 확인 로직이 필요했으며 재고 차감이 되었는지에 대한 확인이 필요했습니다.

처음에는 kafka 메시지큐를 통해 온 응답을 캐시 서버에 저장하는 방식을 사용하려 하다가, 점점 캐시위에 캐시위에 캐시가 얹어지는 과정을 보며 잘못됨을 느끼고, Kafka에 대해 알아보던 중 Kafka Streams를 알게 되었고, Kafka를 사용하고 있기에 굳이 캐시를 계속 얹어가기 보다는 그냥 Kafka에서 꺼내오는게 가장 빠르겠다고 판단하여 위와 같이 설계하게 되었습니다.

구체적인 각각의 순서도는 다음과 같습니다.

## 주문 순서도
<img width="3840" height="1329" alt="kafkaStreams도입이후_주문순서도" src="https://github.com/user-attachments/assets/c3c92349-954f-4ac6-87be-745f1ec1d801" />


## 결제 순서도
<img width="3840" height="3154" alt="kafkaStreams사용_순서도" src="https://github.com/user-attachments/assets/c67850b3-2746-41ab-87b6-6d79aef033ae" />


위와 같은 프로세스로 돌아가도록 만든 후, 성능테스트를 다시 진행해보았습니다.