# Day 1 학습일지

## 학습내용
* Git과 GitHub 사용법에 대해
* GitHub Repository 생성 및 관리
* Git 필수명령어 숙지 - clone, add, commit, push
* 객체지향 생활 체조 원칙
  * 규칙 1: 한 메서드에는 두단계 이내 들여쓰기
  * 규칙 2: else 사용 지양하기
  * 규칙 5: 줄여쓰지 않는다(축약 금지).
  * 메소드의 크기는 20줄 이내로
  * 한 메소드는 한 가지 일을 하도록

-------------------------------------

## 풀어본 문제들
### 두 수 비교하기
* 두 정수 A와 B가 주어졌을 때, A와 B를 비교하는 프로그램을 작성하시오.
* 첫째 줄에 다음 세 가지 중 하나를 출력한다.
  * A가 B보다 큰 경우에는 '>'를 출력한다.
  * A가 B보다 작은 경우에는 '<'를 출력한다.
  * A와 B가 같은 경우에는 '=='를 출력한다.

```java
public static void main(String[] args){

        System.out.println("비교할 두 숫자를 입력해주십시오.");

        Scanner scanner = new Scanner(System.in);
        int first = scanner.nextInt();
        int second = scanner.nextInt();


        if(first < -10000){
            System.out.println("첫 숫자는 -10000 이상으로 입력해 주십시오.");
        }else if(second > 10000) {
            System.out.println("두 번째 숫자는 10000 이하로 입력해 주십시오.");
        }else if(first > second){
            System.out.println(">");
        }else if(first < second){
            System.out.println("<");
        }else if(first == second){
            System.out.println("==");
        }

    }
```

Scanner를 통해 두 가지 수를 입력 받은 후에 if조건문으로 처리하였다.

### 시험성적
* 시험 점수를 입력받아 90 ~ 100점은 A, 80 ~ 89점은 B, 70 ~ 79점은 C, 60 ~ 69점은 D, 나머지 점수는 F를 출력하는 프로그램을 작성하시오.

```java
public static void main(String[] args){

        System.out.println("시험성적을 입력해주십시오.");

        Scanner scanner = new Scanner(System.in);
        int grade = scanner.nextInt();


        if(grade > 100){
            System.out.println("100점을 초과할 수 없습니다.");
        }else if(grade >= 90){
            System.out.println("A");
        }else if(grade >= 80){
            System.out.println("B");
        }else if(grade >= 70){
            System.out.println("C");
        }else if(grade >= 60){
            System.out.println("D");
        }else if(grade >= 0){
            System.out.println("F");
        }else{
            System.out.println("0점 미만은 입력할 수 없습니다.");
        }

    }
```

Scanner를 통해 성적을 입력 받고 if문을 이용해 점수 범위 지정하여 처리하였다.

### 윤년
* 연도가 주어졌을 때, 윤년이면 1, 아니면 0을 출력하는 프로그램을 작성하시오.
* 윤년은 연도가 4의 배수이면서, 100의 배수가 아닐 때 또는 400의 배수일 때이다.
* 예를 들어, 2012년은 4의 배수이면서 100의 배수가 아니라서 윤년이다. 1900년은 100의 배수이고 400의 배수는 아니기 때문에 윤년이 아니다. 하지만, 2000년은 400의 배수이기 때문에 윤년이다.

```java
public static void main(String[] args){

        System.out.println("연도를 입력해주십시오.");

        Scanner scanner = new Scanner(System.in);
        int year = scanner.nextInt();

        if(year < 1){
            System.out.println("연도는 1보다 크거나 같아야 합니다.");
        }else if(year > 4000){
            System.out.println("연도는 4000보다 작거나 같아야 합니다.");
        }else if(year % 4 == 0 && year % 400 == 0){
            System.out.println("1");
        }else if(year % 4 == 0 && year % 100 != 0){
            System.out.println("1");
        }else{
            System.out.println("0");
        }

    }
```
역시 동일하게 Scanner를 통해 연도를 입력받고, if문으로 복합 조건 처리하였다.

### 사분면 고르기
* 좌표가 (12, 5)인 점 A는 x좌표와 y좌표가 모두 양수이므로 제1사분면에 속한다. 점 B는 x좌표가 음수이고 y좌표가 양수이므로 제2사분면에 속한다.
* 점의 좌표를 입력받아 그 점이 어느 사분면에 속하는지 알아내는 프로그램을 작성하시오. 단, x좌표와 y좌표는 모두 양수나 음수라고 가정한다.

