### 在 TrMenu 中使用 FastScript
> 要求 TrMenu V3 - beta13 以上

在 TrMenu 的可支持脚本变量的区域使用:

`{<FastScript 的 expansion 名称>: 内容}`

例如:

`{nashorn: 1+1}` - 用 JavaScript 的方式解析(TrMenu 自带js, 因此显得无意义)
`{groovy: 1+2}` - 用 Groovy 的方式解析
`{scala: 1+2}` - 用 Scala 的方式解析
