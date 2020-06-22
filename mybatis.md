# 1，框架概述 

## 1.1 什么是框架

### 1.1.1 什么是框架 

​         框架（Framework）是整个或部分系统的可重用设计，表现为一组抽象构件及构件实例间交互的方法;另一种 定义认为，框架是可被应用开发者定制的应用骨架。前者是从应用方面而后者是从目的方面给出的定义。  

​        简而言之，框架其实就是某种应用的半成品，就是一组组件，供你选用完成你自己的系统。简单说就是使用别 人搭好的舞台，你来做表演。而且，框架一般是成熟的，不断升级的软件。  

### 1.1.2 框架要解决的问题 

​        框架要解决的最重要的一个问题是技术整合的问题，在 J2EE 的 框架中，有着各种各样的技术，不同的 软件企业需要从 J2EE 中选择不同的技术，这就使得软件企业最终的应用依赖于这些技术，技术自身的复杂性和技 术的风险性将会直接对应用造成冲击。而应用是软件企业的核心，是竞争力的关键所在，因此应该将应用自身的设
计和具体的实现技术解耦。这样，软件企业的研发将集中在应用的设计上，而不是具体的技术实现，技术实现是应 用的底层支撑，它不应该直接对应用产生影响。 

### 1.1.3 软件开发的分层重要性 

​        框架的重要性在于它实现了部分功能，并且能够很好的将低层应用平台和高层业务逻辑进行了缓和。为了实现软件工程中的“高内聚、低耦合”。把问题划分开来各个解决，易于控制，易于延展，易于分配资源。我们常见的 MVC 软件设计思想就是很好的分层思想。 

![](./imgs/01/img01.png)

### 1.1.4 分层开发下的常见框架 

常见的 JavaEE 开发框架： 

1，解决数据的持久化问题的框架 

```
MyBatis 是一款优秀的持久层框架，它支持定制化 SQL、存储过程以及高级映射。MyBatis 避免了几乎所有的 JDBC 代码和手动设置参数以及获取结果集。MyBatis 可以使用简单的 XML 或注解来配置和映射原生信息，将接口和 Java 的 POJOs(Plain Ordinary Java Object,普通的 Java对象)映射成数据库中的记录。
```

2，解决 WEB 层问题的 MVC 框架 

```
MVC作为WEB项目开发的核心环节，正如三个单词的分解那样，C（控制器）将V（视图、用户客户端）与M（javaBean:封装数据）分开构成了MVC
```

3，解决技术整合问题的框架 

```
Spring框架是由于软件开发的复杂性而创建的。Spring使用的是基本的JavaBean来完成以前只可能由EJB完成的事情。然而，Spring的用途不仅仅限于服务器端的开发。
```

### 1.1.5 MyBatis 框架概述 

​        mybatis是一个优秀的基于 java 的持久层框架，它内部封装了 jdbc，使开发者只需要关注 sql语句本身， 而不需要花费精力去处理加载驱动、创建连接、创建 statement 等繁杂的过程。 

​        mybatis通过xml 或注解的方式将要执行的各种statement配置起来，并通过java对象和statement 中 sql 的动态参数进行映射生成最终执行的 sql 语句，最后由 mybatis 框架执行 sql 并将结果映射为 java 对象并 返回。 

​       采用 ORM 思想解决了实体和数据库映射的问题，对 jdbc进行了封装，屏蔽了 jdbc api 底层访问细节，使我 们不用与 jdbc api 打交道，就可以完成对数据库的持久化操作。 

​       为了我们能够更好掌握框架运行的内部过程，并且有更好的体验，下面我们将从自定义 Mybatis 框架开始来 学习框架。此时我们将会体验框架从无到有的过程体验，也能够很好的综合前面阶段所学的基础。 

## 1.2   JDBC 编程的分析 

### 1.2.1 jdbc 程序的回顾 

```
public class Main {
	public static void main(String[] args) {
		Connection connection = null;
		PreparedStatement preparedStatement = null;
		ResultSet resultSet = null;
		try { // 加载数据库驱动
			Class.forName("com.mysql.jdbc.Driver");
			// 通过驱动管理类获取数据库链接
			connection = DriverManager.getConnection("jdbc:mysql://localhost:3306/mybatis?characterEncoding=utf-8",
					"ro ot", "root");
			// 定义 sql 语句 ?表示占位符
			String sql = "select * from user where username = ?";
			// 获取预处理 statement
			preparedStatement = connection.prepareStatement(sql);
			// 设置参数，第一个参数为 sql 语句中参数的序号（从 1 开始），第二个参数为设置的 参数值
			preparedStatement.setString(1, "王五");
			// 向数据库发出 sql 执行查询，查询出结果集
			resultSet = preparedStatement.executeQuery();
			// 遍历查询结果集
			while (resultSet.next()) {
				System.out.println(resultSet.getString("id") + "   " + resultSet.getString("username"));
			}
		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			// 释放资源
			if (resultSet != null) {
				try {
					resultSet.close();
				} catch (SQLException e) {
					e.printStackTrace();
				}
			}
			if (preparedStatement != null) {
				try {
					preparedStatement.close();
				} catch (SQLException e) {
					e.printStackTrace();
				}
			}

			if (connection != null) {
				try {
					connection.close();
				} catch (SQLException e) {
					// TODO Auto-generated catch block
					e.printStackTrace();
				}
			}
		}
	}

}
```

### 1.2.2 jdbc 问题分析 

1. 数据库链接创建、释放频繁造成系统资源浪费从而影响系统性能，如果使用数据库链接池可解决此问题。 
2. Sql 语句在代码中硬编码，造成代码不易维护，实际应用 sql 变化的可能较大，sql 变动需要改变 java 代码。 
3. 使用 preparedStatement 向占有位符号传参数存在硬编码，因为 sql 语句的 where 条件不一定，可能 多也可能少，修改 sql 还要修改代码，系统不易维护。 
4. 对结果集解析存在硬编码（查询列名），sql 变化导致解析代码变化，系统不易维护，如果能将数据库记 录封装成 pojo 对象解析比较方便。

# 2，快速入门 

## 2.1 创建 maven 工程 

### 2.1.1 设置maven

```
Groupid:com.hw 
ArtifactId:MyBatis-02-helloWorld
Packing:jar 
```

### 2.1.2  添加 Mybatis3.4.5 的坐标 

```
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
			<version>3.4.5</version>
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
```

### 2.1.3 编写实体类 

```
package com.hw.mybatis.been;
import java.io.Serializable;
import java.util.Date;

public class User implements Serializable{

    private Integer id;
    private String username;
    private Date birthday;
    private String sex;
    private String address;

    public Integer getId() {
        return id;
    }

    public void setId(Integer id) {
        this.id = id;
    }

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public Date getBirthday() {
        return birthday;
    }

    public void setBirthday(Date birthday) {
        this.birthday = birthday;
    }

    public String getSex() {
        return sex;
    }

    public void setSex(String sex) {
        this.sex = sex;
    }

    public String getAddress() {
        return address;
    }

    public void setAddress(String address) {
        this.address = address;
    }

    @Override
    public String toString() {
        return "User{" +
                "id=" + id +
                ", username='" + username + '\'' +
                ", birthday=" + birthday +
                ", sex='" + sex + '\'' +
                ", address='" + address + '\'' +
                '}';
    }
}

```

