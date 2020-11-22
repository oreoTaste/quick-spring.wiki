[Gradle 기준]

# 1. IOC(Inversion of Conrol)관련
### 1-1. Spring
<ul>
  <li>Spring은 기본적으로 Spring boot를 활용한다.</li>
  <li>(예전에는 Spring IOC부터 하나씩 dependencies에 추가했는데, 지금은 Spring boot에서 initializer를 활용해서 간단히 한다고 함)</li>
  <li>참고 : https://start.spring.io/</li>
</ul>



# 2. DBMS 관련
### 2-1. H2 DBMS (우선은 간단히 H2 DBMS를 사용했다.)<br>

1. application.properties파일에 h2관련 설정을 넣어준다.

~~~
# regarding h2
spring.datasource.url=jdbc:h2:tcp://localhost/~/test
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
~~~

2. 서버 시작전에 DBMS 역시 켜두는것 잊지 않는다.



# 3. SQL 관련
### 3-1. JPA
- 참고: Mybatis가 아직 대세이긴 하지만 JPA의 점유율이 늘어나고 있다고 한다.
<details>
    <summary>접기/펼치기 버튼</summary>
    <div markdown="2">
        <ol>
            <li>
                application.properties 파일에 아래와 같은 설정을 넣어준다.
                <ul>
                    <li>spring.jpa.show-sql = true (로그관련)</li>
                    <li>spring.jpa.hibernate.ddl-auto=none (테이블 이미 생성한 경우, 재생성을 방지)</li>
                </ul>
            </li>
            <li>
                domain에 태그를 달아준다.
                <ul>
                    <li>클래스에 @Entity</li>
                    <li>Primary Key에 @Id</li>
                    <li>Primary Key에 @Id</li>
                    <li>만약 자동생성되는 값이라면 @GeneratedValue(strategy...)</li>
                </ul>
            </li>
            <li>
                repository에 태그를 달아준다
                <ul>
                    <li>클래스에 @Repository</li>
                    <li>EntityManager em을 DI해준다.</li>
                    <li>insert문에는 @Transactional을 달고, em.persiste(받은객체);를 삽입한다.</li>
                    <li>findAll문에는 em.createQuery("select m from Member m", Member.class).getResultList();을 넣어준다.</li>
                </ul>
            </li>
        </ol>
    </div>
</details>

### 3-2. Mybatis (그래도 아직은 대세)
<details>
    <summary>접기/펼치기 버튼</summary>
    <div markdown="3">
        <ol>
            <li>
                application.properties 파일에 아래와 같은 설정을 넣어준다.
                <ul>
                    <li>mybatis.config-location=classpath:mybatis-config.xml (mybatis-config위치지정)</li>
                </ul>
            </li>
                resource안에 mybatis-config를 생성후, mapper의 위치정보를 넣어준다.
                mapper파일에는 가르키는 공간에 Mapper.xml 파일을 생성한다.

                [mybatis.config]
                <?xml version="1.0" encoding="UTF-8"?>
                <!DOCTYPE configuration
                PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
                "http://mybatis.org/dtd/mybatis-3-config.dtd">
                <configuration>
                    <typeAliases>
                        <typeAlias type="com.quick.spring.project.domain.Member" alias="Member"/>
                    </typeAliases>
                    <!-- 매핑정보 추가 -->
                    <mappers>
                        <mapper resource="mybatis/MemberMapper.xml" />
                    </mappers>
                </configuration>


                [XXXMapper.xml]
                <?xml version="1.0" encoding="UTF-8"?>
                <!DOCTYPE mapper
                PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
                "http://mybatis.org/dtd/mybatis-3-mapper.dtd"> <!-- mybatis-3-mapper.dtd에 주목 -->
                <mapper namespace="Member">
                    <insert id="save" parameterType="Member">
                        INSERT INTO Member (name, password)
                        VALUES (#{name}, #{password})
                    </insert>

                    <select id="findAll" resultType="Member">
                        SELECT * FROM Member
                    </select>

                    <select id="findByName" parameterType="String" resultType="Member">
                        SELECT * FROM Member where name = #{name}
                    </select>
                </mapper>
        </ol>
    </div>
</details>

