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