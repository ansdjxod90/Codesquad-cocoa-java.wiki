## 금일의 미션 - 가계부 구현하기
* 사용자 등록: 사용자 이름 및 비밀번호를 입력받는다.
* 데이터 입력: 날짜, 적요, 수입, 지출을 입력받는다.
* 데이터 삭제: 특정 순번의 데이터를 삭제한다.
* 데이터 수정: 특정 순번의 데이터를 수정할 수 있다.
* 화면에 출력: 해당 월의 지출내역을 순번, 적요, 수입, 지출, 잔액으로 화면에 출력한다.

-------------------------------------------------------------------------------
### 메소드 목록
1. frontMenu - 프로그램 실행시 최초로 표시되는 화면. 3가지 기능 실행 가능(로그인, 사용자 등록, 종료)
2. mainMenu - 로그인 후에 표시되는 화면. 5가지 기능 실행 가능(가계부 등록, 가계부 기록 삭제, 전체 자료 출력, 월별 자료 출력, 로그아웃)
3. join - 사용자 등록 메소드
4. login - 사용자 등록 후 로그인 메소드
5. input - 가계부 등록 메소드
6. remove - 가계부 기록 삭제 메소드
7. printBook - 가계부 전체 기록 출력 메소드

----------------------------------------------------------------------------------
## main
```java
public static void main(String[] args){

        AccountBook ab = new AccountBook();
        List<ArrayList<String>> logArr = new ArrayList<>();
        List<ArrayList<String>> inpArr = new ArrayList<>();

        try {
            ab.frontMenu(logArr,inpArr);
        } catch (IOException e) {
            e.printStackTrace();
        }

    }
```
* List 객체 안에 String을 배열로 받는 ArrayList 객체를 다시 배열로 넣은, 이차원 배열의 형태(콜렉션)
* 사용자 등록 시 아이디와 비밀번호를 저장할 logArr 리스트와 가계부 등록 시 정보를 저장할 inpArr 리스트 객체 생성.
* 최초 실행 시 표시되는 frontMenu 메소드를 실행하며, 예외 처리를 위해 try-catch문으로 감싸줌. 

----------------------------------------------------------------------------------
## 1. frontMenu
```java
public void frontMenu(List<ArrayList<String>> logArr, List<ArrayList<String>> inpArr)throws IOException{

        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        String str;
        boolean flag = true;


        while (flag) {

            System.out.println("가계부 앱이 실행되었습니다. 로그인 후 사용 가능합니다.");
            System.out.println("원하시는 메뉴에 해당하는 숫자를 입력해주세요.");
            System.out.println("1. 로그인 2. 사용자 등록 3. 종료");
            str = br.readLine();

            switch (str) {
                case "1":
                    mainMenu(logArr, inpArr);
                    break;
                case "2":
                    join(logArr);
                    break;
                case "3":
                    System.out.println("앱이 종료됩니다.");
                    flag = false;
                    br.close();
                    break;
            }

        }

    }
```
* 실행 시 최초로 표시되는 화면.
* 파라미터로 logArr와 inpArr을 받음. void타입
* BufferedReader를 이용해 readLine메소드로 한 줄씩 정보를 입력받았으며, 이는 각 데이터별로 구분 짓기 쉽게 하기 위함
* 프로그램의 지속적 실행을 위해 while문 작성하고 안에 switch-case로 각 케이스에 하위 메소드 작성.
* flag이 true인 상태에서 while문 계속 구동 가능하며, 종료 메뉴 선택 시 flag이 false로 바뀌면서 while문 종료(프로그램 종료).

----------------------------------------------------------------------------------

