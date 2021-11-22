# 추상 클래스와 인터페이스
> ## 추상 클래스
#### 간단히 말하면..
- 클래스를 설계도라 하면 추상 클래스는 미완성 설계도에 비유할 수 있다. 클래스가 미완성이라는 것은 추상 메서드를 포함하고 있다는 의미이다.
- 예를 들면, 같은 크기의 TV라도 기능의 차이에 따라 여러 종류의 모델이 있지만 설계도는 대부분 동일할테니, 어느 정도 틀을 갖춘 상태에서 진행하는 것이 좋다. 이때 사용할 수 있는 것이 **추상 클래스**이다.

#### 추상 메소드?
- 선언부만 작성하고 구현부는 작성하지 않은 채로 남겨 둔 것이 추상 메소드이다.
- 추상 메소드는 상속받는 클래스에 따라 달라질 수 있다.

### 추상 클래스 규칙
- 추상 클래스는 키워드 ```abstract```를 붙여 표현한다. 
- 추상 메소드를 포함하지 않은 클래스에서도 ```abstract```를 붙여서 추상 클래스로 지정할 수도 있다.
- 클래스를 ```abstract```로 지정하면 ```new```를 통해 객체를 직접 생성할 수 없다.
- 메소드에 ```abstract```를 사용할 경우 interface의 메소드와 같이 구현 부분은 없다.
- ```abstract```로 선언한 메소드를 자식 클래스에서 반드시 구현해야 한다(오버라이딩).
이는 자식 클래스에서 추상 메소드를 반드시 구현하도록 강제하는 것이다.

#### Example
```java
public abstract class Player {
    boolean pause;
    int currentPos;

    public Player() {
        this.pause = false;
        this.currentPos = 0;
    }
    // 지정된 위치에서 재생을 시작하는 기능 수행되도록 작성
    abstract void play(int pos);
    // 재생을 즉시 멈추는 기능을 수행하도록 작성
    abstract void stop();

    void pause() {
        if (pause) {
            pause = false;
            play(currentPos);
        } else {
            pause = true;
            stop();
        }
    }
}
```
- 위 코드에서 Player 추상 클래스는 VCR이나 Audio 같은 재생이 가능한 기기의 부모 클래스가 될 수 있다.
- 아래는 Player 추상 클래스를 상속받는 CDPlayer 클래스이다.

```java
public class CDPlayer extends Player {
    @Override
    void play(int pos) {
        // 구현 생략
    }

    @Override
    void stop() {
        // 구현 생략
    }

    //CDPlayer 클래스에 추가로 정의된 멤버
    int currentTrack;

    void nextTrack() {
        currentTrack++;
        // ...
    }

    void preTrack() {
        if (currentTrack > 1) {
            currentTrack--;
        }
        // ...
    }
}
```

- 부모 클래스의 추상 메소드를 CDPlayer에 맞게 오버라이딩해주고, CDPlayer만의 새로운 멤버들을 추가해주었다.
-------------------------------------------------------
> ## 인터페이스 
#### 간단히 말하면..
- 인터페이스는 일종의 추상 클래스로, 추상 메소드를 갖지만 추상 클래스보다 추상화 정도가 높다.
- 추상 클래스와 달리 몸통을 갖춘 일반 메소드, 멤버 변수를 구성원으로 가질 수 없다.
- 추상 클래스를 미완성 설계도라 하면, 인터페이스는 구현된 것은 아무 것도 없는, 밑그림만 그려진 **기본 설계도**라고 할 수 있다.

### 인터페이스 규칙
- 추상 클래스처럼 불완전한 것이기 때문에 그 자체만으로 사용되기 보다,
다른 클래스를 작성하는데 도움을 줄 목적으로 작성된다.
- 일반 메소드 또는 멤버 변수를 구성원으로 가질 수 없다.
- 모든 멤버 변수는 ```public static final```이어야 하며, 이를 생략할 수 있다.
- 모든 메서드는 ```public abtract```이어야 하며, 이를 생략할 수 있다.
(단, JDK1.8부터 static 메서드와 default 메서드를 사용할 수 있다.)

#### 🤔 public static final의 사용 목적 ?
- 인터페이스 변수는 아무 인스턴스도 존재하지 않는 시점이기 때문에 스스로 초기화 될 권한이 없다.
- 때문에 ```public static final```를 사용해 구현 객체의 같은 상태를 보장한다.

