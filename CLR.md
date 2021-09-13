# 类型映射
## PostgreSQL
|	PostgreSQL类型					|	.net类型					|	备注		|
|	:-------------					|	:------------				|	:--------	|
|	serial2/serial4/serial8			|	short/int/long				|	序列字段	|
|	uuid							|	Guid						|				|
|	int2							|	short						|				|
|	int4							|	int							|				|
|	int8							|	long						|				|
|	bpchar/char/varchar/text		|	string						|				|
|	float4							|	float						|				|
|	float8							|	double						|				|
|	numeric							|	decimal						|				|
|	money							|	decimal						|	不支持money类型自增及COALESCE语法	|
|	json/jsonb						|	JToken						|	支持NewtonSoft.Json			|
|	date/timetz/timestamp/timestamptz |	DateTime					|				|
|	interval/time					|	TimeSpan					|				|
|	bool							|	bool						|				|
|	bytea							|	byte[]						|				|
|	lseg							|	NpgsqlLSeg					|	NpgsqlTypes	|
|	box								|	NpgsqlBox					|	NpgsqlTypes	|
|	line							|	NpgsqlLine					|	NpgsqlTypes	|
|	point							|	NpgsqlPoint					|	NpgsqlTypes	|
|	polygon							|	NpgsqlPolygon				|	NpgsqlTypes	|
|	box								|	Npgsqlbox					|	NpgsqlTypes	|
|	circle							|	NpgsqlCircle				|	NpgsqlTypes	|
|	geometry						|	PostgisGeometry				|	PostGis空间数据类型	|
|	hstore							|	Dictionary<string, string>	|	hstore扩展类型			|
|	macaddr							|	PhysicalAddress				|				|
|	xml								|	XmlDocument					|				|
|	inet							|	IPAddress					|				|
|	cidr							|	(IPAddress, int)			|				|
|	bit/varbit						|	BitArray					|	bit(1)DataReader返回值为bool类型，框架会转成BitArray类型，流类型建议使用bytea		|
|	[enum type]						|	Enum							|	自定义枚举类型<sup>[\[1\]](CLR#解析)</sup>	| 
|	[array type]					|	\[\]\(多维\[,,\]\)			|	支持多维数组	| 
|	[composite type]				|	struct对象					|	支持复合类型<sup>[\[2\]](CLR#解析)</sup>	| 

## MySql
|	MySQL类型						|	.net类型					|	备注		|
|	:-------------					|	:------------				|	:--------	|
|	int								|	int			|		|
|	bigint							|	long		|		|
|	binary/blob/varbinary/tinyblob	|	byte[]		|		|
|	bit								|	byte		|		|
|	char/varchar/tinytext/text/json/set	|	string		|		|
|	char(36)						|	Guid		|	char(36)自动转化为Guid类型	|
|	datetime/date/timestamp			|	DateTime	|		|
|	decimal/numberic				|	decimal		|		|
|	double							|	double		|		|
|	enum							|	Enum		|	支持枚举类型<sup>[\[1\]](CLR#解析)</sup>，元素需要符合C#成员命名规则	|
|	float							|	float		|		|
|	real							|	double		|		|
|	smallint/year					|	short		|		|
|	time							|	TimeSpan	|		|
|	tinyint							|	sbyte		|		|
|	multilinestring					|	Creeper.MySql.Types.MySqlMultiLineString	|	框架支持WKT空间数据格式	|
|	multipolygon					|	Creeper.MySql.Types.MySqlMultiPolygon		|	框架支持WKT空间数据格式	|
|	multipoint						|	Creeper.MySql.Types.MySqlMultiPoint			|	框架支持WKT空间数据格式	|
|	point							|	Creeper.MySql.Types.MySqlPoint				|	框架支持WKT空间数据格式	|
|	polygon							|	Creeper.MySql.Types.MySqlPolygon			|	框架支持WKT空间数据格式	|
|	linestring						|	Creeper.MySql.Types.MySqlLineString			|	框架支持WKT空间数据格式	|
|	geometry						|	Creeper.MySql.Types.MySqlGeometry			|	框架支持WKT空间数据格式	|
|	geometrycollection				|	Creeper.MySql.Types.MySqlGeometryCollection	|	框架支持WKT空间数据格式	|

## SqlServer
|	SqlServer类型						|	.net类型		|	备注		|
|	:-------------						|	:------------	|	:--------	|
|	bigint								|	long			|		|
|	int									|	int				|		|
|	bit									|	bool			|		|
|	binary/varbinary/image				|	byte[] 			|		|
|	varchar/char/nvarchar/nchar/ntext/text/xml	|	string	|		|
|	date/datetime2/datetime/smalldatetime	|	DateTime	|		|
|	datetimeoffset						|	DateTimeOffset	|		|
|	decimal/money/smallmoney/numeric	|	decimal			|		|
|	float								|	double			|		|
|	real								|	float			|		|
|	smallint							|	short			|		|
|	sql_variant							|	object			|		|
|	time								|	TimeSpan		|		|
|	timestamp							|	byte[]			|	此类型不允许更新	|
|	tinyint								|	byte			|		|
|	uniqueidentifier					|	Guid			|		|
|	geography							|	-				|	此类型尚不支持.NetCore框架	|
|	geometry							|	-				|	此类型尚不支持.NetCore框架	|
|	hierarchyid							|	-				|	暂不支持此类型	|
## SQLite
SQLite数据类型属于亲和类型，因为C#表现形式不一样，所以在原本的基础上新增了一些类型表达。
|	SQLite类型							|	.net类型		|	备注		|
|	:-------------						|	:------------	|	:--------	|
|	integer/int/int4					|	int				|				|
|	integer(2)/int(2)/int2/tinyint/smallint	|	short		|				|
|	bigint/int8/integer(8)				|	long			|				|
|	bool/boolean/int(1)					|	bool			|				|
|	binary/blob							|	byte[] 			|				|
|	varchar/text						|	string			|				|
|	decimal/numeric						|	decimal			|				|
|	float								|	float			|				|
|	double/real							|	double			|				|
|	datetime							|	DateTime		|				|
|	char(36)							|	Guid			|	char(36)自动转化为Guid类型	|
|	time								|	TimeSpan		|				|
## Oracle
|	Oracle类型							|	.net类型		|	备注		|
|	:-------------						|	:------------	|	:--------	|
|	VARCHAR2/NVARCHAR2/NCHAR/CHAR/CLOB/NCLOB	|	string	|		|
|	BFILE								|	byte[]		|	只支持查询出文件流	|
|	BINARY_DOUBLE						|	double		|		|
|	BINARY_FLOAT						|	float		|		|
|	BLOB/RAW							|	byte[]		|		|
|	CHAR(36)							|	Guid		|	此类型框架转换成Guid	|
|	DATE								|	DateTime	|		|
|	TIMESTAMP							|	DateTime	|		|
|	TIMESTAMP WITH LOCAL TIME ZONE		|	DateTime	|		|
|	TIMESTAMP WITH TIME ZONE			|	DateTime	|		|
|	FLOAT(63)							|	float		|		|
|	FLOAT(126)							|	double		|		|
|	INTERVAL DAY TO SECOND				|	TimeSpan	|		|
|	INTERVAL YEAR TO MONTH				|	int			|		|
|	LONG								|	string		|	只支持插入/更新	|
|	LONG RAW							|	string		|	只支持插入/更新	|
|	UROWID/ROWID						|	string		|		|
|	NUMBER(1)							|	bool		|		|
|	NUMBER(4)							|	short		|		|
|	NUMBER(9)							|	int			|		|
|	NUMBER(19)							|	long		|		|
|	NUMBER(,)							|	decimal		|		|
## Access
|	Access类型			|	.net类型		|	备注		|
|	:-------------		|	:------------	|	:--------	|
|	文本				|	string			|		|
|	数字-长整型			|	int				|	长整型是int类型	|
|	数字-整型			|	short			|	整型是short类型	|
|	数字-字节			|	byte			|		|
|	数字-小数			|	decimal			|		|
|	数字-双精度			|	double			|		|
|	数字-单精度			|	float			|		|
|	数字-同步复制ID		|	Guid			|		|
|	自动编号-长整型		|	int				|		|
|	自动编号-同步复制ID	|	Guid			|		|
|	货币				|	decimal			|		|
|	OLE对象				|	byte[]			|		|
|	日期/时间			|	DateTime		|		|
|	是/否				|	bool			|		|
|	附件				|	string			|	只支持查询附件名称	|
|	超链接				|	string			|		|
|	计算				|	-				|	只读类型	|

## 解析
> 1. CLI工具数据库枚举类型统一生成到`Model/_Enums.cs`
> 2. CLI工具数据库复合类型统一生成到`Model/_Composites.cs`