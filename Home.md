## 생성자 (constructor)
### 1Day
> Test
````
package jdj_level2;
class info_sample{
	public info_sample(int a,int b) {
		System.out.println("입력한 정보로 셋팅.");
	cost=a;
	people=b;
	}
	public info_sample() {
		System.out.println("안녕하세요!!");
	}
	public info_sample(String goods_irum) {
		System.out.println(goods_irum+"는 200원 입니다.");
	}
	private int cost;
	private int people;
	public void prn_calc()
	{
		System.out.printf("1인당 가격=%d 전체가격=%d\n",cost,cost*people);
	}
}
public class Constructor2_1day
{
public static void main(String[] args) {
	info_sample mycost=new info_sample(5000,2);
	info_sample mycost1=new info_sample("바나나");
	mycost.prn_calc();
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