# 自定义查询 
框架提供可直接调用ADO进行查询。也可直接调用存储过程、函数等。
## 主从数据库切换
具体可查看[主从数据库](Main-Secondary#自定义查询)
## ExecuteNonQuery
``` C#
DbParameter[] ps = new[] {
    new NpgsqlParameter("name", "小明"), 
    new NpgsqlParameter("id", 1)
};
int affrows = _context.ExecuteNonQuery("update student set name = @name where id = @id", ps, CommandType.text);
```
## ExecuteScalar
``` C#
DbParameter[] ps = new[] { new NpgsqlParameter("id", 1) };
string name = _context.ExecuteScalar<string>("select id from student where id = @id", ps, CommandType.text);
```

## ExecuteReader
此处包含几个语法糖
### 返回单行ExecuteReaderFirst
``` C#
DbParameter[] ps = new[] { new NpgsqlParameter("id", 1) };
(int id, string name) stu = _context.ExecuteReaderFirst<(int, string))>("select id,name from student where id = @id", ps, CommandType.text);
```
> 接收泛型与`FirstOrDefault<T>`使用一致，详见[查询表达式-查询返回类型](Select#查询返回类型)

### 返回多行ExecuteReaderList
``` C#
DbParameter[] ps = new[] { new NpgsqlParameter("id", 1) };
(int id, string name) stu = _context.ExecuteReaderList<(int, string)>("select id,name from student", ps, CommandType.text);
```
> 接收泛型与`ToList<T>`使用一致，详见[查询表达式-查询返回类型](Select#查询返回类型)

### 管道ExecuteReaderPipe
此模式是把所有SQL语句合并统一至数据库执行，统一返回结果使用`DbDataReader.NextResult()`读取结果集。所以返回修改行数和返回结果集不能混合使用，如果混合使用会抛出[NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/system.notsupportedexception?view=net-5.0)异常
> Access/Oracle不支持此方法
#### 查询
- 此处`Pipe`方法也支持泛型<br>
- 返回集合类型是`object[]`，使用强制转化为需要使用的类型即可<br>
- 只支持皆为返回受影响行数或皆为返回集合，不支持返回受影响行数和集合混合返回
``` C#
ISqlBuilder[] sqls = new ISqlBuilder[] {
    _context.Select<StudentModel>().WhereAny(a => a.Id, new[] { StuPeopleId1, StuPeopleId2 }).ToListPipe(),
    _context.Select<StudentModel>().Where(a => a.Id == StuPeopleId1).FirstOrDefaultPipe<(Guid, string)>("id,name"),
};
object[] obj = _context.ExecuteReaderPipe(sqls);

List<StudentModel> info1 = (obj[0] as object[]).OfType<StudentModel>().ToList();
(Guid, string) info2 = ((Guid, string))obj[1];
```


#### 更新/插入/删除
``` C#
ISqlBuilder[] sqls = new ISqlBuilder[] {
    _context.Update<StudentModel>().Set(a => a.Name, "小明").Where(a => a.Id == 1).ToAffrowsPipe(),
    _context.Delete<StudentModel>().Where(a => a.Id == 1).ToAffrowsPipe(),
    _context.Insert<StudentModel>().Set(new StudentModel { Id = 3, Name = "小云" }).ToAffrowsPipe(),
};
object[] obj = _context.ExecuteReaderPipe(sqls);
var affrows = obj.OfType<int>().Sum();
```
### 长连接ExecutePipe
此模式是打开连接，执行多个SQL语句后关闭
```C#
var total = 0;
var affrows = 0;
Context.ExecutePipe(execute =>
{
	total = execute.Select<StudentModel>().Count();
	affrows = execute.Update<StudentModel>().Set(a => a.Name, "小明").Where(a => a.Id == 1).ToAffrows();
});
```
### 自定义ExecuteReader
此处是最基础的`DataReader`操作
``` C#
public class Student
{
    public string Name { get; set; }
    public int Id { get; set; }
}
string sql = "select id, name from student";
List<Student> stus = new List<Student>();
_context.ExecuteReader(reader => {
    Student stu = new Student();
    stu.Name = reader["name"].ToString();
    stu.Id = Convert.ToInt32(reader["id"]);
    stus.Add(stu);
}, sql);
```