### 2.1.4 编写持久层接口 

```
package com.hw.mybatis.mapper;

import java.util.List;

import com.hw.mybatis.been.User;

public interface IUserMapper {

    List<User> findAll();
}

```

### 2.1.5 编写映射文件

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.hw.mybatis.mapper.IUserMapper">
    <!--配置查询所有-->
    <select id="findAll" resultType="com.hw.mybatis.been.User">
        select * from user
    </select>
</mapper>
```

### 2.1.6 编写 mybatis.xml 配置文件 

```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
	<environments default="development">  <!-- 指定运行使用环境 -->
		<environment id="development">  <!-- 环境名字 -->
			<transactionManager type="JDBC" >  <!-- 指定只用事务类型 -->
				<property name="autoCommit" value="false" />   <!-- 设定是否自动提交 -->
			</transactionManager>
			<dataSource type="POOLED">  <!-- 数据库连接方式 -->
				<property name="driver" value="com.mysql.cj.jdbc.Driver" />  <!-- 数据库驱动 有的时候mysql版本较高，驱动需要更新-->
				<property name="url" value="jdbc:mysql://127.0.0.1:3306/mybatisdb?useUnicode=true&amp;characterEncoding=UTF-8&amp;serverTimezone=UTC" />
				<property name="username" value="root" />  <!-- 用户名 -->
				<property name="password" value="root" />    <!-- 密码 -->
			</dataSource>
		</environment>
	</environments>
	
	<mappers>
		<mapper resource="mapper/IUserMapper.xml" />   <!-- 指定映射 -->
	</mappers>
</configuration>
```



## 2.2 小结 

​         通过快速入门示例，我们发现使用 mybatis 是非常容易的一件事情，因为只需要编写 Dao 接口并且按照 mybatis 要求编写两个配置文件，就可以实现功能。远比我们之前的 jdbc 方便多了。（我们使用注解之后，将变得 更为简单，只需要编写一个 mybatis 配置文件就够了。） 

​        但是，这里面包含了许多细节，比如为什么会有工厂对象（SqlSessionFactory）,为什么有了工厂之后还 要有构建者对象（SqlSessionFactoryBuilder），为什么 IUserDao.xml 在创建时有位置和文件名的要求等等。
​       这些问题我们在自定义 mybatis 框架的章节，通过层层剥离的方式，给大家讲解。 

​       请注意：我们讲解自定义 Mybatis 框架，不是让大家回去自己去写个 mybatis，而是让我们能更好了了解 mybatis 内部是怎么执行的，在以后的开发中能更好的使用 mybatis 框架，同时对它的设计理念（设计模式）有 一个认识。 

# 3，自定义 Mybatis 框架 

<img src="./imgs/03/img01.png"  />

# 4，基于代理 Dao 实现 CRUD 操作 

1，持久层接口和持久层接口的映射配置必须在相同的包下  。 

2，持久层映射配置中 mapper 标签的 namespace 属性取值必须是持久层接口的全限定类名  。 

3，SQL 语句的配置标签<select>,<insert>,<delete>,<update>的 id 属性必须和持久层接口的 方法名相同。 



## 4.1 保存操作 

### 4.1.1 在持久层接口中添加新增方法 

```
    /**
     * 保存用户
     * @param user
     */
    void saveUser(User user);
