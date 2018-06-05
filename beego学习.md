# beego学习
## beego.go
### initBeforeHTTPRun函数
* AddAPPStartHook 添加初始化钩子函数  
  1. strings.HasPrefix(ext,".")  是否已.作为前缀
  2. sync.Once.Do() 函数只会执行一次  
```
var once sync.Once
for i:=0;i<3;i++{
     once.Do(a)  //只会打印一次1，因为只会执行一次
}
func a (){
    fmt.Print(1)
}
```

  
