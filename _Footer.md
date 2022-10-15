go 基本命令

go mod tidy -- 引入依赖

go mod edit -replace example.com/greetings=../greetings -- 引用本地目录替换依赖模块

go支持返回多个结果

map创建
messages := make(map[string]string)

go test方法在要测试的类目录下创建同名+_test.go测试类
go test -v 显示执行方法列表