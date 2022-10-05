Elasticsearch 메모리 설정

- 문제 상황
    - 한국특허정보원에서 개발한 언어모델 KorPatELECTRA 사용자 정의 사전을 적용하고자 함
    - 기존 메모리 설정으로 GC 오버헤드, OOM 에러 발생
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/3c6a0b28-3bb5-425d-9385-90ea46a54fff/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221005%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221005T132117Z&X-Amz-Expires=86400&X-Amz-Signature=3793856cb40ac95d09ff04841c3ebf573d2e64d16fd58892bec12540d4769c2f&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

- 해결 방안
    - 인덱싱을 담당하는 마스터 노드의 힙메모리 설정을 높인다 (1GB > 2GB > 4GB) 
    - 레플리카 샤드의 수를 0으로 인덱스를 생성한 뒤 인덱스 설정을 1로 변경 프라이머리 샤드의 수를 1개로 줄여서 생성
    - 프라이머리 샤드의 수를 1개로 줄여서 생성
    - EC2 인스턴스의 메모리 용량을 업그레이드 (미실행)
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8ec377e2-7e05-4514-947a-866bb8ea3113/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221005%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221005T131953Z&X-Amz-Expires=86400&X-Amz-Signature=0d8d546a09c54599bff070a59a07a4b845b15901c3fc1c9fa72da3df02e85b55&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

⇒ OOM 발생으로 노드의 이탈과 레플리카 샤드의 배치 실패가 반복됨

- 의견 조율
    - 리소스의 한계로 검색 정확도 성능의 개선을 못하는 상황
    - 해당 인덱스의 프라이머리 샤드의 수를 1로 줄이고 레플리카를 1개로 설정하여 인덱스 생성
    - 최종 인덱스 생성에 실패 시 기존에 작성한 쿼리와 애널라이저 설정을 개선하여 정확도를 더 높이는 방법 선택 ✅

- 의견 결정
    - ✔️ 인덱스 매핑 전략과 쿼리 개선을 통한 검색 정확도 향상으로 선택
    - ✔️ 테스트 결과, 사용자 정의 사전을 적용하지 않아도 적용한 것과 동일한 검색 결과 정확도를 얻을 수 있었음
    - ✔️  사용자 정의 사전을 적용하지 않기로 결정

⇒ 추후 EC2 인스턴스 업그레이드를 통해 사용자 정의 사전을 적용하기로 논의
