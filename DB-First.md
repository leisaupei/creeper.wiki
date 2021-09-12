# DB First
# .Net Core CLI
推荐使用CLI代码生成工具，写好命令后即可一键生成数据库模型
> 后续会做成dotnet tool
## CLI说明
### 参数

- ``-o`` 输出路径
- ``-p`` 项目名称
- ``-s`` 是否在目标目录创建.sln解决方案文件
- ``--b`` 构建连接字符串，params参数，需要写在末尾
  - ``source`` 数据库ip+端口/路径/地址，如：``127.0.0.1:5432``/
  - ``pwd`` 数据库密码
  - ``user`` 数据库登录用户
  - ``db`` 数据库名称，不需要指定数据库的可留空。如：``access/oracle/sqlite``
  - ``name`` 数据库名称，用于生成名称参数，留空默认是``@type``的值
  - ``type`` 数据库类型，``postgresql/mysql/sqlserver/access/sqlite/oracle``
  - ``provider`` 仅Access需要填写其余忽略
### 构建
#### 单个数据库
``` shell
dotnet bin\Debug\net5.0\Creeper.Generator.dll -o D:\TestCreeper -p TestCreeper -s t --b source=localhost:5432;user=postgres;pwd=123456;db=postgres;type=postgresql
```
#### 多个数据库
``` shell
dotnet bin\Debug\net5.0\Creeper.Generator.dll -o D:\TestCreeper -p TestCreeper -s t --b source=localhost:5432;user=postgres;pwd=123456;db=postgres;name=MyPgTest;type=postgresql source=localhost:3306;user=mysql;pwd=123456;db=mysql_db;name=MySqlTest;type=mysql
```
### 生成规则文件说明

- `` GenerateRules``中，已定义好的元素一般不需要删除，只需添加排除项即可。
- `` GenerateRules``支持使用'*'通配符。
- 命名规则可根据需求修改。
``` json
{
	"GenerateRules": { //全局配置
		"PostgreSqlRules": { //PostgreSql数据库规则
			"Excepts": { //排除
				"Global": { //全局排除策略, 忽略大小写, 支持使用'*'通配符
					"Schemas": [ "pg_toast" ], //排除Schema名称, 此项针对Tables/Views
					"Tables": [ "public.us_rules", "*copy*" ], //排除表格名称
					"Views": [ "public.geography_columns" ], //排除视图名称
					"Composites": [ "public.reclassarg" ] //排除自定义类型名称
				},
				"Customs": { //自定义排除策略，针对对应数据库配置做排除策略
					"Main": { //对应生成字符串name参数，忽略大小写，实体与Global一致
						"Schemas": [],
						"Tables": [],
						"Views": [],
						"Composites": []
					}
				}
			},
			"FieldIgnore": { //字段忽略, 控制返回与插入, 在特性中声明忽略的成员
				"Insert": [ "class.grade.id" ], 
				"Returning": [ "class.grade.id" ], 
				"Update": [ "class.grade.id" ]
			}
		}
	},
	"CreeperNugetVersion": "1.1.0", //引用creeper版本号，一般不需要操作，作者会迭代
	"ModelSuffix": "Model", //实体类后缀，生成实体类会加此后缀
	"ModelNamespace": "Model", //生成实体类命名空间后缀，一般是项目名称+DbStandardSuffix+此参数
	"DbStandardSuffix": "Entity", //项目名称区分后缀 项目名称+此后缀
}
```