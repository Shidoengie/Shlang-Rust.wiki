- `println()` takes in n arguments and logs them to the console with a space on each argument, and flushes with a newline
```swift
println("hey","ho");
println("ahoy");
#*
hey ho
ahoy
*#
```
- `print()` takes in n arguments and logs them to the console with a space on each argument, and doesnt print a newline
```swift
print("hey","ho");
print("ahoy");
# hey hoahoy
```
- `input()` optionally takes in a prompt and retrieves user input as a string
```swift
var a = input("insert 2:");
var b = input();
# hey hoahoy
```
- `parse_num()` parses numbers from strings
- `to_str(val)` converts a value to a string
- `typeof(val)` returns the type of a value as a string
```swift
typeof(1)           # "num"
typeof(true)        # "bool"
typeof("s")         # "str"
typeof(1)           # "num"
typeof(null)        # "null"
typeof(println)     # "func"
typeof(@())         # "closure"
typeof([])          # "struct"
typeof({a:1})       # "struct"
typeof(func a{})    # "void"
```
- `wait(secs)` stops execution for a determined ammount of time
- `time()` returns the ammount of time since the unix epoch
- `open_file() -> str` opens a file as a string
- `min(a,b) -> num` returns the minimum of a and b
- `max(a,b) -> num` returns the maximum of a and b
- `pow(val,power) -> num` returns the number elevated to a certain power ie: `val ^ power`
- `tan(a) -> num` returns the tangent of a number
- `sin(a) -> num` returns the sine of a number
- `cos(a) -> num` returns the cosine of a number
- `log(a:num,b:num) -> num` returns the logarithm of a with base b
- `import(path:string) -> null` opens the file and imports everything