```



### 4.1.2 配置文件

```
    <!-- 保存用户 -->
    <insert id="saveUser" parameterType="com.ff.bean.User">
        insert into user(username,address,sex,birthday)values(#{userName},#{userAddress},#{userSex},#{userBirthday});
    </insert>
```

parameterType 属性：代表参数的类型，因为我们要传入的是一个类的对象，所以类型就写类的全名称。 

用#{}字符：它代表占位符，相当于原来 jdbc 部分所学的?，都是用于执行语句时替换实际的数据。 

用#{}中内容的写法： 我们保存方法的参数是 一个 User 对象，此处要写 User 对象中的属性名称。 

ognl 表达式： 

```
#{user.username}它会先去找 user 对象，然后在 user 对象中找到 username 属性，并调用 getUsername()方法把值取出来。但是我们在 parameterType 属性上指定了实体类名称，所以可以省略 user. 而直接写 username
```

### 4.1.3 测试方法 

```
		SqlSession session = DBUtil.getSqlSessionFactory().openSession();

		try {
			// 3、获取接口的实现类对象
			// 会为接口自动的创建一个代理对象，代理对象去执行增删改查方法
			IUserMapper mapper = session.getMapper(IUserMapper.class);

			User user = new User();
			user.setUserName("for free");
			user.setUserAddress("成都市武侯区");
			user.setUserSex("男");
			user.setUserBirthday(new Date());
			// 5.执行保存方法
			mapper.saveUser(user);

		} finally {
			session.close();
		}
```

打开 Mysql 数据库发现并没有添加任何记录，我们在实现增删改时一定要去控制事务的提交， 可以使用:session.commit();来实现事务提交。

```
			session.commit();  //7.释放资源  
			session.close();  //8关闭会话
			//注意，还应该关闭流，现在还没有关闭
			in.close();
```

## 4.2 根据ID查询 

### 4.2.1 添加 findById 方法  

```
    /**
     * 根据id查询用户信息
     * @param userId
     * @return
     */
    User findById(Integer userId);
```

### 4.2.2 配置文件

```
    <!-- 配置 查询结果的列名和实体类的属性名的对应关系 -->
    <resultMap id="userMap" type="com.ff.bean.User">
        <!-- 主键字段的对应 -->
        <id property="userId" column="id"></id>
        <!--非主键字段的对应-->
        <result property="userName" column="username"></result>
        <result property="userAddress" column="address"></result>
        <result property="userSex" column="sex"></result>
        <result property="userBirthday" column="birthday"></result>
    </resultMap>
    
    <!-- 根据id查询用户 -->
    <select id="findById" parameterType="INT" resultMap="userMap">
        select * from user where id = #{uid}
    </select>
```

resultType 属性：  用于指定结果集的类型。  

parameterType 属性：用于指定传入参数的类型。 

### 4.2.3 测试方法 

```
		SqlSession session = DBUtil.getSqlSessionFactory().openSession();
		// 3、获取接口的实现类对象
		// 会为接口自动的创建一个代理对象，代理对象去执行增删改查方法
		IUserMapper mapper = session.getMapper(IUserMapper.class);
		
		User user = mapper.findById(41); 
```

## 4.3 用户更新 

### 4.3.1 添加 updateUser方法

```
    /**
     * 更新用户
     * @param user
     */
    void updateUser(User user);
```

### 4.3.2 配置文件

```
     <!-- 更新用户 -->
    <update id="updateUser" parameterType="com.ff.bean.User">
        update user set username=#{userName},address=#{userAddress},sex=#{userAex},birthday=#{userBirthday} where id=#{userId}
    </update>
```

### 4.3.3 测试方法 

```
		SqlSession session = DBUtil.getSqlSessionFactory().openSession();
		// 3、获取接口的实现类对象
		// 会为接口自动的创建一个代理对象，代理对象去执行增删改查方法
		IUserMapper mapper = session.getMapper(IUserMapper.class);
		//1.根据 id 查询
		User user = mapper.findById(41);
		
		//2.更新操作  
		user.setUserAddress("成都高新区2");  
		int res = mapper.updateUser(user);
		session.commit(); // 7.释放资源
		session.close(); // 8关闭会话
		// 注意，还应该关闭流，现在还没有

		System.out.println(res);
```

## 4.4 用户删除

### 4.4.1 添加 deleteUser方法

```
    /**
     * 根据Id删除用户
     * @param userId
     */
    void deleteUser(Integer userId);
```

### 4.4.2 配置文件

```
    <!-- 删除用户-->
    <delete id="deleteUser" parameterType="java.lang.Integer">
        delete from user where id = #{uid}
    </delete>
```

### 4.4.3 测试方法 

```
		SqlSession session = DBUtil.getSqlSessionFactory().openSession();
		// 3、获取接口的实现类对象
		// 会为接口自动的创建一个代理对象，代理对象去执行增删改查方法
		IUserMapper mapper = session.getMapper(IUserMapper.class);
		//删除用户
		int resID=mapper.deleteUser(53);
		System.out.println(resID);
		session.commit(); // 7.释放资源
		session.close(); // 8关闭会话
```

## 4.5 模糊查询 

### 4.5.1 添加模糊查询方法

```
    /**
     * 根据名称模糊查询用户信息
     * @param username
     * @return
     */
    List<User> findByName(String username);
```

### 4.5.2 配置文件

```
        <!-- 根据名称模糊查询 -->
    <select id="findByName" parameterType="string" resultMap="userMap">
          select * from user where username like #{name}
        <!-- select * from user where username like '%${value}%'-->
   </select>
```

### 4.5.3 测试方法 

```
		SqlSession session = DBUtil.getSqlSessionFactory().openSession();
		// 3、获取接口的实现类对象
		// 会为接口自动的创建一个代理对象，代理对象去执行增删改查方法
		IUserMapper mapper = session.getMapper(IUserMapper.class);
		// 5.执行查询一个方法
		List<User> users = mapper.findByName("%3%");
		for (User user : users) {
			System.out.println(user);
		}
```

### 4.5.4 另一种配置方式 

1，配置

```
    <select id="findByName" parameterType="string" resultMap="userMap">
        select * from user where username like '%${value}%'
   </select>
```

2，代码

```
SqlSession session = DBUtil.getSqlSessionFactory().openSession();
		// 3、获取接口的实现类对象
		// 会为接口自动的创建一个代理对象，代理对象去执行增删改查方法
		IUserMapper mapper = session.getMapper(IUserMapper.class);
		// 5.执行查询一个方法
		//List<User> users = mapper.findByName("%3%");
		List<User> users = mapper.findByName("3");
		for (User user : users) {
			System.out.println(user);
		}
```

## 4.6 用聚合函数 

### 4.6.1 添加findTotal方法

```
    /**
     * 查询总用户数
     * @return
     */
    int findTotal();
```

### 4.6.2 配置文件

```
       <!-- 获取用户的总记录条数 -->
    <select id="findTotal" resultType="int">
        select count(id) from user;
    </select>
```

### 4.6.3 测试方法 

```
		SqlSession session = DBUtil.getSqlSessionFactory().openSession();
		// 3、获取接口的实现类对象
		// 会为接口自动的创建一个代理对象，代理对象去执行增删改查方法
		IUserMapper mapper = session.getMapper(IUserMapper.class);
		//6.执行操作  
		int res = mapper.findTotal();  
		System.out.println(res); 
```

## 4.7 Mybatis 与 JDBC 编程的比较 

1，数据库链接创建、释放频繁造成系统资源浪费从而影响系统性能，如果使用数据库链接池可解决此问题。 

​      解决：  在 SqlMapConfig.xml 中配置数据链接池，使用连接池管理数据库链接。 

2，Sql 语句写在代码中造成代码不易维护，实际应用 sql 变化的可能较大，sql 变动需要改变 java 代码。 

​      解决：  将 Sql 语句配置在 XXXXmapper.xml 文件中与 java 代码分离。 

3，向sql语句传参数麻烦，因为sql语句的where 条件不一定，可能多也可能少，占位符需要和参数对应。 

​      解决：  Mybatis自动将 java 对象映射至 sql 语句，通过 statement 中的 parameterType 定义输入参数的 类型。 

4，对结果集解析麻烦，sql 变化导致解析代码变化，且解析前需要遍历，如果能将数据库记录封装成 pojo 对 象解析比较方便。 

​      解决：  Mybatis自动将 sql执行结果映射至 java 对象，通过statement中的resultType 定义输出结果的 类型。 



## 4.8 parameterType 配置参数 

```
    <!-- 配置 查询结果的列名和实体类的属性名的对应关系 -->
    <resultMap id="userMap" type="com.ff.bean.User">
        <!-- 主键字段的对应 -->
        <id property="userId" column="id"></id>
        <!--非主键字段的对应-->
        <result property="userName" column="username"></result>
        <result property="userAddress" column="address"></result>
        <result property="userSex" column="sex"></result>
        <result property="userBirthday" column="birthday"></result>
    </resultMap>
```

# 5， mybatis.xml配置文件 

## 5.1 配置内容 

### 5.1.1 SqlMapConfig.xml 中配置的内容和顺序 

```
-properties（属性）  
	--property 
-settings（全局配置参数）  
	--setting 
-typeAliases（类型别名）  
	--typeAliase  
	--package 
-typeHandlers（类型处理器） 
-objectFactory（对象工厂） 
-plugins（插件） 
-environments（环境集合属性对象）  
	--environment（环境子属性对象）   
		---transactionManager（事务管理）   
		---dataSource（数据源） 
-mappers（映射器）  
	--mapper  
	--package 
```

## 5.2 properties（属性）

```
在使用 properties 标签配置时，我们可以采用两种方式指定属性配置。 
```

### 5.2.1 第一种 

```
<!--配置连接池-->
<dataSource type="POOLED">
	<property name="driver" value="com.mysql.jdbc.Driver"></property>
	<property name="url" value="jdbc:mysql://localhost:3306/eesy_mybatis"></property>
	<property name="username" value="root"></property>
	<property name="password" value="1234"></property>
</dataSource>
```

### 5.2.2 第二种 

#### 5.2.2.1 在 classpath 下定义 db.properties 文件 

```
jdbc.driver=com.mysql.jdbc.Driver 
jdbc.url=jdbc:mysql://localhost:3306/eesy 
jdbc.username=root 
jdbc.password=1234
```

#### 5.2.2.2 properties 标签配置 

```
<properties url= 
file:///D:/IdeaProjects/day02_eesy_01mybatisCRUD/src/main/resources/jdbcConfig.prop erties"> </properties> 
```

### 5.2.3 dataSource 标签

```
 <dataSource type="POOLED">   
 	<property name="driver" value="${jdbc.driver}"/>   
 	<property name="url" value="${jdbc.url}"/>   
 	<property name="username" value="${jdbc.username}"/>   
 	<property name="password" value="${jdbc.password}"/>  
 </dataSource
```

## 5.3 typeAliases

```
<typeAliases>  
	<!-- 单个别名定义 -->  
	<typeAlias alias="user" type="com.itheima.domain.User"/>  
	<!-- 批量别名定义，扫描整个包下的类，别名为类名（首字母大写或小写都可以） -->  
	<package name="com.itheima.domain"/>  
	<package name=" 其它包 "/> 
</typeAliases>
```

## 5.4 mappers

### 5.4.1 resource

```
<mapper resource="com/itheima/dao/IUserDao.xml" /> 
```

### 5.4.2 class

```
使用 mapper 接口类路径 
如：<mapper class="com.itheima.dao.UserDao"/> 
注意：此种方法要求 mapper 接口名称和 mapper 映射文件名称相同，且放在同一个目录中。 
```

### 5.4.3 name

```
注册指定包下的所有 mapper 接口 
如：<package name="cn.itcast.mybatis.mapper"/> 
注意：此种方法要求 mapper 接口名称和 mapper 映射文件名称相同，且放在同一个目录中。 
```

# 6，连接池与事务深入 

## 6.1 连接池

### 6.1.1 连接池

我们在实际开发中都会使用连接池。
因为它可以减少我们获取连接所消耗的时间。

### 6.1.2 mybatis中的连接

mybatis连接池提供了3种方式的配置：主配置文件SqlMapConfig.xml中的dataSource标签，type属性就是表示采用何种连接池方式。

type属性的取值：

- POOLED：传统的javax.sql.DataSource规范中的连接池，mybatis中有针对规范的实现

- UNPOOLED：传统的获取连接的方式，虽然也实现Javax.sql.DataSource接口，但是并没有使用池的思想。

- JNDI：采用服务器提供的JNDI技术，来获取DataSource对象，不同的服务器所能拿到DataSource是不一样。

  

  ```
我们的数据源配置就是在 SqlMapConfig.xml 文件中，具体配置如下： 
  <!-- 配置数据源（连接池）信息 --> 
  <dataSource type="POOLED">  
  	<property name="driver" value="${jdbc.driver}"/>  
  	<property name="url" value="${jdbc.url}"/>  
  	<property name="username" value="${jdbc.username}"/>  
  	<property name="password" value="${jdbc.password}"/> 
  </dataSource> 
  
  MyBatis 在初始化时，根据<dataSource>的 type 属性来创建相应类型的的数据源 DataSource，即： 		type=”POOLED”：MyBatis 会创建 PooledDataSource 实例 
  	type=”UNPOOLED” ： MyBatis 会创建 UnpooledDataSource 实例 
  	type=”JNDI”：MyBatis 会从 JNDI 服务上查找 DataSource 实例，然后返回使用 
  ```
  
  
  
  注意：如果不是web或者maven的war工程，是不能使用的。我们课程中使用的是tomcat服务器，采用连接池就是dbcp连接池。
  
  

## 6.2 mybatis中的事务

- 什么是事务
- 事务的四大特性ACID
- 不考虑隔离性会产生的3个问题
- 解决办法：四种隔离级别

# 7 动态 SQL 

## 7.1 动态 SQL 之if标签 

​         我们根据实体类的不同取值，使用不同的 SQL 语句来进行查询。比如在 id 如果不为空时可以根据 id 查询， 如果 username 不同空时还要加入用户名作为条件。这种情况在我们的多条件组合查询中经常会碰到。 

### 7.1.1 持久层 Mapper 接口 

```
	/**
	 * 根据用户信息，查询用户列表 
	 * @param user 
	 * @return
	 */
	List<User> findByUser(User user); 
```

### 7.1.2 mapper文件配置

```
	<select id="findByUser" resultType="user" parameterType="user">
		select * from user where 1=1
		<if test="userName!=null and userName != '' "> 
			and username like #{userName}  
		</if>
		<if test="userAddress != null"> 
			and address like #{userAddress}  
		</if>
	</select>
```

### 7.1.3 测试 

```
		SqlSession session = DBUtil.getSqlSessionFactory().openSession();
		IUserMapper mapper = session.getMapper(IUserMapper.class);
		
		User user = new User();   
		user.setUserName("%3%"); 
		List<User> users=mapper.findByUser(user);
		
		for(User u : users){
			System.out.println(u);	
		}
```

## 7.2 动态 SQL 之where标签 

为了简化上面 where 1=1 的条件拼装，我们可以采用<where>标签来简化开发

### 7.2.1 持久层 Mapper 接口 

```
	/**
	 * 根据用户信息，查询用户列表 
	 * @param user 
	 * @return
	 */
	List<User> findByUser2(User user);
```

### 7.2.2 mapper文件配置

```
	<!-- 根据用户信息查询 -->
	<select id="findByUser2" resultType="user" parameterType="user">
		<include refid="defaultSql"></include>
		<where>
			<if test="userName!=null and userName != '' "> 
				and username like #{userName}    
			</if>
			<if test="userAddress != null"> 
				and address like #{userAddress}    
			</if>
		</where>
	</select>
```

### 7.2.3 测试 

```
		SqlSession session = DBUtil.getSqlSessionFactory().openSession();
		IUserMapper mapper = session.getMapper(IUserMapper.class);
		
		User user = new User();   
		user.setUserName("%3%"); 
		List<User> users=mapper.findByUser2(user);
		
		for(User u : users){
			System.out.println(u);	
		}
```

## 7.3 动态标签之foreach标签 

传入多个 id 查询用户信息，用下边两个 sql 实现

```
SELECT * FROM USERS WHERE username LIKE '%张%' AND (id =10 OR id =89 OR id=16) 
SELECT * FROM USERS WHERE username LIKE '%张%' AND id IN (10,89,16) 
```

### 7.3.1 加入List 集合用于封装参数 

```
public class QueryVo {

    private List<Integer> ids;

    public List<Integer> getIds() {
        return ids;
    }

    public void setIds(List<Integer> ids) {
        this.ids = ids;
    }
}
```

### 7.3.2 持久层 Mapper 接口 

```
    /**
     * 根据queryVo中的条件查询用户
     * @param vo
     * @return
     */
    List<User> findUserByVo(QueryVo vo);
```

### 7.3.3 映射配置 

```
	<!-- 查询所有用户在 id 的集合之中 -->
	<select id="findInIds" resultType="user" parameterType="queryvo">  
	<!-- select * from user where id in (1,2,3,4,5); -->
		<include refid="defaultSql"></include>
		<where>
			<if test="ids != null and ids.size() > 0">
				<foreach collection="ids" open="id in ( " close=")" item="uid"
					separator=","> #{uid}     
				</foreach>
			</if>
		</where>
	</select>
```

### 7.3.4 测试代码

```
		QueryVo vo = new QueryVo();
		List<Integer> ids = new ArrayList<Integer>();
		ids.add(41);
		ids.add(42);
		ids.add(43);
		ids.add(46);
		ids.add(57);
		vo.setIds(ids);

		SqlSession session = DBUtil.getSqlSessionFactory().openSession();
		IUserMapper mapper = session.getMapper(IUserMapper.class);
		List<User> users = mapper.findUserInIds(vo);

		for (User user : users) {
			System.out.println(user);
		}
```

## 7.4 简化编写的 SQL 片段 

### 7.4.1 定义代码片段 

```
	<!-- 了解的内容：抽取重复的sql语句 -->
	<sql id="defaultSql">
		select * from user
	</sql>
```

### 7.4.2 引用代码片段 

```
	<!-- 了解的内容：抽取重复的sql语句 -->
	<sql id="defaultSql">
		select * from user
	</sql>
	
		<!-- 查询所有 -->
	<select id="findAll" resultMap="userMap">
		<include refid="defaultSql"></include>
	</select>
```



# 8，多表查询之一对多 

## 8.1 一对一查询

查询所有账户信息，关联查询下单用户信

### 8.1.1 定义账户信息的实体类 

```
public class Account implements Serializable {

    private Integer id;
    private Integer uid;
    private Double money;

    //从表实体应该包含一个主表实体的对象引用
    private User user;

    public User getUser() {
        return user;
    }

    public void setUser(User user) {
        this.user = user;
    }

    public Integer getId() {
        return id;
    }

    public void setId(Integer id) {
        this.id = id;
    }

    public Integer getUid() {
        return uid;
    }

    public void setUid(Integer uid) {
        this.uid = uid;
    }

    public Double getMoney() {
        return money;
    }

    public void setMoney(Double money) {
        this.money = money;
    }

    @Override
    public String toString() {
        return "Account{" +
                "id=" + id +
                ", uid=" + uid +
                ", money=" + money +
                '}';
    }
}
```

### 8.1.2 编写 Sql 语句 

```
SELECT    
	account.*,   
	user.username,   
	user.address 
FROM   
	account,   
	user  
WHERE account.uid = user.id
```

### 8.1.3 定义 AccountUser 类 

为了能够封装上面 SQL 语句的查询结果，定义 AccountCustomer 类中要包含账户信息同时还要包含用户信 息，所以我们要在定义 AccountUser 类时可以继承 User 类。 

```
public class Account implements Serializable {

    private Integer id;
    private Integer uid;
    private Double money;

    //从表实体应该包含一个主表实体的对象引用
    private User user;

    public User getUser() {
        return user;
    }

    public void setUser(User user) {
        this.user = user;
    }

    public Integer getId() {
        return id;
    }

    public void setId(Integer id) {
        this.id = id;
    }

    public Integer getUid() {
        return uid;
    }

    public void setUid(Integer uid) {
        this.uid = uid;
    }

    public Double getMoney() {
        return money;
    }

    public void setMoney(Double money) {
        this.money = money;
    }

	@Override
	public String toString() {
		return "Account [id=" + id + ", uid=" + uid + ", money=" + money + ", user=" + user + "]";
	}  
}
```

### 8.1.4 持久层 Mapper 接口 

```
public interface IAccountMapper {

    /**
     * 查询所有账户，同时还要获取到当前账户的所属用户信息
     * @return
     */
    List<Account> findAll();
}
```

### 8.1.5 定义 AccountMapper.xml 文件

```
    <!-- 定义封装account和user的resultMap -->
    <resultMap id="accountUserMap" type="account">
        <id property="id" column="aid"></id>
        <result property="uid" column="uid"></result>
        <result property="money" column="money"></result>
        <!-- 一对一的关系映射：配置封装user的内容-->
        <association property="user" column="uid" javaType="user">
            <id property="id" column="id"></id>
            <result column="username" property="username"></result>
            <result column="address" property="address"></result>
            <result column="sex" property="sex"></result>
            <result column="birthday" property="birthday"></result>
        </association>
    </resultMap>

    <!-- 查询所有 -->
    <select id="findAll" resultMap="accountUserMap">
        select u.*,a.id as aid,a.uid,a.money from account a , user u where u.id = a.uid;
    </select>
```

### 8.1.6 测试方法

```
    	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
    	IAccountMapper mapper = session.getMapper(IAccountMapper.class);
        List<Account> accounts = mapper.findAll();
        for(Account account : accounts){
            System.out.println(account);
        }
```

## 8.2 一对多查询 

### 8.2.1 编写 SQL 语句 

```
SELECT  
	u.*, acc.id id,  
	acc.uid,         
		acc.money 
FROM  
	user u 
LEFT JOIN account acc ON u.id = acc.uid 
```

### 8.2.2 User 类加入 List<Account> 

```
public class User implements Serializable {

    private Integer id;
    private String username;
    private String address;
    private String sex;
    private Date birthday;
    //一对多关系映射：主表实体应该包含从表实体的集合引用
    private List<Account> accounts;
}
```

### 8.2.3 加入查询方法 

```
    /**
     * 查询所有用户，同时获取到用户下所有账户的信息
     * @return
     */
    List<User> findAll();
```

### 8.2.4 映射文件配置 

```
    <!-- 定义User的resultMap-->
    <resultMap id="userAccountMap" type="user">
        <id property="id" column="id"></id>
        <result property="username" column="username"></result>
        <result property="address" column="address"></result>
        <result property="sex" column="sex"></result>
        <result property="birthday" column="birthday"></result>
        <!-- 配置user对象中accounts集合的映射 -->
        <collection property="accounts" ofType="account">
            <id column="aid" property="id"></id>
            <result column="uid" property="uid"></result>
            <result column="money" property="money"></result>
        </collection>
    </resultMap>

    <!-- 查询所有 -->
    <select id="findAll" resultMap="userAccountMap">
        select * from user u left outer join account a on u.id = a.uid
    </select>
```

- collection：部分定义了用户关联的账户信息。
- property="accList" ：关联查询的结果集存储在 User 对象的上哪个属性。 
- ofType="account" ：指定关联查询的结果集中的对象类型即List中的对象类型。此处可以使用别名，也可以使用全限定名。 

### 8.2.5 测试方法 

```
    	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
		IUserMapper mapper = session.getMapper(IUserMapper.class);
        List<User> users = mapper.findAll();
        for(User user : users){
            System.out.println(user);
        }
```

# 9，多表查询之多对多 

## 9.1 实现 Role 到 User 多对多 



### 9.1.1  业务要求及实现 SQL 

```
SELECT    
	r.*,u.id uid,    
	u.username username,    
	u.birthday birthday,    
	u.sex sex,    
	u.address address 
FROM     
	ROLE r 
INNER JOIN     
	USER_ROLE ur 
ON ( r.id = ur.rid) 
INNER JOIN    
	USER u 
ON (ur.uid = u.id);
```

### 9.1.2 编写角色实体类 

```
public class Role implements Serializable {

    private Integer roleId;
    private String roleName;
    private String roleDesc;
    //多对多的关系映射：一个角色可以赋予多个用户
    private List<User> users;

}
```

### 9.1.3 编写持久层接口 

```
public interface IRoleMapper {

    /**
     * 查询所有角色
     * @return
     */
    List<Role> findAll();
}
```

### 9.1.4 编写映射文件 

```
    <!--定义role表的ResultMap-->
    <resultMap id="roleMap" type="role">
        <id property="roleId" column="rid"></id>
        <result property="roleName" column="role_name"></result>
        <result property="roleDesc" column="role_desc"></result>
        <collection property="users" ofType="user">
            <id column="id" property="id"></id>
            <result column="username" property="username"></result>
            <result column="address" property="address"></result>
            <result column="sex" property="sex"></result>
            <result column="birthday" property="birthday"></result>
        </collection>
    </resultMap>

    <!--查询所有-->
    <select id="findAll" resultMap="roleMap">
       select u.*,r.id as rid,r.role_name,r.role_desc from role r
        left outer join user_role ur  on r.id = ur.rid
        left outer join user u on u.id = ur.uid
    </select>
```

### 9.1.5 编写测试类 

```
    	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
    	IRoleMapper mapper = session.getMapper(IRoleMapper.class);
        List<Role> roles = mapper.findAll();
        for(Role role : roles){
            System.out.println("---每个角色的信息----");
            System.out.println(role);
            System.out.println(role.getUsers());
        }
```

## 9.2 实现 User 到 Role 的多对多 

### 9.2.1 编写实体类 

```
public class User implements Serializable {

    private Integer id;
    private String username;
    private String address;
    private String sex;
    private Date birthday;
    //多对多的关系映射：一个用户可以具备多个角色
    private List<Role> roles;
}

```

### 9.2.2 编写持久层接口 

```
public interface IUserMapper {

    /**
     * 查询所有用户，同时获取到用户下所有账户的信息
     * @return
     */
    List<User> findAll();
    /**
     * 根据id查询用户信息
     * @param userId
     * @return
     */
    User findById(Integer userId);
}
```

### 9.2.3 编写映射文件 

```
    <!-- 定义User的resultMap-->
    <resultMap id="userMap" type="user">
        <id property="id" column="id"></id>
        <result property="username" column="username"></result>
        <result property="address" column="address"></result>
        <result property="sex" column="sex"></result>
        <result property="birthday" column="birthday"></result>
        <!-- 配置角色集合的映射 -->
        <collection property="roles" ofType="role">
            <id property="roleId" column="rid"></id>
            <result property="roleName" column="role_name"></result>
            <result property="roleDesc" column="role_desc"></result>
        </collection>
    </resultMap>

    <!-- 查询所有 -->
    <select id="findAll" resultMap="userMap">
        select u.*,r.id as rid,r.role_name,r.role_desc from user u
         left outer join user_role ur  on u.id = ur.uid
         left outer join role r on r.id = ur.rid
    </select>
```

### 9.2.4 编写测试类 

```
    	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
    	IUserMapper mapper = session.getMapper(IUserMapper.class);
        List<User> users = mapper.findAll();
        for(User user : users){
            System.out.println(user);
        }
```

# 10 延迟加载策略

​        实际开发过程中很多时候我们并不需要总是在加载用户信息时就一定要加载他的账户信息。此时就是我 们所说的延迟加载。 

## 10.1 何为延迟加载

- 延迟加载： 就是在需要用到数据时才进行加载，不需要用到数据时就不加载数据。延迟加载也称懒加载. 好处：先从单表查询，需要时再从关联表去关联查询，大大提高数据库性能，因为查询单表要比关联查询多张表速 度要快。
- 坏处： 因为只有当需要用到数据时，才会进行数据库查询，这样在大批量数据查询时，因为查询工作也要消耗 时间，所以可能造成用户等待时间变长，造成用户体验下降。 

## 10.2 实现需求 

association、collection 具备延迟加载功能

### 10.2.1 持久层 mapper 接口 

```
public interface IAccountMapper {

    /**
     * 查询所有账户，同时还要获取到当前账户的所属用户信息
     * @return
     */
    List<Account> findAll();

    /**
     * 根据用户id查询账户信息
     * @param uid
     * @return
     */
    List<Account> findAccountByUid(Integer uid);

}

```

### 10.2.2 映射文件 

```
    <!-- 定义封装account和user的resultMap -->
    <resultMap id="accountUserMap" type="account">
        <id property="id" column="id"></id>
        <result property="uid" column="uid"></result>
        <result property="money" column="money"></result>
        <!-- 一对一的关系映射：配置封装user的内容
        select属性指定的内容：查询用户的唯一标识：
        column属性指定的内容：用户根据id查询时，所需要的参数的值
        -->
        <association property="user" column="uid" javaType="user" select="com.ff.mapper.IUserMapper.findById"></association>
    </resultMap>

    <!-- 查询所有 -->
    <select id="findAll" resultMap="accountUserMap">
        select * from account
    </select>

    <!-- 根据用户id查询账户列表 -->
    <select id="findAccountByUid" resultType="account">
        select * from account where uid = #{uid}
    </select>
```

### 10.2.3 开启延迟加载策略 

```
        <!--配置参数-->
    <settings>
        <!--开启Mybatis支持延迟加载-->
        <setting name="lazyLoadingEnabled" value="true"/>
        <setting name="aggressiveLazyLoading" value="false"></setting>
    </settings>
```

### 10.2.4 测试代码

```
SqlSession session = DBUtil.getSqlSessionFactory().openSession();
      	IAccountMapper mapper = session.getMapper(IAccountMapper.class);
        List<Account> accounts = mapper.findAll();
        for(Account account : accounts){
            System.out.println("--------每个account的信息------------");
            System.out.println(account);
            System.out.println(account.getUser());
        }
```

# 11 缓存 

​        Mybatis 也提供了缓存策略，通过缓存策略来减少数据库的查询次数，从而提 高性能。 Mybatis 中缓存分为一级缓存，二级缓存。 

## 11.1 一级缓存 

一级缓存是 SqlSession 级别的缓存，只要 SqlSession 没有 flush 或 close，它就存在。 

### 11.1.1 持久层 Mapper 接口 

```
public interface IUserMapper {
    User findById(Integer userId);
}
```

### 11.1.2 映射文件 

```
    <!-- 根据id查询用户 -->
    <select id="findById" parameterType="INT" resultType="user" useCache="true">
        select * from user where id = #{uid}
    </select>
```

### 11.1.3 测试方法 

```
      	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
      	IUserMapper mapper = session.getMapper(IUserMapper.class);
        User user1 = mapper.findById(41);
        System.out.println(user1);

        mapper = session.getMapper(IUserMapper.class);

        User user2 = mapper.findById(41);
        System.out.println(user2);

        System.out.println(user1 == user2);
```



### 11.1.4  一级缓存的分析 

一级缓存是 SqlSession 范围的缓存，当调用 SqlSession 的修改，添加，删除，commit()，close()等

![](./imgs/11/img01.png)

​       第一次发起查询用户 id 为 1 的用户信息，先去找缓存中是否有 id 为 1 的用户信息，如果没有，从数据库查 询用户信息。 得到用户信息，将用户信息存储到一级缓存中。  如果 sqlSession 去执行 commit 操作（执行插入、更新、删除），清空 SqlSession 中的一级缓存，这样 做的目的为了让缓存中存储的是最新的信息，避免脏读。 

​       第二次发起查询用户 id 为 1 的用户信息，先去找缓存中是否有 id 为 1 的用户信息，缓存中有，直接从缓存 中获取用户信息。 

### 11.1.5 测试一级缓存的清空 

```
      	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
      	IUserMapper mapper = session.getMapper(IUserMapper.class);
        User user1 = mapper.findById(41);
        System.out.println(user1);

//        sqlSession.close();
        //再次获取SqlSession对象
//        sqlSession = factory.openSession();

        session.clearCache();//此方法也可以清空缓存

        mapper = session.getMapper(IUserMapper.class);

        User user2 = mapper.findById(41);
        System.out.println(user2);

        System.out.println(user1 == user2);
```

## 11.2 二级缓存 

​       二级缓存是 mapper 映射级别的缓存，多个 SqlSession 去操作同一个 Mapper 映射的 sql 语句，多个 SqlSession 可以共用二级缓存，二级缓存是跨 SqlSession 的。 
![](./imgs/11/img02.png)

​        首先开启 mybatis 的二级缓存。 sqlSession1 去查询用户信息，查询到用户信息会将查询数据存储到二级缓存中。 

​        如果 SqlSession3 去执行相同 mapper 映射下 sql，执行 commit 提交，将会清空该 mapper 映射下的二 级缓存区域的数据。 

​        sqlSession2 去查询与 sqlSession1 相同的用户信息，首先会去缓存中找是否存在数据，如果存在直接从 缓存中取出数据。 

### 11.2.1  二级缓存的开启与关闭 

1，在mybatis/mybatis.xml 文件开启二级缓存 

```
    <settings>
        <!-- 开启二级缓存的支持 --> 
        <setting name="cacheEnabled" value="true"/>
    </settings>
```

2，配置相关的 Mapper 映射文件 

```
<mapper namespace="com.ff.mapper.IUserMapper">
    <!--开启user支持二级缓存-->
    <cache/>
</mapper>
```

3，配置 statement 上面的 useCache 属性 

```
    <!-- 根据id查询用户 -->
    <select id="findById" parameterType="INT" resultType="user" useCache="true">
        select * from user where id = #{uid}
    </select>
```

将 UserMapper.xml 映射文件中的<select>标签中设置 useCache=”true”代表当前这个 statement 要使用 二级缓存，如果不使用二级缓存可以设置为 false。 

### 11.2.2 二级缓存测试 

```
      	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
      	IUserMapper mapper = session.getMapper(IUserMapper.class);

        User user1 = mapper.findById(41);
        System.out.println(user1);
        session.close();//一级缓存消失

    	SqlSession session2 = DBUtil.getSqlSessionFactory().openSession();
        IUserMapper dao2 = session2.getMapper(IUserMapper.class);
        User user2 = dao2.findById(41);
        System.out.println(user2);
        session2.close();

        System.out.println(user1 == user2);
```

经过上面的测试，我们发现执行了两次查询，并且在执行第一次查询后，我们关闭了一级缓存，再去执行第二 次查询时，我们发现并没有对数据库发出 sql 语句，所以此时的数据就只能是来自于我们所说的二级缓存。 

### 11.2.3 二级缓存注意事项 

​        当我们在使用二级缓存时，所缓存的类一定要实现 java.io.Serializable 接口，这种就可以使用序列化 方式来保存对象。

```
public class User implements Serializable {
}
```

# 12 注解开发

Mybatis 也可以使用注解开发方式，这样我们就可以减少编写 Mapper 映射 文件了。

## 12.1 常用注解说明 

```
@Insert:实现新增 
@Update:实现更新 
@Delete:实现删除 
@Select:实现查询 
@Result:实现结果集封装 
@Results:可以与
@Result 一起使用，封装多个结果集 
@ResultMap:实现引用
@Results 定义的封装 
@One:实现一对一结果集封装 
@Many:实现一对多结果集封装 
@SelectProvider: 实现动态 SQL 映射 
@CacheNamespace:实现注解二级缓存的使用
```

## 12.2 注解实现基本 CRUD 

### 12.2.1 实体类 

```
public class User implements Serializable{

    private Integer id;
    private String username;
    private String address;
    private String sex;
    private Date birthday;   
}
```

### 12.2.2 注解方式开发持久层接口 

```

    /**
     * 查询所有用户
     * @return
     */
    @Select("select * from user")
    List<User> findAll();

    /**
     * 保存用户
     * @param user
     */
    @Insert("insert into user(username,address,sex,birthday)values(#{username},#{address},#{sex},#{birthday})")
    void saveUser(User user);

    /**
     * 更新用户
     * @param user
     */
    @Update("update user set username=#{username},sex=#{sex},birthday=#{birthday},address=#{address} where id=#{id}")
    void updateUser(User user);

    /**
     * 删除用户
     * @param userId
     */
    @Delete("delete from user where id=#{id} ")
    void deleteUser(Integer userId);

    /**
     * 根据id查询用户
     * @param userId
     * @return
     */
    @Select("select * from user  where id=#{id} ")
    User findById(Integer userId);

    /**
     * 根据用户名称模糊查询
     * @param username
     * @return
     */
//    @Select("select * from user where username like #{username} ")
    @Select("select * from user where username like '%${value}%' ")
    List<User> findUserByName(String username);

    /**
     * 查询总用户数量
     * @return
     */
    @Select("select count(*) from user ")
    int findTotalUser();
}
```

### 12.2.3 编写 mybatis/mybatis.xml配置文件 

```
<configuration>

    <!-- 配置properties-->
    <properties resource="jdbcConfig.properties"></properties> 
    
    <settings>
        <!-- 开启二级缓存的支持 --> 
        <setting name="cacheEnabled" value="true"/>
    </settings>

    <!--使用typeAliases配置别名，它只能配置bean中类的别名 -->
    <typeAliases>
        <package name="com.ff.bean"></package>
    </typeAliases>
    
	<environments default="development">  <!-- 指定运行使用环境 -->
		<environment id="development">  <!-- 环境名字 -->
			<transactionManager type="JDBC" >  <!-- 指定只用事务类型 -->
				<property name="autoCommit" value="false" />   <!-- 设定是否自动提交 -->
			</transactionManager>
			<dataSource type="POOLED">  <!-- 数据库连接方式 -->
				<property name="driver" value="${jdbc.driver}" />  <!-- 数据库驱动 有的时候mysql版本较高，驱动需要更新-->
				<property name="url" value="jdbc:mysql://127.0.0.1:3306/mybatisdb?useUnicode=true&amp;characterEncoding=UTF-8&amp;serverTimezone=UTC" />
				<property name="username" value="${jdbc.username}"></property>
                <property name="password" value="${jdbc.password}"></property>
			</dataSource>
		</environment>
	</environments>
	
	
		    <!-- 指定带有注解的mapper接口所在位置 -->
    <mappers>
        <mapper class="com.ff.mapper.IUserMapper"></mapper>
    </mappers>

