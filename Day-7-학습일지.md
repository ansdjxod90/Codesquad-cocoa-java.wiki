# Argument와 Parameter의 차이
- 영문 문서에서 Parameter와 Argument를 혼동하여 번역하거나 읽는 경우가 있음
- 두 단어는 변수명과 전달값이라는 의미가 다른 용어

### Parameter
- 함수 혹은 메서드 정의에서 나열되는 **변수** 명
- 실체는 변수

### Argument
- 함수 혹은 메서드를 호출할 때, 전달 혹은 입력되는 **실제 값**
- 실체는 값

## Parameter와 Arguement의 예시
### Parameter(매개변수)
다음 cancat 함수 정의에서 str1과 str2는 parameter이다.
```
def cancat(str1, str2):
  return a +" "+ b
```

### argument(전달인자)
cancat 함수를 호출할 때, 입력값 “parameter”와 “argument”는 argument이다.
```
cancat("parameter", "argument")
```

# Call by Value vs Call by Reference
- Java에서 메서드를 호출할 때 인자를 넘기는 방법은 Call By Value와 Call By Reference 두 가지가 있다.

### Call By Value
값에 의한 호출이며 메서드로 인자값을 넘길 때 그 값을 복사해서 넘긴다.
이 방식으로 호출하면 호출한 메서드 내부에서 해당 값을 사용할 때 해당 값에 데이터가 변경되도 호출한 쪽에서 넘긴 값은 변경되지 않는다.

```java
public class Main{
    public static void main(String[] args){
        int num1 = 10;
        int num1 = 20;
        swap(num1, num2);
        System.out.println(String.format("num1 = %s, num2 = %s", num1, num2)
    }
    
    public static void swap(int num1, num2){
       int num = num1;
       num1 = num2;
       num2 = num;
    }

    출력 결과
    num1 = 10, num2 = 20
}
```
- main 메서드에서 정수형 데이터 10과 20이 저장된 변수 두개를 swap 메서드의 인자로 넘겨주었다.
- 이때 main 메서드에서 넘긴 변수와 swap 메서드 인자로 받은 매개변수는 다른것이다. main 메서드에서 넘겨받은 값을 복사하여 swap 메서드 내부에 생성된 지역변수에 복사한 값을 저장한 것이다.
- 그래서 swap 메서드 내부에 생성된 지역변수의 값을 변경해도 main 메서드에서 넘겨준 변수엔 변화가 없다.

### Call By Reference
참조에 의한 호출이며 메서드로 인자값을 넘길 때 해당 객체를 참조하는 주소를 넘겨준다. 
이 방식으로 호출하면 호출한 메서드 내부에서 해당 값을 사용할 때 해당 값에 데이터가 변경되면 호출한 쪽에서 넘긴 값도 변경된다.

```java
class Member{
    String name;

    Member(String name){
        this.name = name;
    }
}

public class Main{
   public static void main(String[] args){
       Member member1 = new Member("abc");
       Member member2 = new Member("def");

       System.out.println("member1.name = " + member1.name);
       System.out.println("member2.name = " + member2.name);
       swap(member1, member2)
       System.out.println("===============================");
       System.out.println("member1.name = " + member1.name);
       System.out.println("member2.name = " + member2.name);

   public static void swap(Member member1, Member member2){
       String name = member1.name;
       member1.name = member2.name;
       member2.name = name;
   }
}

   출력 결과
   member1.name = abc
   member2.name = def
   ===============================
   member1.name = def
   member2.name = abc
```
- Member 타입의 참조 객체를 swap 메서드의 인자로 넘겨주었다.
- 이때 main 메서드에서 넘긴 참조변수 member1과 member2와 swap 메서드에서 인자로 넘겨받은 member1과 member2는 서로 동일한 주소값을 참조하고 있어서 swap 메서드 내부에 값이 변경되면 main 메서드에서 넘겨준 member1과 member2도 영향을 받게 된다.

-------------------------------------------------------------
위와 같은 경우를 본다면 Java는 Call by Value, Call by Reference 두 경우에 모두 해당된다고 오해할 수 있다.
그러나 자바는 Call by Value이다. 다음 코드를 살펴보자.
```java
class Member{
    String name;

    Member(String name){
        this.name = name;
    }
}

public class Main{
   public static void main(String[] args){
       Member member1 = new Member("abc");
       Member member2 = new Member("def");

       System.out.println("member1.name = " + member1.name);
       System.out.println("member2.name = " + member2.name);
       swap(member1, member2)
       System.out.println("===============================");
       System.out.println("member1.name = " + member1.name);
       System.out.println("member2.name = " + member2.name);

   public static void swap(Member member1, Member member2){
       member1 = new Member("def");
       member2 = new Member("abc");
   }
}

   출력 결과
   member1.name = abc
   member2.name = def
   ===============================
   member1.name = abc
   member2.name = def
```
- 위의 코드를 보면 swap 메서드 인자로 받은 member1과 member2에 각각 새로운 인스턴스를 할당해주었다.
- wap 메서드의 member1과 member2는 main 메서드에서 넘겨 받은 member1과 member2와 동일한 주소 값을 참조하고 있으니 swap 메서드에서 그 주소 값을 변경해버리면 main 메서드에서 넘겨준 두 참조 변수의 주소 값도 변경이 될 것이라는 오해가 생기게 되는데 그건 아니다.
- swap 메서드 내부에서 새로운 인스턴스를 생성 후 인자로 넘어온 변수에 할당해버리면 swap 메서드 내부에 생성된 지역변수는 main 메서드에서 넘겨준 주소 값과는 다른 주소 값이 할당된다.

- 즉, 다시 말해 main 메서드에서 넘긴 값과 swap 메서드 인자로 넘겨받은 값에 새로운 인스턴스를 할당해버리면 서로 다른 주소 값을 참조하고 있기 때문에 Call By Reference에서 테스트했던 것과는 다른 결과가 나오게 된다.
- 만약 Java가 Call By Reference였다면 swap 메서드 내부에 생성된 지역변수에 또 다른 인스턴스를 생성 후 할당했을 시 위에 Call By Reference와 동일한 결과가 나왔어야 했다.

참고자료 출처
- https://stackoverflow.com/questions/1788923/parameter-vs-argument
- https://kim-jong-hyun.tistory.com/81