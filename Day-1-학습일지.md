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
1. 두 수 비교하기
<pre>
<code>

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

</code>
</pre>