</configuration>
```

### 12.2.3 编写测试方法 

```
public class AnnotationCRUDTest {
	public static void main(String[] args) {
		AnnotationCRUDTest test = new AnnotationCRUDTest();
		
		test.testFindAll();
	}

    
    public void testSave(){
      	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
      	IUserMapper mapper = session.getMapper(IUserMapper.class);
        User user = new User();
        user.setUsername("mybatis annotation");
        user.setAddress("北京市昌平区");

        mapper.saveUser(user);
    }


    public void testUpdate(){
    	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
      	IUserMapper mapper = session.getMapper(IUserMapper.class);
        User user = new User();
        user.setId(57);
        user.setUsername("mybatis annotation update");
        user.setAddress("北京市海淀区");
        user.setSex("男");
        user.setBirthday(new Date());

        mapper.updateUser(user);
    }

    public void testDelete(){
    	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
      	IUserMapper mapper = session.getMapper(IUserMapper.class);
      	mapper.deleteUser(51);
    }


    public void testFindOne(){
    	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
      	IUserMapper mapper = session.getMapper(IUserMapper.class);
        User user = mapper.findById(57);
        System.out.println(user);
    }

    public  void testFindByName(){
    	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
      	IUserMapper mapper = session.getMapper(IUserMapper.class);
//        List<User> users = userDao.findUserByName("%mybatis%");
        List<User> users = mapper.findUserByName("mybatis");
        for(User user : users){
            System.out.println(user);
        }
    }

