## 생성자 (constructor)
### 1Day
> Test
````
package jdj_level2;
class info{
	public info(int a,int b) {
		System.out.println("입력한 정보로 셋팅.");
	cost=a;
	people=b;
	}
	public info() {
		System.out.println("안녕하세요!!");
	}
	public info(String irum) {
		System.out.println(irum+"는 200원 입니다.");
	}
	private int cost;
	private int people;
	public void prn_calc(){
		System.out.printf("1인당 가격=%d 전체가격=%d\n",cost,cost*people);
	}
}
public class Constructor2_1day{
public static void main(String[] args) {
	info cost=new info(5000,2);
	info cost1=new info("바나나");
	cost.prn_calc();
   }
}
````
> 결과
````
입력한 정보로 셋팅.
바나나는 200원 입니다.
1인당 가격=5000 전체가격=10000
````
1. **오버로딩: 생성자,메소드의 매개변수타입(개수)를 다르게 받아 들여서 서로다른 결과를 출력하는 성질**
2. **오버라이딩: 부모 메소드의 형식은 동일하지만 동작만 다르게 실행**

## 생성자 (constructor)와 상속(extend)
### 2day
> test
````
package jdj_level2;
class super_sample{
	private String irum;
	public super_sample(){
		System.out.println("슈퍼클래스.");
	}
	public super_sample(String irum){
		this.irum=irum;
		System.out.println(irum+"님 안녕하세요.");
	}
	
	public void roan_info(String place_in){
		if (place_in=="복숭아" || place_in=="딸기" || place_in=="수박")
			System.out.println("과일");
		else
		   System.out.println(irum+"님.");
	}
}

class child_sample extends super_sample{	
	public child_sample(){ 
		//super(); 
		System.out.println("서브클래스.");
	}
	public child_sample(String irum){ 
		super(irum);
		System.out.println("t11");
	}
	
}
public class Extend_2day {
public static void main(String[] args){
	child_sample mychild=new child_sample();
	child_sample mychild1=new child_sample("Test");
	mychild.roan_info("복숭아");
	mychild1.roan_info("바나나");
  }
}
````
> 결과
````
Test님 안녕하세요.
t11
과일
Test님.
````

## 추상클래스 (abstract class)
### 3 day
> test
```
package jdj_level2;
abstract class banquet{
		protected String res_name;
		protected int res_inwon;
		public void res_info(String name, int res_inwon) {
			this.res_name=name;
			this.res_inwon=res_inwon;
		}
		public abstract void tot_pay(int basic_cost, int use_cost);
       }
class birth_party extends banquet {
	public void tot_pay(int basic_cost, int use_cost) {
		int pay_calc=0;   //초기값
		pay_calc=basic_cost*res_inwon+use_cost+20000;
		System.out.println("생일파티기본비용"+pay_calc);
	    }
}
public class Abstract_3day {
	public static void main(String[] args) {
        birth_party Mybirth=new birth_party();
        Mybirth.res_info("홍길동",8);
        Mybirth.tot_pay(18000, 100000);
	}
}
```
> 결과
```
생일파티기본비용264000
```
1. 추상클래스:객체는 생성할 수 없고 하위 크래스로 상속만 가능한 클래스
            :하위 클래스는 반드시 추상메소드를 전부 구현
2. 추상클래스는 바로 객체를 생성하지 못한다.

## 인터페이스 (interface)
### 4day
> test
```
package jdj_level2;
interface Intogether{
	public void info_cost(int type_info);
}
class mng_banquet implements Intogether{
	int inwon;
	private int cost;
	public void info_cost(int type_info) {
		if(type_info==1)
			cost=9000;
		else if(type_info==2)
			cost=15000;
	}
	public void info_prn() {
		System.out.println("가격정보="+inwon*cost);
	}
}

public class Interface_4day {
	public static void main(String[] args) {
		mng_banquet mybanquet=new mng_banquet();
		mybanquet.inwon=5;
		mybanquet.info_cost(2);
		mybanquet.info_prn();
		
	}
}
```
> 결과
```
가격정보=75000
```
1. 클래스의 메소드를 선언만 하고 서브클래스에서 이를 정의하도록 함. (추상클래스와 비슷한 구조)
2. implements=구현하다

