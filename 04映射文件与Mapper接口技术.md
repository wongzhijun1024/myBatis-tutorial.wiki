### 一，特殊符号转义

在xml文件中有些字符会产生冲突，当产生冲突时，我们可以使用对应的转义字符，MyBatis的映射文件也是xml文件，因此这个技术同样适用。

#### 1，转义字符

| 字符     | <     | >     | &      | '       | "       |
| -------- | ----- | ----- | ------ | ------- | ------- |
| 转义字符 | & lt; | & gt; | & amp; | & apos; | & quot; |

#### 2,示例

```
<delete id="deleteByMinAge"ddd"AndMaxAGE">
	 	delete from Stu where age > #{minAge} and age < #{maxAge}
</delete>
上面的代码应该改写成下面的代码
<delete id="deleteByMinAgeAndMaxAGE">
	 	delete from Stu where age &gt; #{minAge} and age &lt; #{maxAge}
</delete>
```

#### 二，参数传递方式

1. 映射文件中使用标签insert、delete、update、select来分别表示增删改查
2. 映射文件中写的增删改查的sql语句中有时需要传递参数。
3. 增删改查的sql语句的参数传递方式完全相同

#### 1，Map

##### （1）映射文件

```
<insert id="insertTeacher">
insert into teacher(name, sex, age, pwd)
values(#{myName},#{mySex},#{myAge},#{myPwd})	
</insert>
```

##### （2）TeacherMapper接口中方法

```
public int insertTeacher(Map<String, Object> map);
```

##### （3）使用

```
public void insertTeacherTest() {
		SqlSession session = DBUtil.getSqlSessionFactory().openSession(); 
		TeacherMapper teacherMapper = session.getMapper(TeacherMapper.class);
		Map<String, Object> map = new HashMap<>();
		map.put("myName", "刘少");
		map.put("mySex", "男");
		map.put("myAge", 100);
		map.put("myPwd", "1234567");
		teacherMapper.insertTeacher(map);
		session.commit();//提交
		session.close();
}
```

#### 2,注解方式

##### （1）映射文件TeacherMapping.xml

```
<insert id="insertTeacher">
	insert into teacher(name, sex, age, pwd)
values(#{myName},#{mySex},#{myAge},#{myPwd})	
</insert>
```

##### （2）接口TeacherMapper.java

```
public int insertTeacher(@Param("myName")String name,@Param("mySex")String sex,  @Param("myAge")int age,  @Param("myPwd")String pwd);
```

##### （3）使用

```
public void insertTeacherTest() {
		SqlSession session = DBUtil.getSqlSessionFactory().openSession(); 
		TeacherMapper teacherMapper = session.getMapper(TeacherMapper.class);
		teacherMapper.insertTeacher( "老子", "男", 23, "123");
		session.commit();//提交
		session.close();
}
```

#### 3，JavaBean方式

##### （1）概述

1. 映射文件中参数名字必须与javaBean中属性名字相同，类型也必须匹配
2. javaBean中属性一定要对应完映射文件中参数，javaBean中属性可以有多余的属性，但是不能少
3. javaBean不一定是jopo,有时候jopo根本适应不了，这时候要重新创建javaBean

```
<delete id="deleteByMinMaxId">
   delete from teacher where  id &gt; #{minId} and id &lt; #{maxId}
</delete>
```

##### （2）示例

###### （一）映射文件TeacherMapping.xml

```
<insert id="insertTeacher">
		insert into teacher(name, sex, age, pwd)values(#{name},#{sex},#{age},#{pwd})	
</insert>
```

###### （二）TeacherMapper接口中方法

```
public int insertTeacher(Teacher teacher);
```

###### （三）JavaBean

```
public class Teacher {
	private int id;
	private String name;
	private String sex;
	private int age;
	private String pwd;
	public Teacher() {
		super();
	}
	public Teacher(String name, String sex, int age, String pwd) {
		super();
		this.name = name;
		this.sex = sex;
		this.age = age;
		this.pwd = pwd;
	}
}
```

