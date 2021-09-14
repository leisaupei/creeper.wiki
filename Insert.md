# Insert
需要遵循自增整型主键必须大于0的规范，若入参小于等于0，则按照各数据库自增规范插入数据，**并不建议显式赋值自增主键**
``` C#
[CreeperTable(@"""public"".""people""")]
public partial class PeopleModel : ICreeperModel
{
    //唯一键
    [CreeperColumn(IsPrimary = true)] 
    public Guid Id { get; set; }
    //年龄
    public int Age { get; set; }
    //姓名
    public string Name { get; set; }
}
```
## 规则
- 随机主键：若类型是`Guid`可忽略，框架会使用`Guid.NewGuid()`自动生成；其他需要显式赋值 <br>
- 自增主键：如果是`default`，则忽略，否则会取该值存入数据库（**并不建议显式赋值自增主键**）<br>
- 表示创建时间字段：名称为`create_time`/`createtime`(忽略大小写)的非空字段，如果是`default`会主动赋值为`DateTime.Now`
## Insert插入后返回实体类
``` C#
var people = new PeopleModel
{
    Age = 25,
    Name = "小明",
};
PeopleModel info = _context.InsertResult(people);
```
## 插入后返回修改行数
### 插入单条数据
``` C#
var people = new PeopleModel
{
    Age = 25,
    Name = "小明",
};
int affectedRows = _context.Insert(people);
```
### 插入多条数据
此处插入多条只能返回修改行数
- `singleCommand`是否使用单命令插入。
    - `true`：使用`INSERT INTO [Table] VALUES([Values1]),([Values2])`插入数据库
	- `false`：使用`INSERT INTO [Table] VALUES([Values1]);INSERT INTO [Table] VALUES([Values2]);`插入数据库
``` C#
List<PeopleModel> peoples = new List<PeopleModel>();
peoples.Add(new PeopleModel { Age = 25, Name = "小明" });
peoples.Add(new PeopleModel { Age = 26, Name = "小红" });
int affectedRows = _context.InsertRange(peoples, singleCommand: true);
```

## 根据条件插入
当`Name`为小明的数据不存在时，插入`people`
``` C#
PeopleModel people = new PeopleModel { Age = 25, Name = "小明" });
int affectedRows = _context.Insert<PeopleModel>().Set(people)
    .WhereNotExists(binder => binder.Where(a => a.Name == "小明"))
    .ToAffrows(); //此处out可将原变量修改为update后的值, 也可忽略
```
> Where更多用法详见[查询表达式](SelectExpression)