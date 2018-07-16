## `nil channel`  
``` go  
var c chan int  
```  
`nil channel != close(channel)`，此时的c是`nil channel`，不可以从c中取出数据，  
但一个close(channel)可以读数据，值为零值，0 或 "" 等。  
``` go  
func main() {
	c := make(chan int, 5)
	go hello(c)
	for i := range c {        //这里的用法好，推荐使用。另一种用法是 for i, ok := <-c; ok; i, ok = <-c  不推荐使用
		fmt.Println(i)
	}
	fmt.Println(<-c)
}  

func hello(c chan<- int) {
	for i := 0; i < 20; i++ {
		c <- i
	}
	close(c)
}
```