## 2. mainMenu
```java
public void mainMenu(List<ArrayList<String>> logArr, List<ArrayList<String>> inpArr) throws IOException{

        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        boolean flag = true;
        String str;

        if(login(logArr)){
            while (flag) {
                System.out.println("가계부 앱이 실행되었습니다.");
                System.out.println("원하시는 메뉴에 해당하는 숫자를 입력해주세요.");
                System.out.println("1. 가계부 등록 2. 삭제 3. 전체자료 출력 4. 월별 자료 출력 5. 로그아웃");
                str = br.readLine();
                switch (str) {
                    case "1":
                        input(inpArr);
                        break;
                    case "2":
                        remove(inpArr);
                        break;
                    case "3":
                        printBook(inpArr);
                        break;
                    case "4":
                        System.out.println("아직 미구현입니다.");
                        break;
                    case "5":
                        System.out.println("로그아웃됩니다.");
                        flag = false;
                        break;
                }
            }
        }
    }
```
* 로그인 성공 시 표시되는 메인메뉴
* 파라미터로 logArr와 inpArr을 받음. void타입
* 메소드 실행 초입에 login 메소드를 호출하고, 로그인 성공시 login의 return값인 boolean타입이 true로 반환될 때 While문이 실행되며 메인메뉴가 표시됨.
* frontMenu와 동일한 구조. switch-case로 각 메뉴 작성했으며 로그아웃 선택시 flag 값이 false로 바뀌며 while문 종료.

----------------------------------------------------------------------------------

## 3. join
```java
public void join(List<ArrayList<String>> logArr) throws IOException{

        ArrayList<String> personal = new ArrayList<>();
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));

        System.out.println("사용자 등록");
        System.out.println("ID를 입력해주십시오.");
        String id = br.readLine();

        if(id.isBlank()) {
            System.out.println("공백은 입력할 수 없습니다.");
        }else if(!id.isBlank()) {
            if (logArr.size() != 0) {
                for (int i = 0; i < logArr.size(); i++) {
                    if (id.equals(logArr.get(i).get(0)));{
                        System.out.println("이미 존재하는 ID입니다.");
                    }
                }
            } else if (logArr.size() == 0) {
                System.out.println("비밀번호를 입력해주십시오.");
                String pw = br.readLine();
                if (pw.isBlank()) {
                    System.out.println("공백은 입력할 수 없습니다.");
                } else if (!pw.isBlank()) {
                    personal.add(id);
                    personal.add(pw);
                    logArr.add(personal);
                    System.out.println("가입이 완료되었습니다, " + id + "님.");
                }
            }

        }
```
* 사용자 등록 메소드
* 파라미터로 logArr을 받음. void타입
* main에서 생성된 List객체의 하위 배열인 ArrayList객체 생성. BufferedReader를 이용한 readLine메소드로 id와 패스워드를 한 줄씩 입력받음.
* String클래스의 isBlank 메소드를 이용해 공백인 경우 등록 불가하도록 처리, 공백이 아닌 경우엔 기존에 저장된 id와 대조하여 일치할 시 중복 검출되도록 처리.
* 비밀번호 역시 공백인 경우 입력 불가하도록 처리하였음. 모든 조건문에 허용할 시 id와 비밀번호를 personal에 add하여 personal객체를 다시 logArr에 add함.
* 가입 완료시 id와 함께 가입 완료 메시지 출력

----------------------------------------------------------------------------------
## 4. login
```java
public boolean login(List<ArrayList<String>> logArr) throws IOException{

        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        boolean flag = false;

        System.out.println("LOGIN");
        System.out.println("ID를 입력해주십시오.");
        String id = br.readLine();
            if(id.isBlank()){
                System.out.println("공백은 입력할 수 없습니다.");
            }else if(!id.isBlank()){
                System.out.println("비밀번호를 입력해주십시오.");
                String pw = br.readLine();
                    if (pw.isBlank()){
                        System.out.println("공백은 입력할 수 없습니다.");
                    }else if (!pw.isBlank()){
                        if(logArr.size() == 0){
                            System.out.println("정보가 존재하지 않습니다.");
                        }else if (logArr.size() != 0){
                            for (int i = 0; i < logArr.size(); i++) {
                                if (!logArr.get(i).get(0).equals(id)) {
                                    System.out.println("등록되지 않은 ID입니다.");
                                } else if (logArr.get(i).get(0).equals(id) && !logArr.get(i).get(1).equals(pw)) {
                                    System.out.println("비밀번호가 일치하지 않습니다.");
                                } else if (logArr.get(i).get(0).equals(id) && logArr.get(i).get(1).equals(pw)) {
                                    System.out.println("로그인 성공했습니다. 환영합니다, " + id + "님.");
                                    flag = true;
                                }
                            }
                        }
                    }

            }

        return flag;
    }
```
* 로그인 메소드
* 파라미터로 logArr을 받음. boolean 타입
* isBlank 메소드를 이용해 id와 비밀번호 공백인 경우 로그인 불가하도록 처리.
* 공백 검증 통과하면 1차적으로 등록된 정보가 없을 시에 정보 없음 출력.
* 등록된 정보가 있을 경우, id와 비밀번호 입력 시 기존에 저장된 id와 대조하여 없을 경우 로그인 불가 + 메시지 출력.
* id는 일치하는데 비밀번호가 일치하지 않을 경우 로그인 불가 + 메시지 출력.
* id와 비밀번호가 모두 일치할 시 로그인 성공 메시지와 함께 id 출력.