## ArryList class 구조변환
### 5day
> test
```
package jdj_level2;
import java.util.*;

public class ArrayListClass_6day {
	public static void main(String[] args) {
		ArrayList<String> Mylist=new ArrayList<>();
		Mylist.add("안녕");
		Mylist.add("하");
		Mylist.add("세요");
		System.out.println(Mylist);          //집합
		System.out.println(Mylist.get(1));   
		System.out.println("현재 저장사이즈="+Mylist.size());
		Mylist.add("바나나");
		Mylist.add(2,"키위");
		System.out.println(Mylist);
		System.out.println("현재 저장사이즈="+Mylist.size());
		Mylist.remove("키위");       //키위를 지운다.
		System.out.println(Mylist);
		Mylist.set(2, "이름");       //2번째를 수정한다.
		System.out.println(Mylist);
		for(int i=0;i<Mylist.size();i++) {
			System.out.println(Mylist.get(i)+"/");
		}
		for(String a : Mylist)
			System.out.println(a +"/");
	}
}
```
> 결과
```
[안녕, 하, 세요]
하
현재 저장사이즈=3
[안녕, 하, 키위, 세요, 바나나]
현재 저장사이즈=5
[안녕, 하, 세요, 바나나]
안녕/
하/
이름/
바나나/
안녕/
하/
이름/
바나나/
```

## ArrayList2
### 6day
> test
```
package jdj_level2;
import java.util.*;
public class ArryList2 {
	public static void main(String[] args) {
		//문자배열인 경우 Arraylist 변환
//	String[] a=new String[] {"바나나","사과","블루베리"};
//	List<String> fruit=new ArrayList<>(Arrays.asList(a));
//	System.out.println("리스트변환결과"+fruit);
//	fruit.set(2, "배");  //변경
//	fruit.add(0, "딸기"); //추가
//	System.out.println("수정후리스트변환결과"+fruit);
		int [] b= {10,20,30,40};
		List<Integer> Myb=new ArrayList<>();
		for(int a:b) {                  //참조변수 a생성
			Myb.add(a);                 //a추가
		}
		Myb.add(2,25);
		System.out.println("리스트변환결과"+Myb);			
	}
}
```
> 결과
```
//리스트변환결과[바나나, 사과, 블루베리]
//수정후리스트변환결과[딸기, 바나나, 사과, 배]
리스트변환결과[10, 20, 25, 30, 40]
```

## HashSet class
### 7day
> test
```
package jdj_level2;
import java.util.*;
public class HashSet1_7day {
	public static void main(String[] args) {
		Set<String>a=new HashSet<>();
		a.add("바나나");
		a.add("배");
		a.add("사과");
		a.add("사과");
		System.out.println("항목="+a);
		System.out.println("원소개수="+a.size());
		if(a.contains("바나나")==true)
			System.out.println("바나나는 존재하는 항목입니다.");
	}
}
```
> 결과
```
항목=[배, 사과, 바나나]
원소개수=3
바나나는 존재하는 항목입니다.

```
1. Set 인터페이스 : 자료순서를 유지하지 않고 중복을 허용하지 않음
2. HashSet : 내부적으로 해싱을 이용하여 구현
3. HashSet은 중복을 허용하지 않는다. ☆
> test2
```
package jdj_level2;
import java.util.*;
public class HashSet2_7day {

	public static void main(String[] args) {
		String[] a= {"사과","배","감"};
		Set<String>b=new HashSet<>();
        for(String c:a)
        	b.add(c);
        
        Set<String>Myset=new HashSet<>();
        Myset.add("사과");
        Myset.add("배");
        Myset.add("감");
        Myset.add("감");
        System.out.println("b요소의 코드="+b.hashCode());
        System.out.println("Mya요소의 코드="+Myset.hashCode());
        System.out.println("두 객체가 같은지 여부="+(b==Myset));
        System.out.println("두 객체가 같은지 여부2="+Myset.equals(b));
	}
}
```
> 결과
```
b요소의 코드=1665552
Mya요소의 코드=1665552
두 객체가 같은지 여부=false
두 객체가 같은지 여부2=true
```
1. == : 참조하는 주소가 똑같나?
2. equals : 내용이 똑같나?

