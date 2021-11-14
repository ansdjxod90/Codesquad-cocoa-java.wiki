## Java의 변수와 객체
- Java 메인 메소드 안의 변수 : Stack에 올라감
- new는 객체를 생성하고, 생성한 객체가 어디 있는지 주소를 저장(참조타입).
```java
int a = 4;
```
- 기본 타입 지역변수
```java
Human honux = new Human(파라미터)
```
- 참조타입 지역변수
```java
int[] b = new int[4];
```
- int배열, 참조타입 <-- Heap에 int배열 4개가 생기고 그 주소를 넣어줌

## List
```java
List list = new ArrayList();
```
- 위와 같이 사용하는 이유 :
- ArrayList가 기능을 더 많이 가지고 있지만, ArrayList만의 고유 기능은 필요 없으므로 List만 가지고도 충분한 경우가 대부분. 만약 ArrayList의 고유 기능이 필요한 경우에는 ArrayList를 사용함.
- List 안에는 object를 담을 수 있음(모든 객체의 조상). 뿐만 아니라 아무것이나 담을 수 있음. 그러나 제한이 없으면 에러가 날 확률이 높아짐.
```java
for(Object o : box){
 Human h = (Human) o;  //형변환
 System.out.println(h)
}     
```
- 위 코드는 권장되지 않는 형태의, 좋지 않은 코드.
- 자바 1.5 이후 제네릭스란 개념이 등장하며 List의 데이터 안정성이 높아짐.
```java
List<Human> room = new ArrayList<>();
room.add(h)
```
## static에 대하여
- static 변수는 클래스 전체에서 공통으로 사용되는 변수. 하나의 값을 가짐.
- 객체를 초기화(생성)하지 않아도 쓸 수 있다. 메소드 영역에 생성된다.
- static 메소드는 역시 변수와 마찬가지로 객체를 생성하지 않고 쓸 수 있다.
- static 변수도 사용할 수 있으나, 인스턴스 변수는 사용할 수 없다.
- 인스턴스 변수는 객체 없이 존재할 수 없는 변수이기 때문이다.
- 그래서 main 메소드가 static인 이유도 객체 생성 없이 사용하기 때문이다.