    public  void testFindTotal(){
    	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
      	IUserMapper mapper = session.getMapper(IUserMapper.class);
        int total = mapper.findTotalUser();
        System.out.println(total);
    }
    
    public void testFindAll(){
    	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
      	IUserMapper mapper = session.getMapper(IUserMapper.class);
      	 List<User> users = mapper.findAll();
         for(User user : users){
             System.out.println(user);
         }
    }
}
```

## 12.3 注解实现复杂关系映射开发 

​        实现复杂关系映射之前我们可以在映射文件中通过配置<resultMap>来实现，在使用注解开发时我们需要借 助@Results 注解，@Result 注解，@One 注解，@Many 注解。

### 12.3.1 注解说明 

```
@Results 注解 
代替的是标签<resultMap>  
该注解中可以使用单个@Result 注解，也可以使用@Result集合 
@Results（{@Result（），@Result（）}）或@Results（@Result（）） 

@Resutl 注解 
代替了 <id>标签和<result>标签  
@Result 中 属性介绍
	id 是否是主键字段  
	column 数据库的列名  
	property 需要装配的属性名  
	one  需要使用的@One 注解（@Result（one=@One）（）））  
	many  需要使用的@Many 注解（@Result（many=@many）（））） 
	
@One 注解（一对一）  
	代替了<assocation>标签，是多表查询的关键，在注解中用来指定子查询返回单一对象。 
