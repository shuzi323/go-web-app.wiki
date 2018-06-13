用time计时的方法： 
``` go 
now := time.Now() 
... 
fmt.Println(time.Since(now)) 
```