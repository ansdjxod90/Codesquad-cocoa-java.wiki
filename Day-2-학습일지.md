## BufferedReader에 대하여
* BufferedReader의 장점
  * 버퍼를 이용하여 데이터를 한번에 모아서 보내기 때문에 빠르고 효율적이다.
* 본래 키보드 같은 입력장치를 통한 신호 입력은 CPU같은 중앙처리장치에 비해 속도가 많이 느리기 때문에,
만약 입력을 함과 동시에 신호를 목적지로 보내게 되면 시간이 많이 걸리게 된다.
* 그러나 BufferedReader를 통해 신호를 버퍼에 담아 한번에 보내게 되면 속도가 훨씬 빠르며, 모아서 보내므로 더 효율적이다. 
* 예시를 들자면 흙을 퍼 나를때 일일이 삽으로 퍼서 나르는 것보다, 수레에 흙을 담아 한번에 모아서 보내는 것이 더 효율적인 것과 같다.

사용예시
```java
public static void main(String[] args) throws IOException{
		Data d = new Data();
		BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
		
		System.out.println("이름 입력 :");
		d.name = br.readLine();
		
		System.out.println("나이 입력: ");
		String str = br.readLine();
		d.age = Integer.parseInt(str); //parseInt는 문자열를 int형으로 해석주는 메소드
		//int 자료형, Integer int형을 담는 클래스
		//Integer라는 클래스에 ParseInt()라는 메소드를 쓰는 것
		System.out.println(d.name);
		System.out.println(d.age);
		
	}
```

출력 결과
```
이름 입력 :
문종호
나이 입력: 
32
문종호
32
```