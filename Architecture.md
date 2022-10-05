![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/574b205e-da8c-44bd-8c9f-1dd9f218da25/%EC%95%88%EB%85%95_%ED%8A%B9%ED%97%88_%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221005%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221005T123315Z&X-Amz-Expires=86400&X-Amz-Signature=53c9ed7441e5cdf4403c235d724f7f8b05c72fb31d0fb578c39c6845d97e38b9&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25EC%2595%2588%25EB%2585%2595%252C%2520%25ED%258A%25B9%25ED%2597%2588%2520%25EC%2595%2584%25ED%2582%25A4%25ED%2585%258D%25EC%25B3%2590.png%22&x-id=GetObject)

- 데이터 파이프라인 서버
  - 하나의 EC2 인스턴스에 로그스테시를 구성하여, 데이터를 업로드하는 파이프라인 서버를 만들었습니다.
- 메인 서버
  - 그리고 또 다른 EC2 인스턴스에 엘라스틱서치와 키바나, 그리고 스프링을 구성하여 메인 서버를 구축하였습니다.
