오타 교정기능 + 검색 결과 정확도 개선

- 문제 상황
    - Nori 애널라이저, Jamo 토큰 필터, edge-ngram 토큰 필터를 적용하여 오타 교정 기능 개발
    - 검색 결과 정확도 문제 발생
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/3c6a0b28-3bb5-425d-9385-90ea46a54fff/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221005%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221005T132117Z&X-Amz-Expires=86400&X-Amz-Signature=3793856cb40ac95d09ff04841c3ebf573d2e64d16fd58892bec12540d4769c2f&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
- 해결 방안
    - 멀티필드로 애널라이저 분리해서 적용
    - Edge ngram 애널라이저를 -> Ngram 애널라이저
![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8ec377e2-7e05-4514-947a-866bb8ea3113/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221005%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221005T131953Z&X-Amz-Expires=86400&X-Amz-Signature=0d8d546a09c54599bff070a59a07a4b845b15901c3fc1c9fa72da3df02e85b55&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
    
    **추가적 해결방안** 
    
    한국특허정보원에서 개발한 언어모델 KorPatELECTRA 사용자 정의 사전을 적용
    
    => 메모리 오버헤드 문제로 적용하지 못함