@One 注解属性介绍：  
	select  指定用来多表查询的 sqlmapper  
	fetchType 会覆盖全局的配置参数 lazyLoadingEnabled。 
使用格式：  
	@Result(column=" ",property="",one=@One(select=""))
    
@Many 注解（多对一）       
	代替了<Collection>标签,是是多表查询的关键，在注解中用来指定子查询返回对象集合。
注意：聚集元素用来处理“一对多”的关系。需要指定映射的 Java 实体类的属性，属性的 javaType （一般为 ArrayList）但是注解中可以不定义； 
	使用格式：   
		@Result(property="",column="",many=@Many(select="")) 
```

### 12.3.2 添加 User 实体类及 Account 实体类 

Account

```
public class Account implements Serializable {

    private Integer id;
    private Integer uid;
    private Double money;
}
```

User

```
public class User implements Serializable{

    private Integer userId;
    private String userName;
    private String userAddress;
    private String userSex;
    private Date userBirthday;    
}
```

### 12.3.3 注解配置 

IAccountMapper

```
public interface IAccountMapper {

    /**
     * 查询所有账户，并且获取每个账户所属的用户信息
     * @return
     */
    @Select("select * from account")
    @Results(id="accountMap",value = {
            @Result(id=true,column = "id",property = "id"),
            @Result(column = "uid",property = "uid"),
            @Result(column = "money",property = "money"),
            @Result(property = "user",column = "uid",one=@One(select="com.ff.mapper.IUserMapper.findById",fetchType= FetchType.EAGER))
    })
    List<Account> findAll();

