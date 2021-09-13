# 自定义数据库缓存
框架可自定义数据库缓存，目前紧支持`FirstOrDefault`，`Min`，`Count`，`ToScalar`等返回单行的方法（暂不支持`ToList`查询）。具体可查看[查询](Select)
- 快速使用，无需大规模封装存取
- 可使不同业务使用不同的过期策略
- 此处条件必须是重写了``ToString``或者其他基础类型,
## 使用方法
实现`Creeper.Driver.ICreeperCache`
- 此处需要用户判断`object`类型参数，可能需要单独做序列化操作。
- 在配置`Context`时注入`.UseCache<T>();`。详见[依赖注入](DI)
- 此处框架使用`AddSingleton`注入，建议使用[`IDisposable`](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable?view=net-5.0)作资源管理。
- 快速实现，可参照[示例DbCache](/test/Creeper.xUnitTest/Extensions/RedisDbCache.cs)
- 必须设置全局过期时间，放置冗余过多数据

查询并设置1分钟缓存
``` C#
StudentModel stu = _context.Select<StudentModel>(a => a.Id == 1).ByCache(TimeSpan.FromMinutes(1)).FirstOrDefault();
```

## Cache API
|	Method		|	Return		|	Parameters				|	Description	|
|	:---------	|	:-----		|	:------------			|	:--------	|
|	ExpireSeconds(Property)	|	int	|	-	|	全局过期时间，单位：秒	|
|	Get			|	object		|	string, Type			|	获取key值	|
|	GetAsync	|	Task<bool>	|	int						|	获取key值	|
|	Set			|	bool		|	string,object,int?	|	设置key值并设置过期策略	|
|	SetAsync	|	Task<bool>	|	string,object,int?	|	设置key值并设置过期策略	|
|	Exist		|	bool		|	string					|	检查key是否存在	|
|	ExistAsync	|	Task<bool>	|	string					|	检查key是否存在	|
|	Remove		|	void		|	params string[]			|	删除key	|
|	RemoveAsync	|	Task		|	params string[]			|	删除key	|
