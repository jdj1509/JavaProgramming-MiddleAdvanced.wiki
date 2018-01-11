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

```
> 결과
```

```
1. 추상클래스:객체는 생성할 수 없고 하위 크래스로 상속만 가능한 클래스
            :하위 클래스는 반드시 추상메소드를 전부 구현
2. 