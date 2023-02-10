Criticla Section(임계영역)


<제한된 타입 파라미터>
 - T extends 상위타입 (인터페이스도 가능, 이 경우에도 extends 키워드 사용)
 - 타입 파라미터에 지정되는 구체적인 타입은 상위 타입이거나 상위 타입의 하위 또는 구현클래스만 가능
 - 메소드내에서 타입 파리미터 변수를 가지고 사용가능한 것은 상위 타입의 필드와 메소드로 제한된다.
 
 
 <와일드카드 타입>

<?> : Unbounded Wildcards (제한 없음)
    모든 클래스나 인터페이스가 올 수 있음

<? extends T> Upper Bounded Wildcards (상위 클래스 제한)
    T 타입이나 T의 하위타입만 올 수 있음

<? super T> Lower Bounded Wildcards (하위 클래스 제한)
    T 타입이나 T의 상위타입만 올 수 있음
	

Person <-------------------------- Worker
		|
		|
		+---------Student < -------------GraduateStudent
		
Course<?> : Person, Student, GraduateStudent 가 대상
Course<? extends Student> : Student, GraduateStudent 가 대상
Course<? super Worker> : Worker, Person 만 대상		


깃허브 안올라갈때 보기
https://m.blog.naver.com/sim4858/220924984480

<함수적 인터페이스>

 - 모든 인터페이스를 람다식의 타겟타입으로 사용할 수 없음
 - 람다식은 하나의 메소드를 정의
 - 하나의 추상메소드를 가지는 인터페이스만 람다식의 타겟 타입이 됨 (함수적 인터페이스)
 - 함수적 인터페이스 작성 시 실수를 방지하기 위해 컴파일러가 체킹해 주기를 원하는 경우
   @FunctioalInterface 어노테이션을 사용