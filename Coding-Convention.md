# 코드 컨벤션
1. public 과 private이 한 파일 안에 작성될 경우 첫 번째 클래스 혹은 인터페이스는 public이 먼저 위치해야 한다.
2. 하나의 파일에 여러 개의 다른 구조(기능, 등등)가 들어갈 경우 각각의 구조는 공백이나 주석을 통해서 구역이 구분되어야 한다. 또한 2000 줄이 넘어가면 파일을 분리하는 것이 좋다.
3. 한 줄에 80자 이상 쓰는 것은 가독성이 저하됨으로 2줄로 나눠야 한다. 나누는 기준은 다음과 같다.
    1. 콤마 후에 두 줄로 나눈다.
    2. 연산자 앞에서 두 줄로 나눈다.
    3. 낮은 원칙 보다는 레벨이 높은 원칙에 따라 두 줄로 나눈다.
    4. 앞줄과 같은 레벨의 식이 시작되는 새로운 줄에서 나누고 앞줄과 들여쓰기를 일치시킨다.

4. Controller에서 파라미터를 받을 때 코드가 너무 길어지면 어노테이션 별로 나눈다.
```
@PostMapping("/{postId}")
    public ResponseEntity creatComment(@PathVariable(name = "postId") Long postId,
                                       @RequestBody CommentRequestDto requestDto) {

}
```
5. 선언은 한 줄 당 하나의 선언문을 사용한다.
6. K&R 스타일로 중괄호 선언한다. 줄 마지막에 '{'를 사용하고 블럭을 종료할 때는 새 줄을 삽입하고 '}'를 사용하여 종료한다.
```
if (xxxx){
    return xxx;
}
```
7. else,catch,finally, while등은 닫는 '}' 뒤에 사용한다.
```
if (xxxx){
    return xxx;
}else{
    return xxx;
}
```

# 변수명 작성 방법
1. 클래스나 메소드명은 파스칼 표기법을 따른다.(모든 단어에서 첫 문자는 대문자 나머지는 소문자)ex) HelloWordl, NameViva
2. 변수, 파라미터 등은 카멜 표기법을 따른다.ex) helloWordl, nameViva
3. 메서드 이름은 동사/전치사로 시작한다.ex) countNumber, withUserId
4. 상수는 대문자로 작성하고 복합어인 경우 '_'를 사용하여 단어를 구분한다. ex) public final int SPECIAL_NUMBER = 1;