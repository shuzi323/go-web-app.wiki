## 预备知识  
* 1Byte = 8bit, 1个中文字符需要3个字节  
* utf-8:   
`0XXXXXXX                      0-127, 对应128个ASCII码`  
`110XXXXX 10XXXXXX             128-2047`  
`1110XXXX 10XXXXXX 10XXXXXX    2048-65535`  
* go的字符串可用`==, >, <` 等比较，逐个字节比较。字符串的值不可修改。  
* `rune`和`int32`是等价类型，通用的unicode是`int32`，对应rune

## 取字符串的长度  
只有ASCII字符时很简单，有中文或其他字符时：  
* unicode/utf8包中的： utf8.RuneCountInString()  
* 用循环：  
``` go  
n := 0  
for range str {  
    n++  
}  
```  
* 直接用：`len([]rune(str))`  
令`a := []rune(str)` 可取通过`a[i]`取`str`的字符