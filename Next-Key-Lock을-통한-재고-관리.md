재고 차감 방식 : 주문 생성 시점(DB 기준) 차감하는 방식

재고는 oversell이 방지 되어야 하며, 동시 요청간 정합성이 가장 중요하다는 판단을 하게 되었습니다.

원래 초기 기획시, 핫딜이 가능하게 할 수도 있다는 요청사항이 있었기에, 재고관리 자체가 전체적으로 빡빡해야한다고 생각했었습니다.

단일 UPDATE 쿼리를 사용해, InnoDB의 Next-Key Lock(레코드 + 갭락) 기반 동시성 제어로 동시 요청 간 정합성을 보장하기로 하였습니다.

<img width="649" height="177" alt="image" src="https://github.com/user-attachments/assets/e084f182-dd00-43e9-9746-1caed4cbbffd" />


아래는 동시성에 대한 테스트 코드를 작성한 부분이다. 
<img width="696" height="479" alt="image" src="https://github.com/user-attachments/assets/7f9a542a-190a-412b-9798-07908192ae03" />
