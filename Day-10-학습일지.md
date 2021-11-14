## 가계부 기능 추가
- 검색 기능을 구현한다. 적요, 날짜, 금액, 수입, 지출, 소비 유형별로 검색을 하고 결과를 표시할 수 있어야 한다.
----------------------------------------------------------------------------

### 통합 검색 기능
#### searchData()
```java
public void searchData(List<List<String>> arr) throws IOException {

        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        System.out.println("검색하실 키워드를 입력해 주십시오.");
        String str = br.readLine();
        String msg = "";

        System.out.println("검색어 : " + str);
        System.out.println("순번       날짜          적요           수입           지출          지출수단");
        System.out.println("------------------------------------------------------------------------");

        for(int i = 0; i < arr.size(); i++){
            for(int j = 0; j < arr.get(i).size(); j++){
                if(str.equals(arr.get(i).get(j))){
                    System.out.print(arr.get(i).get(0)+ "     " + arr.get(i).get(1) + "       " + arr.get(i).get(2) + "         " + arr.get(i).get(3) + "          " + arr.get(i).get(4) + "          " + arr.get(i).get(5) + "\n");
                }else if(!str.equals(arr.get(i).get(j))){
                    msg = "해당하는 자료가 존재하지 않습니다.";
                }

            }
        }
        System.out.println(msg);
    }
```
- BuffredReader를 통해 검색 키워드를 입력받고, 2중 for문으로 각 데이터와 대조한 후 일치하면 해당하는 row의 데이터를 출력.
- 키워드는 부분 검색이 되지 않으며, 완전히 일치해야 함

### 유형별 검색 메소드
#### searchCategoryData()
```java
public void searchCategoryData(List<List<String>> arr) throws IOException{

        String[] categories = {"순번", "날짜", "적요", "수입", "지출", "지출수단"};
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));

        System.out.println("1. 순번 2. 날짜 3. 적요 4. 수입 5. 지출 6. 지출수단");
        System.out.println("검색하실 유형의 번호를 입력해 주십시오.");

        int category = Integer.parseInt(br.readLine());

        System.out.println(categories[category-1]+ "에서 검색하실 단어를 입력해 주십시오.");

        String keyword = br.readLine();
        String msg = "";

        if(category > 6 || category < 0) {
            System.out.println("올바른 입력 범위가 아닙니다.");
        }else if (category > 0 && category < 7){
            System.out.println("유형 : " + categories[category-1] + ", 검색어 : " + keyword);
            System.out.println("순번       날짜          적요           수입           지출          지출수단");
            System.out.println("------------------------------------------------------------------------");
            for (int i = 0; i < arr.size(); i++){
                if(arr.get(i).get(category-1).equals(keyword)) {
                    System.out.println(arr.get(i).get(0) + "     " + arr.get(i).get(1) + "       " + arr.get(i).get(2) + "         " + arr.get(i).get(3) + "          " + arr.get(i).get(4) + "          " + arr.get(i).get(5));
                }else if(!arr.get(i).get(category-1).equals(keyword)){
                    msg = "해당하는 자료가 없습니다.";
                }
            }
            System.out.println(msg);
        }

    }
```
- 위 메소드에 category 선택 부분을 추가하여 유형 별로 검색을 할 수 있게 함
- 어느 부분이던 키워드만 일치하면 결과를 출력하던 searchData()와 다르게, 카테고리와 검색 키워드가 전부 일치할 경우 결과 출력