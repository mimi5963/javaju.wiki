# 클래스 이전 문법 

## 기본 데이터 배열 
* 1 초기화 <p>
-int[] arr = new int[] or int[] arr = {데이터} <p>
-int[] arr; -> arr = new int[]{데이터} <p>
길이가 0인 배열 선언가능 하다는점 <p>
배열은 기본형 데이터가 아니라, 참조형 데이터 따라서 변수도 참조형 변수이다(주소를 저장)<p>

* 2 배열의 복사 <p>
for문을 이용해서 복사할 수 있다. 기존 참조변수가 다른 배열을 가리키면 기존 배열은 사라진다.<p>
System.arraycopy(참조,참조번호,복사대상,대상위치,길이) --간단하게 복사 가능<p>

* 3  배열의 출력<p>
for문 이용해서 출력할 수 있다.<p>
Arrays.toString(배열) -> 문자열로 바뀌어서 출력됨 (import java.util*; 필요하다)<p>

### 배열의 활용
* 총합과 평균, 최댓값과 최솟값 찾기, 배열 섞기, 임의의 값으로 채우기,버블정렬,빈도수 구하기 (아주쉬운예제)<p>
* 대부분의 예제에서 Math.random을 사용함 (0.0~1.0 <-포함x 랜덤한 수를 리턴함 *값을 통해 원하는 값 유도할 수 있다)<p>
* 배열의 섞기에서 자리 바꾸기를 사용하는데, 배열의[0]과 랜덤 n을 계속 교환해주는 것으로도 신나게 섞기 가능 

## 문자열 배열<p>

* String 배열의 선언 및 초기화 <p>
String[] arrSt = new String[3] ---기본자료형과 다를 것 없지만 명확하게 다른점은 <p>
arrSt[index] = new String("st") --참조형의 배열이라는 점이다. 따라서 배열의 이름은 첫 원소의 주소 -> 첫 원소(참조형) 문자열 주소 <p>

### char[]와 String <p>
String은 char[]에 메써드를 추가한 것 뿐이다.<p>
차이점은 char[]는 기본자료형 배열로 배열 안에 값을 변경하면, 배열의 값이 변경되는 것 <p>
String은 읽기만 가능하고 변경 불가 -> String 변수에 담긴 값을 변경하는 것은 값 자체의 변경이 아니라 새로운 String을 생성하고 주소 다시 변수에 담는 과정<p>

* String 주요 메서드
변수명.charAt(index), 변수명.substring(int from, int to) - 범위 내의 문자 String으로 반환 <p>
변수명.toCharArray() -> String to char[] <p>
   <p>
* String to char[] and char[] to String<p>
char[] chArr ={'A','B','C','D'};<p>
String str = new String(chArr); -->new String에 문자열 혹은 char[]형 변수(참조형)<p>  
char[] temp = str.toCharArray(); <p> 


# 클래스 (ch6,ch7) <p>

## ch6 <p>