    /**
     * 根据用户id查询账户信息
     * @param userId
     * @return
     */
    @Select("select * from account where uid = #{userId}")
    List<Account> findAccountByUid(Integer userId);
}
```

IUserMapper

```
@CacheNamespace(blocking = true)
public interface IUserMapper {

    /**
     * 查询所有用户
     * @return
     */
    @Select("select * from user")
    @Results(id="userMap",value={
            @Result(id=true,column = "id",property = "userId"),
            @Result(column = "username",property = "userName"),
            @Result(column = "address",property = "userAddress"),
            @Result(column = "sex",property = "userSex"),
            @Result(column = "birthday",property = "userBirthday"),
            @Result(property = "accounts",column = "id",
                    many = @Many(select = "com.ff.mapper.IAccountMapper.findAccountByUid",
                                fetchType = FetchType.LAZY))
    })
    List<User> findAll();

    /**
     * 根据id查询用户
     * @param userId
     * @return
     */
    @Select("select * from user  where id=#{id} ")
    @ResultMap("userMap")
    User findById(Integer userId);

    /**
     * 根据用户名称模糊查询
     * @param username
     * @return
     */
    @Select("select * from user where username like #{username} ")
    @ResultMap("userMap")
    List<User> findUserByName(String username);
}
```

### 12.3.4 测试一对一关联及延迟加载 

```
SqlSession session = DBUtil.getSqlSessionFactory().openSession();
    	IUserMapper mapper = session.getMapper(IUserMapper.class);
        List<User> users = mapper.findAll();
        for(User user : users){
            System.out.println(user);
        }
