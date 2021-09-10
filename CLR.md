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
|	json/jsonb						|	JToken						|				|
|	date/timetz/timestamp/timestamptz |	DateTime					|				|
|	interval/time					|	TimeSpan					|				|
|	bool							|	bool						|				|
|	bytea							|	byte[]						|				|
|	lseg							|	NpgsqlLSeg					|				|
|	box								|	NpgsqlBox					|				|
|	line							|	NpgsqlLine					|				|
|	point							|	NpgsqlPoint					|				|
|	polygon							|	NpgsqlPolygon				|				|
|	box								|	Npgsqlbox					|				|
|	circle							|	NpgsqlCircle				|				|
|	geometry						|	PostgisGeometry				|				|
|	hstore							|	Dictionary<string, string>	|				|
|	macaddr							|	PhysicalAddress				|				|
|	xml								|	XmlDocument					|				|
|	inet							|	IPAddress					|				|
|	cidr							|	(IPAddress, int)			|				|
|	bit/varbit						|	BitArray					|	bit(1)DataReader返回值为bool类型，框架会转成BitArray类型，流类型建议使用bytea		|
|	[enum type]						|	-							|	自定义枚举类型\(使用CLI生成目录是Model/\_Enums.cs文件\)| 
|	[array type]					|	\[\]\(多维\[,,\]\)			|	支持多维数组	| 
|	[composite type]				|	struct对象					|	支持复合类型\(使用CLI生成目录是Model/\_Enums.cs文件\)	| 

## MySql