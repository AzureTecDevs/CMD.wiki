# Setup your file
To make a ZX program, goto `/user/[username]` and make your file there. Example: `/user/azure/hello.zx`
# Programming
ZX programs are variable-based. This means `echo##hello world!` would be 
```
var##text##hello world!
echo##text
```
## Commands
`var##[name]##[val]` : set `[name]` to `[val]`  
`input##[var]` : set `[var]` to user's input  
`wait##[var]` : wait for `[var]` seconds  
`sys##[var]` : run Linux command `[val]`  
`exit` : Show `Press [ENTER] to quit` prompt (Use to keep app open)
## Examples
### hello.zx:
```
# hello world program
# vars
var##txt##Hello World
var##wt##1
var##in##Nothing
# code
echo##txt
wait##wt
input##in##Text: 
echo##in
exit
```
Output:  
![Commands](https://github.com/AzureTecDevs/CMD/blob/main/zx.png)