----------------------------------------------------------------------------------

## 5. input
```java
public void input(List<ArrayList<String>> inpArr) throws IOException {

        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        ArrayList<String> arr = new ArrayList<>();

        System.out.println("날짜를 입력해 주십시오. ex)2021.11.08");
        String date = br.readLine();
        System.out.println("메모를 입력해 주십시오.");
        String memo = br.readLine();
        System.out.println("수입금액을 입력해 주십시오.");
        String income = br.readLine();
        System.out.println("지출금액을 입력해 주십시오.");
        String outcome = br.readLine();

        if(inpArr.size() == 0){
            arr.add("1");
        }else if(inpArr.size() != 0) {
            int num = Integer.parseInt(inpArr.get(inpArr.size()-1).get(0));
            arr.add(Integer.toString(num + 1));
        }
        arr.add(date);
        arr.add(memo);
        arr.add(income);
        arr.add(outcome);
        inpArr.add(arr);

        System.out.println("자료 입력을 완료했습니다.");

    }
```
* 가계부 등록 메소드
* 파라미터로 inpArr을 받음. void 타입
* BufferedReader를 이용해 readLine메소드로 한 줄씩 정보를 입력.
* 순번 입력을 위해 저장된 데이터가 없는 상태에서 최초 입력 시 "1" 저장. 그 후엔 inpArr의 size를 이용해 가장 마지막 데이터의 순번에 1씩 증가.
* arr콜렉션에 각 데이터를 add한 후 inpArr에 arr을 add함.

----------------------------------------------------------------------------------

## 6. remove
```java
public void remove(List<ArrayList<String>> arr) throws IOException{

        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        System.out.println("삭제할 자료 번호를 입력하십시오.");
        String num = br.readLine();

        if(arr.size() == 0) {
            System.out.println("삭제 가능한 자료가 존재하지 않습니다.");
        }else if(arr.size() != 0) {
            for (int i = 0; i < arr.size(); i++) {
                if (arr.get(i).get(0).equals(num)) {
                    arr.remove(Integer.parseInt(num) - 1);
                    System.out.println(num + "번 자료가 삭제되었습니다.");
                } else if (!arr.get(i).get(0).equals(num)) {
                    System.out.println("해당 자료가 존재하지 않습니다.");
                }
            }
        }

    }
```
* 자료 삭제 메소드
* 파라미터로 inpArr을 받음. void 타입
* inpArr의 size가 0일 때는(데이터가 없을 경우) 삭제 불가능 메시지 출력. size가 0이 아닐 경우(데이터가 있을 경우) 삭제가능
* input메소드에서 자료 등록 시 자동으로 입력된 순번을 입력하면 해당 순번의 데이터가 삭제됨. 만일 해당 순번이 존재하지 않을 경우 메시지 출력

----------------------------------------------------------------------------------

## 7. printBook
```java
public void printBook(List<ArrayList<String>> arr){

        if(arr.size() == 0){
            System.out.println("등록된 자료가 없습니다.");
        }else if(arr.size() != 0){
            System.out.println("순번       날짜          적요           수입           지출          잔액");
            System.out.println("----------------------------------------------------------------------");
            for(int i = 0; i < arr.size(); i++){
                System.out.print(arr.get(i).get(0)+ "     " + arr.get(i).get(1) + "       " + arr.get(i).get(2) + "         " + arr.get(i).get(3) + "          " + arr.get(i).get(4) + "\n");
            }
        }


    }
```
* 가계부 자료 출력 메소드
* 파라미터로 inpArr을 받음. void 타입
* inpArr의 size가 0일 경우(데이터가 없는 경우) 등록 자료 없음 메시지 출력. size가 0이 아닐 경우 데이터 출력
* inpArr안에 포함된 ArrayList 객체에 저장된 데이터를 순서대로 출력