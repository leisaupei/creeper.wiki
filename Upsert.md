# Upsert
示例实体类
``` C#
[CreeperTable(@"""public"".""people""")]
public partial class PeopleModel : ICreeperModel
{
    //唯一键
    //自增整型主键此处为
    [CreeperColumn(IsPrimary = true, IsIdentity = true)] 
    public int Id { get; set; }
    //年龄
    public int Age { get; set; }
    //姓名
    public string Name { get; set; }
}
```
## 特性
INSERT OR UPDATE
### 使用规则
- 根据数据库主键更新/插入，仅返回受影响行数。
- 此处非主键唯一键(UniqueKey)不会并列为匹配条件，**MySQL除外, 使用的是ON DUPLICATE KEY语法**, 所以包含唯一键的表，**可能执行Insert操作时**，需要保证数据库不包含此行。
- 若主键条件行不存在，或主键值赋值为`default`(不赋值或忽略)时，必定是插入；以下是插入规则：
    - 整型自增主键：根据数据库自增标识；***注意：不是Upsert传入的主键值***
    - 随机唯一主键：使用传入参数。若`Guid`类型值为`default`，框架会使用`Guid.NewGuid()`自动生成，其他算法需要自主赋值。
- 若主键条件行存在，则更新该行
### 返回规则

## 使用
此处逻辑为：如果Id=1的行存在, 则更新该行; 否则插入一行, Id(自增主键)取决于数据库自增标识。
``` C#
PeopleModel people = new PeopleModel { Id = 1, Age = 25, Name = "小明" };
//返回插入行
PeopleModel result = _context.UpsertResult(people);
//只返回受影响行数
int affrows = _context.Upsert(people);
```
> 注意：若Table没有主键会抛出异常