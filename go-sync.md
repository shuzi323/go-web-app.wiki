sync.waitGroup的用法： 
``` go 
var waitGroup sync.WaitGroup
waitGroup.Add(3)
go func() {
	...
        '''
	waitGroup.Done()
}() 
... 
waitGroup.wait()