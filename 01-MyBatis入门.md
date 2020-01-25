### 一，MyBatis介绍
- `MyBatis 是支持普通SQL查询,存储过程和高级映射的优秀持久层框架。`
- `MyBatis消除了几乎所有的JDBC代码和参数的手工设置以及结果集的检索。`
- `MyBatis 使用简单的XML或注解用于配置和原始映射,将接口和 Java 的 POJOs映射成数据库中的记录。`

### 二，配置MyBatis环境
##### （1）创建Maven项目
##### （2）添加架包依赖
在pom.xml添加配置文件，可能会因为mysql版本问题引起错误
```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.ff</groupId>
	<artifactId>batis</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<packaging>war</packaging>

	<dependencies>
		<!--2: 数据库相关 -->
		<dependency>
			<groupId>mysql</groupId>
			<artifactId>mysql-connector-java</artifactId>
			<version>8.0.17</version>
		</dependency>
		<!-- DAO框架:MyBatis -->
		<dependency>
			<groupId>org.mybatis</groupId>
			<artifactId>mybatis</artifactId>
			<version>3.3.1</version>
		</dependency>
		<!-- junit测试 -->
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.11</version>
			<scope>test</scope>
		</dependency>
	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>3.0</version>
				<configuration>
					<!-- jdk的版本 -->
					<source>1.8</source>
					<target>1.8</target>
				</configuration>
			</plugin>
		</plugins>
	</build>
</project>
```

### 三，在资源文件中创建mybatis.xml的配置文件


```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
	<environments default="development">
		<environment id="development">
			<transactionManager type="JDBC" >
				<property name="autoCommit" value="false" />
			</transactionManager>
			<dataSource type="POOLED">
				<property name="driver" value="com.mysql.cj.jdbc.Driver" />
				<property name="url" value="jdbc:mysql://127.0.0.1:3306/ff08?useUnicode=true&amp;characterEncoding=UTF-8&amp;serverTimezone=UTC" />
				<property name="username" value="root" />
				<property name="password" value="root" />
			</dataSource>
		</environment>
	</environments>
	<mappers>
		<mapper resource="mapper/TeacherMapping.xml" />
	</mappers>
</configuration>
```

### 四，配置对象的配置文件


```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ff.mapper.TeacherMapper">
	<!-- 查询 -->
	<select id="selectAllTeacher" resultType="com.ff.po.Teacher">
		select id, name, sex, age, pwd from teacher
	</select>
</mapper>

```

### 五，创建TeacherMapper接口

```
public interface TeacherMapper {
	//返回值表示成功插入了多少条
	public int insertTeacher(Teacher teacher);
	//查询出所有的老师
	public List<Teacher> selectAllTeacher();
}
```
### 六，创建Teacher对象

`Teacher`
```
public class Teacher {
	private int id;
	private String name;
	private String sex;
	private int age;
	private String pwd;
}
```

### 七，创建工具类

```
public class DBUtil {
	private static SqlSessionFactory factory = null;
	public static SqlSessionFactory getSqlSessionFactory() {
		try {
			if (factory == null) {
				SqlSessionFactoryBuilder builder = new SqlSessionFactoryBuilder();
				InputStream inputStream = Resources.getResourceAsStream("mybatis/mybatis.xml");
				factory = builder.build(inputStream);
			}
		} catch (IOException e) {
			e.printStackTrace();
			return null;
		}
		return factory;
	}
}
```

### 八，创建测试类

```
public class TeacherMapperTest {
	
	public void selectAllTeacherTest() {
		//创建SqlSession对象
		SqlSession session = DBUtil.getSqlSessionFactory().openSession(); 
		//创建老师映射器
		TeacherMapper teacherMapper = session.getMapper(TeacherMapper.class);
		//获得老师列表
        List<Teacher> list = teacherMapper.selectAllTeacher();
		session.commit();//提交
		session.close();
		for (Teacher teacher : list) {
			System.out.println(teacher);
		}
	}
	
	public static void main(String[] args) {
		TeacherMapperTest test = new TeacherMapperTest();
		test.selectAllTeacherTest();
	}
}
```

### 九，运行

鼠标放置TeacherMapperTest类的main方法，右键点击【Run As】->【Java application】

MyBatis01项目是该教程对应的案例，可以直接运行