```

## 13 一对多复杂关系映射 

需求：查询用户信息时，也要查询他的账户列表。使用注解方式实现。 

分析：一个用户具有多个账户信息，所以形成了用户(User)与账户(Account)之间的一对多关系。 

## 13.1 基本用法

### 13.1.1 User 实体类

```
public class User implements Serializable{

    private Integer userId;
    private String userName;
    private String userAddress;
    private String userSex;
    private Date userBirthday;

    //一对多关系映射：一个用户对应多个账户
    private List<Account> accounts;

    public List<Account> getAccounts() {
        return accounts;
    }

    public void setAccounts(List<Account> accounts) {
        this.accounts = accounts;
    }  
}
```

### 13.1.2 编写用户的持久层接口并使用注解配置 

```
@CacheNamespace(blocking = true)
public interface IUserMapper {

    /**
     * 查询所有用户
     * @return
     */
    @Select("select * from user")
    @Results(id="userMap",value={
            @Result(id=true,column = "id",property = "userId"),
            @Result(column = "username",property = "userName"),
            @Result(column = "address",property = "userAddress"),
            @Result(column = "sex",property = "userSex"),
            @Result(column = "birthday",property = "userBirthday"),
            @Result(property = "accounts",column = "id",
                    many = @Many(select = "com.ff.mapper.IAccountMapper.findAccountByUid",
                                fetchType = FetchType.LAZY))
    })
    List<User> findAll();
}
```

### 13.1.3 编写账户的持久层接口并使用注解配置 

```
public interface IAccountMapper {

    /**
     * 根据用户id查询账户信息
     * @param userId
     * @return
     */
    @Select("select * from account where uid = #{userId}")
    List<Account> findAccountByUid(Integer userId);
}
```

### 13.1.4 测试方法 

```
    	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
    	IAccountMapper mapper = session.getMapper(IAccountMapper.class);
        List<Account> accounts = mapper.findAll();
        for(Account account : accounts){
            System.out.println(account);
        }
```

## 13.2 基于注解的二级缓存

### 13.2.1  在 mybatis/mybatis.xml 中开启二级缓存支持 

```
    <settings>
        <!-- 开启二级缓存的支持 --> 
        <setting name="cacheEnabled" value="true"/>
    </settings>
```

### 13.2.2 在持久层接口中使用注解配置二级缓存 

```
@CacheNamespace(blocking = true)
public interface IUserMapper {

}
```

mybatis 基于注解方式实现配置二级缓存 