## HashMap
### 8day
> test
```
package jdj_level2;
import java.util.*;
public class HashMap2_8day {
	public static void main(String[] args) {
		Map<String,Integer>A=new HashMap<>();
		A.put("바나나",1000);
		A.put("사과",2000);
		A.put("딸기",1000);
		A.put("배",3000);
		A.put("감",4000);
		System.out.println("키갑="+A.keySet());
		System.out.println("결과값"+A.entrySet());
		int i=0;
		for(String k:A.keySet()) {
			i=i+1;
			System.out.println(i+"번 상품의 가격정보="+A.get(k));
		}
		Iterator<String> B=A.keySet().iterator();
		while(B.hasNext()) {
			String k=B.next();
			System.out.print("과일명:"+k+" 가격:"+A.get(k));
		}
	}
}
```
> 결과
```
키갑=[배, 감, 사과, 바나나, 딸기]
결과값[배=3000, 감=4000, 사과=2000, 바나나=1000, 딸기=1000]
1번 상품의 가격정보=3000
2번 상품의 가격정보=4000
3번 상품의 가격정보=2000
4번 상품의 가격정보=1000
5번 상품의 가격정보=1000
과일명:배가격:3000과일명:감가격:4000과일명:사과가격:2000과일명:바나나가격:1000과일명:딸기가격:1000
```
1. 값은 중복될 수 있지만, 키는 중복될 수 없다.

## 제네릭(generic)
### 9day
> test
```
package jdj_level2;
class MakeGeneric<T>{
	private T object;
	public void makeget() {
		System.out.println("전달받은 값="+this.object);
	}
		public void makeset(T object) {
			this.object=object;
		}
}
public class Generic_9day {

	public static void main(String[] args) {
		MakeGeneric<String>A=new MakeGeneric<>();
		A.makeset("바나나");
		A.makeget();
	}
}
```
> 결과
```
전달받은 값=바나나
```
## 연회예약 프로그램 만들기
### 10day
> Index
```
package jdj_level2;

public abstract class Index_10day {
	public Index_10day() {
		System.out.println("연회전문 예약 서비스");
	}
	protected int people;
	final int perpeople_cost=50000;      //final=고치지못하도록 상수로 만듬
	final int deco_basic=3000;
	
	public void set_people(int people) {
		this.people=people;
	}
	public abstract long calcdeco_cost();
	public abstract void calctot_cost();
}
```
> workshop 워크샵 선택시 화면
```
package jdj_level2;

public class WorkShop_10day extends Index_10day{
	public WorkShop_10day() {
		System.out.println("워크샵 세미나 예약");
	}
	final int perpeople_drinkcost=7500;
	public long calcdeco_cost() {
		long drinkpay=(people*perpeople_drinkcost)+(people*deco_basic);
		System.out.println("워크샵 테이블 테코레이션 비용="+drinkpay);
		return drinkpay;
	}
	public void calctot_cost() {
		long tot=calcdeco_cost()+(perpeople_cost*people);
		System.out.println("워크샵 총 예상비용="+tot);
	}
}
```
> birth 생일파티 선택시 화면
```
package jdj_level2;
import java.util.*;
public class Birth_10day extends Index_10day{
	private int cakesize;
	final int persize_cost=2000;
	public Birth_10day() {
		System.out.println("생일파티 예약");
	}
	public void calc_cake(String cakekind) {
		Map<String,Integer>cake=new HashMap<>();
		cake.put("루비", 15);
		cake.put("사파이어", 18);
		cake.put("다이아몬드", 21);
		this.cakesize=cake.get(cakekind);
	}
	public long calcdeco_cost() {
		int cake_cost;
		long cakedeco_cost;
		cake_cost=cakesize*persize_cost;
		cakedeco_cost=cake_cost+(people*deco_basic);
		System.out.println("케익테이블 테코레이션 기본비용="+cakedeco_cost);
        return cakedeco_cost;
	}
	public void calctot_cost() {
		long tot=calcdeco_cost()+(perpeople_cost*people);
		if(people>=15) {
			tot+=30000;
			System.out.println("생일파티 총예상비용(15명이상이면 초과부담3만원 추가)="+tot);
		}
	}
}
```
> Main 화면
```
package jdj_level2;
import java.util.Scanner;
public class Main_10day {

	public static void main(String[] args) {
		int gubun,person;
		String cakekind;
		System.out.println("예약하실 연회의 종류를 선택하세요.(1.워크샵/세미나, 2.생일파티/기념일)");
		Scanner scanner=new Scanner(System.in);
		gubun=scanner.nextInt();
		System.out.println("모임인원을 입력하세요.");
		Scanner scanner1=new Scanner(System.in);
		person=scanner1.nextInt();
		if (gubun==1) {
			WorkShop_10day myworkshop=new WorkShop_10day();
			myworkshop.set_people(person);
			myworkshop.calctot_cost();
		}
		else if(gubun==2) {
			System.out.println("사용하실 케익의 종류를 선택하세요.(루비/사파이어/다이아몬드)");
			Scanner scanner2=new Scanner(System.in);
			cakekind=scanner2.next();
			Birth_10day mybirth=new Birth_10day();
			mybirth.set_people(person);
			mybirth.calc_cake(cakekind);
			mybirth.calctot_cost();
		}
	}

}
```
> 결과
```
예약하실 연회의 종류를 선택하세요.(1.워크샵/세미나, 2.생일파티/기념일)
1                   //입력
모임인원을 입력하세요.
10                  //입력
연회전문 예약 서비스
워크샵 세미나 예약
워크샵 테이블 테코레이션 비용=105000
워크샵 총 예상비용=605000
```

