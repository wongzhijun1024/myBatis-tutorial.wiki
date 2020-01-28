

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

##### （1）映射文件ClassRoomMapper.xml

```
	<insert id="insertClassRoom">
		insert into classroom(name, teacherId)
		values(#{myName},#{teacherId})
	</insert>
```

##### （2）接口ClassRoomMapper.java

```
public int insertClassRoom(@Param("myName")String name,@Param("teacherId")int teacherId);
```

##### （3）使用

```
	public void insertClassRoom() {
		// 创建SqlSession会话对象
		SqlSession session = DBUtil.getSqlSessionFactory().openSession();
		// 创建教室映射器
		ClassRoomMapper classRoomMapper = session.getMapper(ClassRoomMapper.class);
		// 插入数据
		classRoomMapper.insertClassRoom("一班", 1);
		// 会话提交
		session.commit();
		// 会话关闭
		session.close();
	}
```

#### 3，JavaBean方式

##### （1）概述

1. 映射文件中参数名字必须与javaBean中属性名字相同，类型也必须匹配
2. javaBean中属性一定要对应完映射文件中参数，javaBean中属性可以有多余的属性，但是不能少
3. javaBean不一定是jopo,有时候jopo根本适应不了，这时候要重新创建javaBean示例

###### （一）映射文件StudentMapper.xml

```
	<insert id="insertStudent">
		insert into student(name, classroom_id)
		values(#{name},#{classroomId})
	</insert>
```

###### （二）StudentMapper接口中方法

```
	public int insertStudent(Student student);
```

###### （三）JavaBean

```
public class Student {
	private int id;
	private String name;
	private int classroomId;
}
```

###### （四）使用

```
	public void insertStudent() {
		// 创建SqlSession会话对象
		SqlSession session = DBUtil.getSqlSessionFactory().openSession();
		// 创建教室映射器
		StudentMapper studentMapper = session.getMapper(StudentMapper.class);
		//创建学生对象
		Student student = new Student();
		student.setName("小刚");
		student.setClassroomId(1);
		// 插入数据
		studentMapper.insertStudent(student);
		// 会话提交
		session.commit();
		// 会话关闭
		session.close();
	}
```

### 三，返回值

映射文件对应的mapper接口方法返回值分为两类：“增删改”和“查询”

#### 1，增删改的返回值类型

Mapper中接口的增删改的抽象方法返回值类型可以是void，也可以设置成int，int表示操作影响了多少条记录,映射文件中不用设置返回值类型。

##### （1）删除示例

```
   <delete id="deleteTeacherById">
      	delete from student where id = #{id}
   </delete>
```

public int deleteAllTeacher()

##### （2）更新示例

```
	<update id="updateStudentById">
		update student set name=#{name},classroom_id=#{classroomId} WHERE id=#{id}
	</update>
```

​	public int updateStudentById(Student student);

##### （3）插入示例

```
	<insert id="insertStudent">
		insert into student(name, classroom_id)
		values(#{name},#{classroomId})
	</insert>
```

​	public int insertStudent(Student student);

#### 2，返回值类型

映射文件中，<select>必须要加返回值属性，具体情况有以下四种

##### （1）基本类型或字符串

```
	<select id="totalizeStudent" resultType="int">
		select count(*) from student
	</select>
```

​	public int totalizeStudent();

```
	<select id="getNameById" resultType="string">
		select name from student
		where id=#{id}
	</select>
```

​	public String getNameById(Student student);

##### （2）javaBean或List

```
	<select id="selectAllStudent" resultType="com.ff.po.Student">
		select * from teacher
	</select>
```

​	public List<Student> selectAllStudent();

```
	<select id="selectStudentById" resultType="com.ff.po.Student">
		select *from student where id=#{id}
	</select>
```

​	public Student selectStudentById(Student student);

### 

### 四，映射文件中sql元素

映射文件：StudentMapping.xml

```
<sql id="base_list">
	id,name
</sql>
<select id="selectAllStudent" resultType="com.ff.po.Student">
	select <include refid="base_list"/> from student
</select>
```

StudentMapper

```
public List<Student> selectAllStudent();
```

StudentMapperTest

```
public void selectAllStudent() {
	// 创建SqlSession会话对象
	SqlSession session = DBUtil.getSqlSessionFactory().openSession();
	// 创建教室映射器
	StudentMapper studentMapper = session.getMapper(StudentMapper.class);

	// 获得学生列表
	List<Student> list = studentMapper.selectAllStudent();
	System.out.print(list);
	// 会话提交
	session.commit();
	// 会话关闭
	session.close();
}
```



### 五，映射文件#与$的区别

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

### 六，映射文件中省写jdbcType和parameterType属性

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

### 七，数据库的字节类型字段处理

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

### 八，动态Sql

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