```java
public static void main(String[] args){

        System.out.println("정수 2개를 입력해주십시오.");

        Scanner scanner = new Scanner(System.in);
        int num1 = scanner.nextInt();
        int num2 = scanner.nextInt();

        if(num1 < -1000 || num1 > 1000 || num1 == 0){
            System.out.println("첫 정수는 -1000 이상, 1000이하여야 하며 0과 같을 수 없습니다.");
        }else if(num2 < -1000 || num2 > 1000 || num2 == 0){
            System.out.println("두번째 정수는 -1000 이상, 1000이하여야 하며 0과 같을 수 없습니다.");
        }else if(num1 > 0 && num2 > 0){
            System.out.println("1사분면");
        }else if(num1 < 0 && num2 > 0){
            System.out.println("2사분면");
        }else if(num1 < 0 && num2 < 0){
            System.out.println("3사분면");
        }else if(num1 > 0 && num2 < 0){
            System.out.println("4사분면");
        }

    }
```

if문을 통해 복합 조건 지정하여 처리하였다.

### 별 찍기-1
* 첫째 줄에는 별 1개, 둘째 줄에는 별 2개, N번째 줄에는 별 N개를 찍는 문제

```java
public static void main(String[] args){

        System.out.println("숫자를 입력해주십시오.");

        Scanner scanner = new Scanner(System.in);
        int num = scanner.nextInt();

        if(num < 1 || num > 100) {
            System.out.println("숫자는 1 이상 100 이하여야 합니다.");
        }else{
            for (int i = 1; i <= num; i++) {
                for(int j = 1; j <= i; j++){
                    System.out.print("*");
                }
                System.out.println("");
            }
        }
    }
```

출력 결과
```
*
**
***
****
*****
```

### 별 찍기-2
* 첫째 줄에는 별 1개, 둘째 줄에는 별 2개, N번째 줄에는 별 N개를 찍는 문제
  하지만, 오른쪽을 기준으로 정렬한 별을 출력하시오.

```java
public static void main(String[] args){

        System.out.println("숫자를 입력해주십시오.");

        Scanner scanner = new Scanner(System.in);
        int num = scanner.nextInt();

        if(num < 1 || num > 100) {
            System.out.println("숫자는 1 이상 100 이하여야 합니다.");
        }else{
            for (int i = 1; i <= num; i++) {
                for(int j = num; j>0; j--){
                    if(i<j){
                        System.out.print(" ");
                    }else{
                        System.out.print("*");
                    }
                }
                System.out.println("");
            }
        }
    }
```
출력 결과
```
    *
   **
  ***
 ****
*****
```

### 별 찍기-3
* 첫째 줄에는 별 N개, 둘째 줄에는 별 N-1개, ..., N번째 줄에는 별 1개를 찍는 문제
```java
public static void main(String[] args){

        System.out.println("숫자를 입력해주십시오.");

        Scanner scanner = new Scanner(System.in);
        int num = scanner.nextInt();

        if(num < 1 || num > 100) {
            System.out.println("숫자는 1 이상 100 이하여야 합니다.");
        }else{
            for (int i = 1; i <= num; i++) {
                for(int j = i; j <= num; j++){
                    System.out.print("*");
                }
                System.out.println("");
            }
        }
    }
```

출력 결과
```
*****
****
***
**
*
```

### 별 찍기-4
* 첫째 줄에는 별 N개, 둘째 줄에는 별 N-1개, ..., N번째 줄에는 별 1개를 찍는 문제. 하지만, 오른쪽을 기준으로 정렬한 별을 출력하시오.

```java
public static void main(String[] args){

        System.out.println("숫자를 입력해주십시오.");

        Scanner scanner = new Scanner(System.in);
        int num = scanner.nextInt();

        if(num < 1 || num > 100) {
            System.out.println("숫자는 1 이상 100 이하여야 합니다.");
        }else{
            for (int i = 1; i <= num; i++) {
                for(int j = 1; j <= num; j++){
                    if(i>j) {
                        System.out.print(" ");
                    }else{
                        System.out.print("*");
                    }
                }
                System.out.println("");
            }
        }
    }
```

출력 결과
```
*****
 ****
  ***
   **
    *
```