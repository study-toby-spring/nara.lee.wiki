* 오브젝트 사이의 의존정보는 일일이 자바 코드로 만들어주면 번거롭다. 대부분 틀에 박힌 구조가 반복되고 바뀔때마다 자바 코드를 다시 컴파일하는 것도 귀찮은 작업이다.

### XML의 장점
* 단순한 텍스트 파일이기 때문에 다루기 쉽다.
* 컴파일과 같은 별도의 빌드 작업이 없다.
* 환경이 달라져서 오브젝트의 관계가 바뀌는 경우에도 빠르게 변경사항을 반영할 수 있다.
* 스키마다 DTD를 이용해서 정해진 포멧을 따라 작성됐는지 손쉽게 확인할 수도 있다.

## 1.8.1 XML 설정
### @Bean 메소드를 통해 얻을 수 있는 빈의 DI 정보
* 빈의 이름: @Bean 메소드 이름, getBean()에서 사용된다
* 빈의 클래스: 빈 오브젝트를 어떤 클래스를 이용해서 만들지 정의
* 빈의 의존 오브젝트 : 빈의 생성자나 setter를 통해 의존 오브젝트를 넣어준다. *의존 오브젝트도 하나의 빈이므로* 이름이 있을 것이고, 그 이름에 해당하는 메소드를 호출해서 의존 오브젝트를 가져온다.

### XML 설정
* <beans> -> @Configuration
* <bean id="methodName" -> @Bean methodName()
* class="a.b.c...BeanClass"> -> return new BeanClass(); (*주의: 오브젝트를 만들 떄 사용하는 클래스 이름, 메소드 리턴 타입 적는 것 아님)
* XML에서는 리턴하는 타입을 지정하지 않아도 된다.
* <property> 태그를 사용해 의존 오브젝트와의 관계를 정의한다. <property> 태그틑 name과 ref라는 두개의 애트리뷰트를 갖는데 name은 프로퍼티의 이름이다. 이 프로퍼티 이름으로 setter를 알 수 있다. ref는 setter를 통해 주입해줄 오브젝트의 빈 이름이다. DI할 오브젝트도 역시 빈이다.
```
userDao.setConnectionMaker(connectionMaker());
<property name="connectionMaker" ref="connectionMaker" />
```

### XML의 의존관계 주입 정보
* <property> 태그의 name과 ref를 구분할 수 있어야 한다.
    * name: DI에서 사용할 setter(프로퍼티 이름)
    * ref:  주입할 오브젝트를 정의하는 빈 ID

#### 같은 인터페이스 타입의 빈을 여러 개 정의한 경우
```
<beans>
    <bean id="localDBConnectionMaker" class="...LocalDBConnectionMaker" />
    <bean id="testDBConnectionMaker" class="...TestDBConeectionMaker" />
    <bean id="productionDBConnectionMaker" class="...ProductionDBConnectionMAker" />

    <bean id="userDao" class="springbook.user.dao.UserDao">
        <property name="connectionMaker" ref="localDBConnectionMaker" />
    </bean>
</beans>
```
## 1.8.2 XML을 이용하는 애플리케이션 컨텍스트
## 1.8.3 DataSource 인터페이스로 변환
## 1.8.4 프로퍼티 값의 주입
```
<bean id="dataSource" class="org.springframework.jdbc.datasource.SimpleDriverDataSource">
        <property name="driverClass" value="com.mysql.jdbc.Driver" />
        <property name="url" value="jdbc:mysql://localhost/toby_spring" />
        <property name="username" value="root" />
        <property name="password" value="" />
</bean>
```
* ref 대신에 value 사용한다.
* value 애트리뷰트에 들어가는 것은 다른 빈의 이름이 아니라 setter 파라미터로 넘기는 string 값
* Class 타입의 파라미터는 string으로 넘기지만 스프링이 setter 타입을 참고해서 적절한 형태로 변환한다.
