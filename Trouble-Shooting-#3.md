오타 교정기능 + 검색 결과 정확도 개선

- 문제 상황
    - Nori 애널라이저, Jamo 토큰 필터, Edge n-gram 토큰 필터를 적용하여 오타 교정 기능 개발
    - 원하는 검색 결과가 반환되지 않거나 누락되는 문제 발생

- 문제 원인 분석
    - Nori analyzer + fuzziness 
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/773e7b7e-9b80-4fc4-b689-d08ee5e81ca1/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221005%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221005T130645Z&X-Amz-Expires=86400&X-Amz-Signature=a3479bbaf740c63c8eb4f207e6af26cbe6c3ac60b90667b77c7f91145fc72641&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)


    - 인덱스텀과 쿼리텀의 불일치
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/7249103f-316e-489b-a2e3-353ca0d19bc4/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221005%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221005T130751Z&X-Amz-Expires=86400&X-Amz-Signature=dbcb6012d936d34c9717d1c1fceeaefcf96d3999b1928bc31ebddb1c0fc7b000&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
    - 

-  해결과정
    - 멀티필드 설정 후 애널라이저 분리해서 각 필드별로 적용 
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/62108aed-2ac3-41b4-aba5-5d00be13738b/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221005%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221005T130933Z&X-Amz-Expires=86400&X-Amz-Signature=5e4914b2f0d4b1133bcedea2855314d08803cbe70c1fd54ae1efd459fcda55e9&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
    - 두 개의 search_analyzer를 통해 인덱스텀과 쿼리텀이 일치하지 않는 문제 해결
        - jamo_index_analyzer로 만든 인덱스텀
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/077e6884-ad70-4aee-a595-f7799fe0f4d8/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221005%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221005T131206Z&X-Amz-Expires=86400&X-Amz-Signature=db407c2ce80f02e3cb093e7a4917d45f698d78f9bd6aa869c09eb4c6b5fa297b&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
        - jamo_search_analyzer로 만든 쿼리텀 (캐릭터 필터에서 공백제거)
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b856e031-023a-4b06-bc84-caf42f554114/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221005%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221005T131219Z&X-Amz-Expires=86400&X-Amz-Signature=74d14b429dec030b020a46e849b381a55a6e3854d545d6facdc239cc86527089&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
        - jamo_live_blank_search_analyzer로 만든 쿼리텀 (캐릭터 필터에서 공백제거 X)
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/3f08ce0d-8e0c-498e-9b26-c7b4ecdc4fb7/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221005%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221005T131233Z&X-Amz-Expires=86400&X-Amz-Signature=97a83257089709535e15c7c688edad0ffbd7943ecbaa82267c1ae17b6cb51ec6&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

- 해결과정
    - Edge n-gram 애널라이저 ⇒ N-gram 애널라이저
        - Edge n-gram: 단어의 맨 앞 글자부터 오타가 있으면 원하는 검색 결과를 얻을 수 없음
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/0f51047b-8427-423d-b07a-78ac2201ac94/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221005%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221005T131313Z&X-Amz-Expires=86400&X-Amz-Signature=9d7409cb9a4730d739aa1a22c66b9f037b9e032054b2ed15d2bf40ab483112b5&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
        - 쿼리텀과 일치하는 부분을 많이 생성하고자 Edge n-gram 애널라이저를 N-gram 애널라이저로 변경

⇒ 추후 EC2 인스턴스 업그레이드를 통해 사용자 정의 사전을 적용하기로 논의

- 검색 품질 개선 테스트
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b1b94141-665f-4de7-b026-a505bf741624/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221005%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221005T131508Z&X-Amz-Expires=86400&X-Amz-Signature=7d88d2e8729e287f99bd6d4fab7f2280831701276205a6f854eb9c070324e36d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)