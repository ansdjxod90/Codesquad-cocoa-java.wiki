## 미션 2-0: 랜덤 뽑기
* 숫자를 입력받아 코코아과정 백엔드 멤버들 중 숫자만큼 무작위 출력하는 문제

숫자를 입력받는 메서드
```java
public int inputNum(){

        System.out.println("몇 명인가요?");

        Scanner scanner = new Scanner(System.in);
        int people = scanner.nextInt();

        scanner.close();

        return people;
    }
```

멤버 닉네임을 무작위로 산출하는 메서드
```java
public ArrayList shuffleMembers(){

        List<String> members = Arrays.asList( "Bart", "BC", "Dan", "Dave", "David", "Dike", "donggi", "Ella", "Hanse", "Jarry", "Jhin", "Jun", "K", "Konda", "Lacon", "Mandoo", "meatsby", "Mk", "mong",  "OS", "Phil",  "sonny", "taksu", "Tany", "Teemo",  "Yan",  "검봉", "노리", "땃쥐", "반스", "피오", "호두마루");
        ArrayList<String> sMembers = new ArrayList<>();

        sMembers.addAll(members);

        Collections.shuffle(sMembers);

        return sMembers;
    }
```

무작위로 산출된 멤버 닉네임을 출력하는 메서드
```java
public void printMembers(int num, ArrayList list){

        if(num > list.size()){
            System.out.println("입력 가능한 수치를 초과했습니다.");
        }else{
            for (int i = 0; i < num; i++) {
                System.out.print(list.get(i) + " ");
            }
        }
    }
```

---------------------------------------
## 미션 2-1: 인디언 이름 짓기

인디언 이름을 출력하는 메서드
```java
public void printName(int y, int m, int d){

        String[] year = {"시끄러운", "푸른", "적색", "조용한", "웅크린", "백색", "지혜로운", "용감한", "날카로운","욕심 많은"};
        String[] month = {"늑대", "태양", "양", "매", "황소", "불꽃", "나무", "달빛", "말", "돼지", "하늘", "바람"};
        String[] day = {"와 함께 춤을", "의 기상", "은(는) 그림자속에", "", "", "", "의 환생", "의 죽음", "아래에서", "를(을) 보라", "이(가) 노래하다", "그림자", "의 일격", "에게 쫓기는 남자", "의 행진", "의 왕", "의 유령", "을(를) 죽인 자", "은(는) 맨날 잠잔다", "처럼", "의 고향", "의 전사", "은(는) 나의 친구","의 노래", "의 정령", "의 파수꾼", "의 악마", "와(과) 같은 사나이", "을(를) 쓰러트린 자", "의 혼", "은(는) 말이 없다"};

        if(m > month.length){
            System.out.println("12월까지 입력 가능합니다.");
        }else if(d > day.length){
            System.out.println("31일까지 입력 가능합니다.");
        }else {
            System.out.println("당신의 이름은 " + year[y] + " " + month[m - 1] + day[d - 1] + "입니다.");
        }
    }
```

연도를 입력받는 메서드
```java
public String inputYear(Scanner scanner){

        String y = scanner.next();

        return y;
    }
```

입력받은 연도 중 끝자리를 잘라내는 메서드
```java
public int splitYear(String year){

        String y = year.substring(year.length()-1);
        int sy = Integer.parseInt(y);

        return sy;
    }
```

월을 입력받는 메서드
```java
public int inputMonth(Scanner scanner){

        int m = scanner.nextInt();

        return m;
    }
```

일을 입력받는 메서드
```java
public int inputDay(Scanner scanner){

        int d = scanner.nextInt();
        scanner.close();

        return d;
    }
```