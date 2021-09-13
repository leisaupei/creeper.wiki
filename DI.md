# DependencyInjection依赖注入
## AddCreeper
``` C#
public void ConfigureServices(IServiceCollection services)
{
    services.AddCreeper(options =>
    {
        //PostgreSqlContext可由生成器生成或继承CreeperContextBase实现即可
        options.AddPostgreSqlContext<PostgreSqlContext>(context =>
        {
            context.UseCache<RedisDbCache>();
            //数据库主从策略 从库优先,没有会报错/从库优先,没有会使用主库/只使用主库
            context.UseStrategy(DataBaseTypeStrategy.MainIfSecondaryEmpty);
            //添加主库配置
            context.UseConnectionString("MainDbConnectionString");
            //添加多个从库配置
            context.UseSecondaryConnectionString(new[] { "SecondaryDbConnectionStrings" });
        });
        //此处可添加多种数据库配置, 使用DbContext的对象名称作区分
        //options.AddMySqlContext<MySqlSqlContext>(t =>
        //{
        //    context.UseCache<RedisDbCache>();
        //    //数据库主从策略 从库优先,没有会报错/从库优先,没有会使用主库/只使用主库
        //    context.UseStrategy(DataBaseTypeStrategy.MainIfSecondaryEmpty);
        //    //添加主库配置
        //    context.UseConnectionString("MainDbConnectionString");
        //    //添加多个从库配置
        //    context.UseSecondaryConnectionString(new[] { "SecondaryDbConnectionStrings" });
        //});
    });
}
```

> - `context.UseCache<DbCache>()`参阅[数据库缓存](DbCache)
> - `PostgreSqlContext`参阅[CreeperContext说明](DB-First)
> 
## Controller或其他注入类
``` C#
public class SomeController : Controller
{
    //如果此处使用多个DbContext, 直接使用DbContext名称或使用以下调用方式也行
    //private readonly Creeper.Driver.ICreeperContext _context;
    //public SomeController(IEnumerable<Creeper.Driver.ICreeperContext> contexts)
    //{
    //    _context = contexts.FirstOrDefault(c => c is PostgreSqlContext);
    //}
    private readonly Creeper.Driver.ICreeperContext _context;
    public SomeController(Creeper.Driver.ICreeperContext context)
    {
        _context = context;
    }

    [HttpGet]
    public DbModel SomeAction()
    {
        return _context.Select<DbModel>().Where(a => a.DbField == SomeValue).ToOne();
    }
}
```
## CreeperContext API
|	Method							|	Parameters				|	Description	|
|	:---------						|	:------------			|	:--------	|
|	UseCache						|	\<Creeper.Driver.ICeeperCache\>			|	设置数据库缓存对象	|
|	UseStrategy						|	Creeper.Generic.DataBaseTypeStrategy	|	设置数据库主从策略	|
|	UseConnectionString				|	string					|	设置主库	|
|	UseSecondaryConnectionString	|	params string[]			|	设置多个从库	|
|	UseConnectionOptions			|	Action\<DbConnection\>	|	DbConnection设置	|
|	UseGemotry						|	-						|	使用空间数据类型(仅供MySQL选填)	|
|	SetColumnNameStyle				|	Creeper.Generic.ColumnNameStyle			|	设置数据库字段命名规范(Oracle必填)	|
