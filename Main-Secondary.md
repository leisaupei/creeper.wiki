# 主从数据库
## 全局设置
框架支持一主多从数据库，根据场景选择查询的主/从数据库，优先使用全局数据库主从策略，详见[依赖注入](DI)
```C#
/// <summary>
/// 数据库主从使用策略
/// </summary>
public enum DataBaseTypeStrategy
{
	/// <summary>
	/// 只使用从库, 没有从库会报错
	/// </summary>
	OnlySecondary = 1,
	/// <summary>
	/// 从库优先, 如果从库是Empty自动使用主库
	/// </summary>
	MainIfSecondaryEmpty = 2,
	/// <summary>
	/// 只使用主库
	/// </summary>
	OnlyMain = 3,
}
```
## 局部使用
在语句中使用`By(DataBaseType)`即可切换主从数据库
``` C#
public enum DataBaseType
{
	/// <summary>
	/// 根据<see cref="DataBaseTypeStrategy"/>主从策略选择
	/// </summary>
	Default = 0,
	/// <summary>
	/// 主库
	/// </summary>
	Main = 1,
	/// <summary>
	/// 从库
	/// </summary>
	Secondary
}
```
### SqlBuilder语句
```C#
StudentModel stu = _context.Select<StudentModel>(a => a.Id == 1)
	.By(DataBaseType.Secondary).FirstOrDefault();
```
### 自定义查询
``` C#
_context.Get(DataBaseType.Secondary).ExecuteReader();
//Context实现的方法中有可选参数选择主从数据库
_context.ExecuteReader(@CommandText, @DbParameters, @CommandType, DataBaseType.Secondary);
```