## DTO(Data Transfer Object)
계층 간 데이터를 전달하기 위한 객체. <br/>
주로 View와 Controller사이에서 데이터를 주고 받는다.<br/>
getter와 setter 메소드 만을 갖고 다른 로직을 가지지 않는다.<br/>
setter를 사용하면 가변 객체로 활용할 수 있고 생성자를 사용해 초기화하면 불변 객체로 활용할 수 있다.<br/>


## VO(Value Object)
값 자체를 표현하는 객체이다. 불변 객체이다.<br/>
주소가 달라도 값이 같으면 같은 값으로 간주한다.<br/>
setter메소드를 가지지 않고 값을 생성자를 사용해서 초기화한다. <br/>
값을 비교하기 위해 equals와 hashCode메소드를 오버라이딩 해야 한다.<br/>


## Entity
실제 DB 테이블과 매핑되는 핵심 클래스로 테이블을 생성하고 스키마를 변경하는 기준이다.<br/>
요청이나 응답값을 전달하는 클래스로 사용하면 안된다. <br/>
-> view가 변경될 때마다 변경되기 때문<br/>
비즈니스 로직을 포함할 수 있다.<br/>

### DTO와 Entity를 구분해서 사용해야 하는 이유
DTO는 요청에 따라 변경될 수 있는데 Entity는 속성값을 변경하면 영속성 모델을 표현한 Entity의 순수성이 모호해지기 때문에 둘을 구분해야 한다.<br/>


||DTO|VO|Entity|
|---|:---:|:---:|:---:|
|용도|계층 간 데이터 전달|값 표현|데이터베이스와 매핑|
|가변/불변|둘 다 가능|불변|둘 다 가능|
|로직 포함|X|O|O|
<br/>

[참고] [https://tecoble.techcourse.co.kr/](https://tecoble.techcourse.co.kr/post/2021-05-16-dto-vs-vo-vs-entity/)
