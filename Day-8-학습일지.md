## 가계부 기능 추가
- 자동 저장 기능을 추가한다. 프로그램 종료 후 다시 시작해도 데이터가 보존되도록 구현해 보자.
- 소비 유형을 추가한다. (현금 / 카드)
--------------------------------------------------------------
### 자동 저장 기능 추가

#### dataWrite()
- 입력한 데이터를 파일로 저장하는 메소드
```java
public void dataWrite(List<String> dataArr) throws IOException {


        String directory = "c:\\AccountBook\\accountbook.csv";

        BufferedWriter bw = Files.newBufferedWriter(Paths.get(directory), Charset.forName("MS949"), StandardOpenOption.CREATE, StandardOpenOption.APPEND);

        for(int i = 0; i < dataArr.size(); i++){
            bw.write(dataArr.get(i));
            if(i<dataArr.size()-1){
                bw.write(",");
            }
        }
        bw.newLine();

        bw.flush();
        bw.close();

        System.out.println("저장이 완료되었습니다.");

    }
```
- 데이터의 저장 상태를 즉시 알아보기 쉽게 하기 위해 csv파일로 저장
- BufferedReader를 이용해 파일 경로를 받은 후 문자 인코딩 설정(기본인 UTF-8로 설정시 한글이 깨짐)
- 데이터 단위 입력 시 comma를 통해 각 단위를 구분하도록 설정

### 파일에서 데이터 자동으로 읽어오기

#### dataRead()
- 파일에서 데이터를 읽어 와 화면에 출력하는 메소드
```java
public List<List<String>> dataRead() throws IOException{

        List<List<String>> arrs = new ArrayList<>();
        List<String> arr = new ArrayList<>();
        List<String> data;
        String line = "";
        String directory = "c:\\AccountBook\\accountbook.csv";
        ArrayList<String> pi = new ArrayList<>();
        BufferedReader br = Files.newBufferedReader(Paths.get(directory), Charset.forName("MS949"));

            while(true){
                line = br.readLine();
                arr.add(line);
                if(line == null) break;
            }

            for(int i = 0; i < arr.size()-1; i++){
                data = Arrays.asList(arr.get(i).split(","));
                arrs.add(data);
            }

        return arrs;
    }
```
- dataWrite와 동일하게 BufferedReader를 사용하여 경로 지정한 후 언어 인코딩도 동일하게 설정.
- while문을 이용해 묶음 형태의 데이터를 List배열에 담은 후, 각 묶음 데이터를 comma로 쪼개어(split) 다시 List에 담음

### 지출 유형 추가
#### input()
- 가계부 정보 입력 메소드
```java
public List<String> input(List<List<String>> dataArr) throws IOException {

        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        List<String> arr = new ArrayList<>();

        System.out.println("날짜를 입력해 주십시오. ex)2021-01-01");
        String date = br.readLine();
        System.out.println("메모를 입력해 주십시오.");
        String memo = br.readLine();
        System.out.println("수입금액을 입력해 주십시오.");
        String income = br.readLine();
        System.out.println("지출금액을 입력해 주십시오.");
        String outcome = br.readLine();
        System.out.println("지출수단을 입력해 주십시오 ex)카드 or 현금");
        String money = br.readLine();

        if(dataArr.size() == 0){
            arr.add("1");
        }else if(dataArr.size() != 0) {
            int num = Integer.parseInt(dataArr.get(dataArr.size()-1).get(0));
            arr.add(Integer.toString(num + 1));
        }
        arr.add(date);
        arr.add(memo);
        arr.add(income);
        arr.add(outcome);
        arr.add(money);

        System.out.println("자료 입력을 완료했습니다.");

        return arr;
    }
```
- 가계부 입력 마지막에 지출수단 입력 추가