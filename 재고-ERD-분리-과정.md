주문 개발 API 개발을 도맡아 하게 되었습니다.
저희의 DB에서 재고는 상품 디테일인 (prdouct_detail)에 소속되어있었습니다.

재고의 라이프 사이클과 상품의 라이프 사이클이 달라 상품보다 훨씬 자주 갱신되므로 같은 테이블에 있을 경우 쓰기 경합과 인덱스 페이지의 더티 페이지 발생 빈도가 증가해 InnoDB 버퍼풀 효율이 떨어질 우려가 있어 아래와 같은 결정을 하게 되었습니다. 
RDB 정규화를 통한 재고 테이블의 분리를 진행하였습니다.

<img width="945" height="112" alt="image" src="https://github.com/user-attachments/assets/01c4388a-5810-4b21-b955-cafbf829c987" />