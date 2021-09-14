# 注意事项

## Lamda表达式
此处需要遵循一个约定，`a => a.Id`与后面的`a => a.Stu_no`中的`a`会随SQL语句一同输出，所有框架使用的lambda表达式中[`ParameterExpression`](https://docs.microsoft.com/en-us/dotnet/api/system.linq.expressions.parameterexpression?view=net-5.0)会跟随语句输出，用于数据库表的别名。
``` C#
string stuNo = _context.Select<PeopleModel>().Where(a => a.Id == 1).FirstOrDefault(a => a.Stu_no);
//output:
SELECT a."stu_no" FROM "public"."people" WHERE a."id" = 1
```

> 查询语句输出都附带别名，泛型主表默认别名是`a`。关联查询别名使用者可自定义
