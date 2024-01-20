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
typeof(var a = 1)   # "void"
```
- `wait(secs)` stops execution for a determined ammount of time
- `time()` returns the ammount of time since the unix epoch
- `open_file()` opens a file as a string
- `min(num1,num2)` returns the minimum of the two numbers
- `max(num1,num2)` returns the maximum of the two numbers
- `pow(val,power)` returns the number elevated to a certain power ie: `val ^ power`
- `tan(val)` returns the tangent of a number
- `sin(val)` returns the sine of a number
- `cos(val)` returns the cosine of a number
- `import_var(path,val)` opens the file and returns the specified variable