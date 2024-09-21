## Console I/O

### `println(values...)`

- Takes in n arguments and logs them to the console with a space on each argument, and flushes with a newline

```swift
println("hey","ho");
println("ahoy");
/* Output:
hey ho
ahoy
*/
```

### `print(values...)`

- Takes in n arguments and logs them to the console with a space on each argument, and doesnt print a newline

```swift
print("hey","ho");
print("ahoy");
/* Output:
hey hoahoy
*/
```

### `input(prompt?)`

- Optionally takes in a prompt and retrieves user input as a string

```swift
var a = input("insert something:");
// Output: insert something:
var b = input();
// Input: 2
println(b);
// Output: 2
```

### `print_err(error:any)`

- Prints a message to stderr
- If the message is a error object, then, it will print its message

```swift
print_err("foo")
//Output: ERROR! foo
print_err(error("bar"))
//Output: ERROR! foo
```

## Panics and error handling

### `error(msg:str)-> Error`

- Creates a new Error object

### `panic(msg:any)`

- Halts execution and displays a message.

### `assert(a:any,b:any)`

- Checks if `a` is equal to `b` if it isnt it will panic

### `assert_type(a:any,b:any)`

- Checks if `a` has the same type as `b` if it doesnt it will panic

### `try(a:any)-> any`

- Returns the evaluated value if it isnt a Error object if it is it will panic

## Value conversion

### `parse_num(val:str)-> num|Error`

- Parses numbers from strings
- If the format is invalid it will return an error

```swift
var num = parse_num("10"); //Num is now 10
var num2 = parse_num("abc") //Num 2 now holds the error value
print_err(num2);
/*
 ERROR! Invalid float format
*/ 
```

### `to_str(val:any)-> str`

- Converts a value to a string

### `typeof(val:any)-> str`

- Returns the type of a value as a string

```swift
struct Foo{}
typeof(1)           # "num"
typeof(true)        # "bool"
typeof("s")         # "str"
typeof(1)           # "num"
typeof(null)        # "null"
typeof(println)     # "func"
typeof(@())         # "closure"
typeof(Foo)         # "Foo"
typeof([])          # "list"
typeof({a:1})       # "struct"
```

## Math

### `min(a:num,b:num)-> num`

- Returns the lowest value of a and b

### `max(a:num,b:num)-> num`

- Returns the heighest of a and b

### `floor(a:num)`

### `pow(val:num,power:num)-> num`

- Returns the number elevated to a certain power ie: `val ^ power`

### `tan(a:num)-> num`

- Returns the tangent of a number

### `sin(a:num)-> num`

- Returns the sine of a number

### `cos(a:num)-> num`

- Returns the cosine of a number

### `log(a:num,b:num)-> num`

- Returns the logarithm of a with base b

## File handling

### `open_file(path:str)-> str|Error` 

- Opens a file as a string

### `open_dir(path:str)-> list[str]|Error`

- Opens all files in a directory

### `delete_dir(path:str)-> null|Error`

- Deletes a directory

### `delete_file(path:str)-> null|Error`

- Deletes a file

### `write_file(path:str,contents:str)-> null|Error`

- Writes to a given file and creates a new one if it doesnt exist

### `create_file(path:str)-> null|Error`

- Creates a file

### `paths_in_dir(path:str)-> list[str]|Error`

- Gets all file paths in a directory

## Time

### `wait(secs:num)`

- Stops execution for a determined ammount of time

### `time()-> num`

- Returns the ammount of time since the unix epoch

## Source Handling

### `eval(src:str)-> any|Error`

- Evaluates a string and returns its evaluated value

### `import(path:str,panics = true)-> null|Error`

- Opens the file path and imports everything
- If the file is not or if the file contains errors it will panic

```swift
// === a.shl ===

a = v = 10 //clearly not valid

// === b.shl ===
import("a.shl"); // panics
```

- you can specify it to not panic

### `del(var:str,panics = true)->null|Error`

- Deletes a variable if it exists

- If it doesnt it will panic unless said otherwise

TO DOCUMENT:

- capture_env()
- rand_num()
- stringify()
- range()
- clone()