1. generic:클래스 내부에서 사용할 자료형을 미리 정의하여 타입의 안정성을 제공하는 기능

## 문자열 (String class)
### 11day
>Test
```
package jdj_level2;
public class StringClass_11day {
	public static void main(String[] args) {
		int result;
		String A="안녕";
		String B="자바";
		String C="자바자바";
		if((result=B.compareTo(C))==0) {            //두 string 객체안의 문자열 비교(=0,>1,<-1)
			System.out.println("일치합니다.");
		}
		else {
			System.out.println("불일치합니다. 결과값="+result);
		}
		int i;
		String a="good python program";
		String b=a.substring(5); //a의 다섯번째 문자부터 끝까지 b에 저장.
		String c=a.replaceAll("python", "java");  //문자열 python을 java로 바꾼다
		System.out.println("5번째 이후 문자열="+b);
		System.out.println("변경된 문자열="+c);
		i=c.indexOf('j');               //J라는 문자열을 찾는다.
		if(i==-1) {                
			System.out.println("해당문자가 존재하지 않음.");
		}
		else {
			System.out.println("해당문자가 "+i+"번째 존재합니다.");
		}
	}
}
```
> 결과
```
불일치합니다. 결과값=-2
5번째 이후 문자열=python program
변경된 문자열=good java program
해당문자가 5번째 존재합니다.
```
1. String:변경이 불가능한 class이다.

## StringBuffer, String joiner
### 12day
> Test1[StringBuffer]
```
package jdj_level2;
public class StringBufferClass_12day {
	public static void main(String[] args) {
		String a="oracle";
		String b="java";
		StringBuffer ab=new StringBuffer();
		ab.append(a);           //추가
		ab.append(b);
		String joinresult=ab.toString();
		System.out.println(joinresult);
	}
}
```
> 결과
```
oraclejava
```
1. StringBuffer=StringBuilder(연산속도가 더 빠름)
2. StringBuffer:문자열의 지속적 변경이나 조정 작업 등에 빠르게 동작하기 위한 클래스
> Test2[StringJoiner]
```
package jdj_level2;
import java.util.Arrays;
import java.util.StringJoiner;
import java.util.*;
public class StringJoiner_12day {
	public static void main(String[] args) {
		StringJoiner a=new StringJoiner("/","(",")").add("사과").add("사과"); 
		                              //구분자 /를 추가,제일앞자리에(,뒷자리에)추가
		a.add("사과");        //요소추가
		a.add("바나나");
		a.add("딸기");
		String result=a.toString();
		//=String result=new StringJoiner("-").add("사과").add("바나나").add("딸기");
		System.out.println("결과는="+result);		
        //기본 join
		String join1=String.join(",", "바나나","딸기","사과");  
		System.out.println("결과="+join1);
		//배열에서 join메소드
		String[] arr= {"사과","바나나","딸기"};
		String A=String.join("/", arr);
		System.out.println("결과="+A);		
	}
}
```
> 결과
```
결과는=(사과/사과/사과/바나나/딸기)
결과=바나나,딸기,사과
결과=사과/바나나/딸기
```
1. StringJoiner:문자열 연결시 구분자를 추가.

## Calendar class
### 13day
> Test
```
package jdj_level2;
import java.util.Calendar;
public class CalendarClass_13day {
	public static void main(String[] args) {
		int y,m,d;
		Calendar A=Calendar.getInstance();    //new연산자 대신 getInstance 사용.
		y=A.get(A.YEAR);
		m=A.get(A.MONTH);                 //MONTH는 0부터 시작.
		d=A.get(A.DATE);
		System.out.println("현재년도:"+y+"년"+(m+1)+"월"+d+"일");
	}
}
```
> 결과
```
현재년도:2018년1월14일
```
1. calendar class:날짜,시간을 제공.