###### （四）使用

```
public void insertTeacherTest() {
		SqlSession session = DBUtil.getSqlSessionFactory().openSession(); 
		TeacherMapper teacherMapper = session.getMapper(TeacherMapper.class);
		teacherMapper.insertTeacher( new Teacher("老子1", "男", 23, "123"));
		session.commit();//提交
		session.close();
}
```

### 三，返回值

映射文件对应的mapper接口方法返回值分为两类：“增删改”和“查询”

#### 1，增删改的返回值类型

Mapper中接口的增删改的抽象方法返回值类型可以是void，也可以设置成int，int表示操作影响了多少条记录,映射文件中不用设置返回值类型。

##### （1）删除示例

```
   <delete id="deleteAllTeacher">
      	delete from teacher
   </delete>
```

public void *deleteAllTeacher()*

*或* 

public int deleteAllTeacher()

##### （2）更新示例

```
  <update id="updateSex">
    	  update teacher set sex=#{newSex} where sex=#{oldSex}
   </update>
```

public void updateSex(@Param("newSex")String newSex, @Param("oldSex") String oldSex)

*或* 

public int updateSex(@Param("newSex")String newSex, @Param("oldSex") String oldSex)

##### （3）插入示例

```
  <insert id="insertTeacher">
     	 insert into teacher(name, sex, age, pwd)
     	 values(#{name},#{sex},#{age},#{pwd})
   </insert>
```

public void insertTeacher(@Param("name")String name, @Param("sex") String sex,@Param("age")int age, @Param("pwd")String pwd);

*或* 

public int insertTeacher(@Param("name")String name, @Param("sex") String sex,@Param("age")int age, @Param("pwd")String pwd);

#### 2，返回值类型

映射文件中，<select>必须要加返回值属性，具体情况有以下四种

##### （1）基本类型或字符串

```
	<select id="totalizeTeacher" resultType="int">
		select count(*) from teacher
	</select>
```

public int totalizeTeacher();

```
	<select id="getNameById" resultType="string">
		select name from teacher where id=#{id}
	</select>
```

public String getNameById(int id);

##### （2）javaBean或List

```
	<select id="selectAllTeacher" resultType="com.xxx.po.Teacher">
		select id, name, sex, age, pwd from teacher
	</select>
```

public List<Teacher> selectAllTeacher();

```
	<select id="selectTeacherById" resultType="com.xxx.po.Teacher">
		select id, name, sex, age, pwd from teacher where id=#{id}
	</select>
```

public Teacher selectTeacherById(int id);

```
<select id="countSexNumber" resultType="com.xxx.po.SexItem">
		select sex, count(sex) as number from teacher group by sex
</select>
```

public List<SexItem> countSexNumber();

### 四，多表连接查询

多表连接查询的传参方式与返回值类型与前面讲的没有区别

#### 1，映射文件

```
<mapper namespace="com.ff.mapper.ClazzMapper">
	<select id="selectAllClassAndStu" resultType="com.xxx.po.ClazzStu">
		select  clazz.id as clazzid, clazz.name as clazzname, 
		stu.id as stuid, stu.name as stuname, sex as stusex
		from stu inner join clazz on clazz.id=stu.fclazzid
	</select>
</mapper>
```

#### 2，接口文件

```
public interface ClazzMapper {
	public List<ClazzStu> selectAllClassAndStu();
}
```

#### 3，代码

```
public class ClazzStu {
	private int clazzid;
	private String clazzname;
	private int stuid;
	private String stuname;
	private String stusex;
}
```

### 五，resultMap元素配置返回结果

```
	<resultMap type="com.ff.po.ClazzStu" id="classMap">
		<id column="id" property="id"/>
        <result column="name" property="name"/>
        <result column="sex" property="sex"/>
	</resultMap>
```

```
	<select id="selectAllClassAndStu" resultType="classMap">
		select id ,name,sex from user
	</select>
```

