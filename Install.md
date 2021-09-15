## Application
Creeper基于netstandard2.1开发，支持netstandard2.1+/.Net Core3.x+以及更高版本的应用程序。
## Install
按照使用的数据库种类安装相应的包。建议使用[.Net Core CLI](DB-First)开始。
``` sh
dotnet add package Creeper.PostgreSql
```
## Database Version Support
|	Database Type	|	Version						|	Nuget Package		|
|	:-------------	|	:------------				|	:--------	|
|	PostgreSQL		|	PostgreSQL 9.5+				|	[![Creeper.PostgreSql](https://img.shields.io/nuget/v/Creeper.PostgreSql.svg?label=Creeper.PostgreSql&logo=nuget)](https://www.nuget.org/packages/Creeper.PostgreSql)	|
|	MySQL			|	MySQL 5.7+					|	[![Creeper.MySql](https://img.shields.io/nuget/v/Creeper.MySql.svg?label=Creeper.MySql&logo=nuget)](https://www.nuget.org/packages/Creeper.MySql)	|
|	SQLServer		|	Microsoft SQL Server 2005+	|	[![Creeper.SqlServer](https://img.shields.io/nuget/v/Creeper.SqlServer.svg?label=Creeper.SqlServer&logo=nuget)](https://www.nuget.org/packages/Creeper.SqlServer)	|
|	Access			|	Microsoft Access 2007+		|	[![Creeper.Access](https://img.shields.io/nuget/v/Creeper.Access.svg?label=Creeper.Access&logo=nuget)](https://www.nuget.org/packages/Creeper.Access)	|
|	SQLite			|	SQLite3+					|	[![Creeper.Sqlite](https://img.shields.io/nuget/v/Creeper.Sqlite.svg?label=Creeper.Sqlite&logo=nuget)](https://www.nuget.org/packages/Creeper.Sqlite)	|
|	Oracle			|	Oracle 12c+					|	[![Creeper.Oracle](https://img.shields.io/nuget/v/Creeper.Oracle.svg?label=Creeper.Oracle&logo=nuget)](https://www.nuget.org/packages/Creeper.Oracle)	|
> [CLR Types Support](CLR-Types)