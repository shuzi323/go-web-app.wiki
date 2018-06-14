## Benchmark
编写压力测试的格式： 
* 文件名必须以`_test.go`结尾 
* 压力测试用例必须遵守如下格式： 
`func BenchmarkXXX(b *testing.B) { ... }` 
XXX必须是数字或大写字母开头 
* 压力测试中， 在循环体内使用`testing.B.N`，以使测试可以正常运行 
* `go test -benchmem -bench=".*"` 执行全部压力测试用例 
 
测试结果如： 
`Benchmark400fibo2-4   	 5000000    304 ns/op    0 B/op    0 allocs/op` 
## Test 
执行特定文件的单元测试： 
`go test XXX.go XXX_test.go -v`