### 六，映射文件中sql元素

```
<sql id="base_list">
   id,name,sex
</sql>
```

```
<select id="selectAllClassAndStu" resultType="classMap">
	select <include refid="base_list"/> from user
</select>
```

### 七，映射文件#与$的区别

\#{value}会被当作预编译的占位符，

${value}是直接取出value的值，不会取出任何东西

#### 1，映射文件

```
<select id="selectByName1" resultType="com.xxx.po.User">
    select * from user where name  like '${name}'
</select>
```

  selectByName2("张%");   select * from user where name  like  '张%'

```
<select id="selectByName2" resultType="com.xxx.po.User">
    select * from user where name  like  #{name}  
</select>
```

selectByName2("张%");  select * from user where name  like  '张%' 

#### 2，Mapper接口

```
public interface UserMapper {
    List<User> selectByName1(@Param("name")String name);
    List<User> selectByName2(@Param("name")String name);
}
```

#### 3，实例

```
public void selectByNameTest1() {
        SqlSession s = openSqlSession();
        UserMapper mapper = s.getMapper(UserMapper.class);
        	 List<User> list = mapper.selectByName1("张");
        s.close();
        for (User user : list) {
            	System.out.println(user);
        }
}
public void selectByNameTest2() {
        SqlSession s = openSqlSession();
        UserMapper mapper = s.getMapper(UserMapper.class);
                 List<User> list = mapper.selectByName2("张%");
        s.close();
        for (User user : list) {
          	  System.out.println(user);
        }
}
```

### 八，映射文件中省写jdbcType和parameterType属性

映射文件中一般都会省略jdbcType和parameterType

```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd" >
<mapper namespace="com.xxx.mapper.UserMapper" >
  <resultMap id="BaseResultMap" type="com.xxx.po.User" >
    <id column="id" property="id" jdbcType="INTEGER" />
    <result column="name" property="name" jdbcType="CHAR" />
    <result column="sex" property="sex" jdbcType="CHAR" />
    <result column="birthday" property="birthday" jdbcType="TIMESTAMP" />
  </resultMap>

  <delete id="deleteByPrimaryKey" parameterType="java.lang.Integer" >
    delete from user
    where id = #{id,jdbcType=INTEGER}
  </delete>

</mapper>
```

### 九，数据库的字节类型字段处理

#### 1，四种BLOB类型

- TinyBlob 最大 255B
- Blob 最大 65K
- MediumBlob 最大 16M
- LongBlob 最大 4G

以字节形式存储，常用于存储

1. 图片
2. 音乐
3. 视频
4. 大文本
5. xls文件
6. 等



当使用MediumBlob 或LongBlob 类型的时候，如果存储的内容太大(虽然没有超过16M或4G)，会报异常"*.***PacketTooBigException: Packet for query is too large**"。并不是字段设置为LongBlob就真的能保存大小为4G的字段内容，在实计的开发中，建议保存文件地址，而不要把文件内容保存到字段。

### 十，动态Sql

#### 1，概述

##### （1）动态 SQL

动态 SQL 语句是在应用程序运行时被编译和执行的. 采用功能强大的基于 OGNL 的表达式拼接Sql语句

##### （2）动态sql中的元素

- if
- choose (when, otherwise)
- trim 
- where 
- set
- foreach

#### 2，insert语句

```
<insert id="insert">

      <trim prefix="(" suffix=")      suffixOverrides="," >
        <if test="id != null">
                id,
        </if>
        <if test="name != null">
           	name,
        </if>
        <if test="sex != null">
           	sex,
        </if>
      </trim>
      <trim prefix="values (" suffix=")" suffixOverrides=",">
        <if test="id != null">
           	#{id},
        </if>
        <if test="name != null">
           	#{name},
        </if>
        <if test="sex != null">
          	 #{sex},
        </if>
      </trim>
   </insert>
```

#### 3，修改语句

set-if

