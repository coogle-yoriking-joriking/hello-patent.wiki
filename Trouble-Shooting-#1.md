오타 교정기능 + 검색 결과 정확도 개선

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7363e712-bb35-46a4-b5d4-296f5025314a/Untitled.png)

- 문제 상황
    - Nori 애널라이저, Jamo 토큰 필터, edge-ngram 토큰 필터를 적용하여 오타 교정 기능 개발
    - 검색 결과 정확도 문제 발생
- 해결 방안
    - 멀티필드로 애널라이저 분리해서 적용
    - Edge ngram 애널라이저를 -> Ngram 애널라이저
    
    **추가적 해결방안** 
    
    한국특허정보원에서 개발한 언어모델 KorPatELECTRA 사용자 정의 사전을 적용
    
    => 메모리 오버헤드 문제로 적용하지 못함