## SimpleDateformat
### 14day
> Test
```
package jdj_level2;
import java.time.*;
import java.util.Scanner;
public class Scanner_14day {
	public static void main(String[] args) {
		int y,m,d;
		System.out.println("년도 입력");
		Scanner scanner=new Scanner(System.in);
		m=scanner.nextInt();
		System.out.println("월입력");
		Scanner scanner2=new Scanner(System.in);
		y=scanner.nextInt();
		System.out.println("일  입력");
		Scanner scanner3=new Scanner(System.in);
		d=scanner.nextInt();
		
		LocalDate mydate=LocalDate.now();
		LocalDate yourdate=LocalDate.of(2017,3,11);
		/*until메소드를 이용한 날짜 차이계산
		Period p=mydate.until(yourdate);*/
		//period의 between메소드를 이용한 날짜 차이계산
		Period p=Period.between(mydate, yourdate);
		System.out.println("년도 차이="+p.getYears());
		System.out.println("개월 차이="+p.getMonths());
		System.out.println("일 차이="+p.getDays());
	}
}
```
> 결과
```
년도 입력
2000             //입력
월입력
12               //입력
일  입력
22               //입력
년도 차이=0
개월 차이=-10
일 차이=-3
```
* 예외처리:프로그램 실행시 발생할 수 있는 예외적 상황을 의미->예외 바생시 예외클래스의 오브젝트가 생성
## File class
### 15day
> Test
```
package jdj_level2;
import java.io.File;
public class FileClass_15day {

	public static void main(String[] args) {
		//파일을 출력
		File f=new File("d:\파일이름.txt");
		if(f.exists()) {
			System.out.println("파일의 경로:"+f.getAbsolutePath());		
		}
		//파일이름 변경
		File f1=new File("d:\파일이름1.txt");
		File f2=new File("d:\파일이름2.txt");
		if(f1.exists()) {
			f1.renameTo(f2);
			System.out.println("이름이 변경되었습니다."); 
		}
		//모든 폴더 출력
		File[] ff=new File("d:\파일리스트").listFiles();
		for(int i=0;i<ff.length;i++) {
			if(ff[i].isDirectory())
			System.out.println("폴더명="+ff[i]);
			else
				continue;
		}
		//파일을 가져오기
		File[] ff=new File("d:\폴더명").listFiles();
		for(int i=0;i<ff.length;i++) {
			System.out.println("파일목록="+ff[i]);
		}
	}
}
```

## BufferedTeader
### 16day
> Test
```
package jdj_level2;
import java.io.BufferedReader;
import java.io.File;
import java.io.FileReader;
public class BufferedReader_16day {
	public static void main(String[] args) {
		//파일 읽어오기
		String a;
		try {
		File f=new File("d:/Test.txt");
		FileReader fr=new FileReader(f);
		BufferedReader br=new BufferedReader(fr);
		while((a=br.readLine())!=null) {
			System.out.println(a);
		}
	   }
		catch(Exception e) {
			e.printStackTrace();
		}
	}
}
```

## Writer
### 17day
> Test1[FileWriter]
```
package jdj_level2;
import java.io.File;
import java.io.FileWriter;
public class FileWriter_17day {
	public static void main(String[] args) {
		//파일 출력하기
		String a;
		try {
			File f=new File("d:/Test1.txt"); //d드라이브에 Test1이라는 txt파일을 만든다
			FileWriter fw=new FileWriter(f);
			fw.write("테스트,테스트 \r\n");          //Test1파일의 출력할 내용
			fw.write("테스트,123 \r\n");          // \r\n=enter
			fw.write("테스트,456 \r\n");
			fw.write("테스트,789");
			fw.close();
		}
		catch(Exception e) {
			e.printStackTrace();
		}
	}
}
```
> 결과
```
/Test1파일 생성
테스트,테스트 
테스트,123 
테스트,456 
테스트,789
```
> Test2[BufferedWriter]
```
package jdj_level2;
import java.io.BufferedWriter;
import java.io.File;
import java.io.FileWriter;
public class BufferedWriter_17day {
	public static void main(String[] args) {
		//파일 출력하기
				try {
					File f=new File("d:/Test2.txt"); //d드라이브에 Test2이라는 txt파일을 만든다
					FileWriter fw=new FileWriter(f);
					BufferedWriter bw=new BufferedWriter(fw);
					bw.write("테스트,테스트 ");          //Test2파일의 출력할 내용
				    bw.newLine();
				    bw.write("테스트,테스트 "); 
					bw.close();
				}
				catch(Exception e) {
					e.printStackTrace();
				}		
	}
}
```
> 결과
```
/Test2파일 생성
테스트,테스트 
테스트,테스트 
```