```
<update id="update" parameterType="com.xxx.po.User">
      <set>
        <if test="name != null">
          	 name = #{name},
        </if>
        <if test="sex != null">
           	sex = #{sex},
        </if>
      </set>
      where id = #{id}
   </update>
```

### 四，删除、修改、查询的条件

#### （1）choose

int deleteUserByOneField(User user);

只选择一个作为条件

```
<delete id="deleteUserByOneField">
      delete from user where 1=1
      <choose>
        <when test="id!=null and id!=''">
           	and id=#{id}
        </when>
        <when test="name!=null and name!=''">
          	 and name=#{name}
        </when>
        <otherwise>
           	and height=#{height}
        </otherwise>
      </choose>
   </delete>
```

#### （2）if 条件

选0到多个的并列条件

```
int  deleteByMultipleFields(User user)
<delete id="deleteByMultipleFields">
      delete from user where 1=1
      <if test="id!=null and id!=''">
        	and id=#{id}
      </if>
      <if test="name!=null and name!=''">
        	and name=#{name}
      </if>
      <if test="sex!=null and sex!=''">
        	and sex=#{sex}
      </if>
      <if test="height!=null and height!=''">
        	and height=#{height}
      </if>
      <if test="birthday!=null and birthday!=''">
        	and birthday=#{birthday}
      </if>
   </delete>
```

代码：

```
User user = new User();
user.setId(10);
user.setSex('女')
mapper.deleteByMultipleFields(user);     

sql==>delete from user where 1=1  and id=#{id} and sex=#{sex}
```

说明：

- 当deleteByMultipleFields(User user)参数user对象中的所有字段只要不为空，则以它们并列作为条件。id的值为0时当作空处理
- 1=1不可省，否则当user对象中所有属性都为空时，动态生成的sql是错的。即会生成错语的sql语句 "delete from user where"。如果有1=1存在。当user对象中所有属性都为空时，生成的sql语句是 "delete from user where 1=1"，即全查

#### （3）where

```
<delete id="deleteByMultipleFields">
  delete from user  
  <where>
       <if test="id!=null and id!=''">
        	and id=#{id}
      </if>
      <if test="name!=null and name!=''">
        	and name=#{name}
      </if>
      <if test="sex!=null and sex!=''">
        	and sex=#{sex}
      </if>
      <if test="height!=null and height!=''">
        	and height=#{height}
      </if>
      <if test="birthday!=null and birthday!=''">
        	and birthday=#{birthday}
      </if>
      </where>
</delete>'
```

Java代码

```
User user = new User();
user.setId(10);
mapper.deleteByMultipleFields(user);
```

delete from user where  id=#{id}

#### (4)foreach

例1：

List<User> selectIn(**int**[]** ids);

```
<select id="selectIn" resultType="com.xxx.po.User">
      select * from user where id in
      <foreach collection="array" item="arr" open="(" close=")" separator=",">
        	#{arr}
      </foreach>
</select>
```

- collection=*"array"---*表示参数为数组，如果改为list则表示参数为List
- open=*"("* close=*")"* separator=*","*---表示值在( )中，多个值之间使用","分隔
- item=*"arr" ---*表示变量

```
mapper.selectIn(new Integer[ ]{1,2,3});
sql--> select * from user where id in(1,2,3);
```

例2：

List<User> selectIn(list<Integer> list);

```
<select id="selectIn" resultType="com.xxx.po.User">
      select * from user where id in
      <foreach collection="list" item="arr" open="(" close=")" separator=",">
        	#{arr}
      </foreach>
</select>
```

- collection=*"array"---*表示参数为数组，如果改为list则表示参数为List
- open=*"("* close=*")"* separator=*","*---表示值在( )中，多个值之间使用","分隔
- item=*"arr" ---*表示变量

```
List<Integer> list = new ArrayList();
list.add(1);
list.add(2);
list.add(3);
mapper.selectIn(list);
sql--> select * from user where id in(1,2,3);
```

