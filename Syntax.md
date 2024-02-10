Shlang has a expression based syntax therefore evrerything is an expression

The interpreter will at first look for a `main` function if it finds it it will execute it

## Variables
Variables are a way of storing values in named containers, can be declared using `var`, as shlang is dynamic it doesnt have type annotation.
```swift
var a = 1;
# or
var a;
```
By default a variable will have `null`
## Numbers
In shlang all numbers are floats, meaning that all numbers can have decimal points
```swift
9.0
9
104.32
```

## Strings
Strings are a way of representing text
```swift
"heyo!"
"hey hey 
hey!"
```
## Booleans
Booleans can be either `true` or `false`, booleans are used to build complex logic.
### Boolean logic
In shlang you can use `and`,`or`,`not` or `&`,`|`,`!` for boolean algebra.

```swift
(true and false) or (true & false) and (not true) | (!true)
```
## Nothing
Shlang has 2 types of nothing `void` and `null`, `null` can be assigned to variables while `void` cant.
## Structs
Structs are user definable data types
```swift
struct foo {
    var msg;
    func hello(self){
        println(self.msg);
    }
}
```
Each struct field can be accessed using `.`
```swift
foo.msg = "hello world!";
foo.hello();
```
Note: The first argument of a struct will always be the reference to that struct, it is recomended to name it `self`

To construct the struct ie: making a new instance of that struct you use the `new` keyword
```swift
var new_foo = new foo{msg:1};
```
Note modifying the instance with `.` will not modify its definiton
```swift
foo.msg = "hey";
var new_foo = new foo{};
# msg is stil null
```
To construct a struct inside of itself you pass in `Self` in the struct name
```swift
struct foo {
    func hello(self){
        println(hi);
    }
    func make(self,_msg){
        return new Self{msg:_msg};
    }
}
```
## Comments
Coments are lines of code that are used for documentation, and are completly ignored.
- Single line comments
```py
# weeee
```
- Mutiline line comments
```
#* 
weeee
*#
```
### Compound Assignment
In shlang there many ways to assign a variable the most common being `a = 1;`, but there exist shorthands to further facilitate these tasks.
- `+=` assigns the added value of the variable and the value of the expression.
- `-=` assigns the subtracted value of the variable and value of the expression.
- `*=` assigns the multiplies value of the variable and value of the expression.
- `/=` assigns the divided value of the variable and value of the expression.
## Blocks
A block is a list of expression that are envolved by `{}`
```swift
do{
#this expression contains a block
}
```
## Functions

Shlang has first class functions, meaning you can treat them as any other value.
Creating a function object can be done with `func`.
```swift
var foo = func(bar){
    return bar;
};
foo();
```
On functions the return value will be implicitely `null` if nothing is returned

Defining functions can be done by giving a name to `func`
```swift
func foo(bar){
    return bar;
}
foo();
```

## Results and returns
### Return
`return` is used to return values from functions.
```swift
func foo() {
    return 1;
}
```
appon a return all other code will be ignored
### Implicit returns/results
Results work by returning the last statement in a block and only if that last statement doesnt have a semicolon
```swift
var foo = do {
    1;
    2;
    3 # results in 3
};# foo now has 3 
```
```swift
var foo = do {
    1
    2
    3;
};
# foo is now null as no value was returned 
```
results can be used in variable assignment and binary ops
```swift
print("hi"+if true {"a"} else {"b"})
```
## If expressions
Ifs are expressions which their block will only be evaluated if a condition is true.
as if is an expression you can use it in assignment/declaration, turning it into a sort of ternary statement
```swift
var inp = input();
var stuff = if inp == "hey"{"heyo!"} else {":("};
```
you can chain ifs with `else if`
```swift
var inp = input();
var stuff = if inp == "hey"{
    "heyo!"
} 
else if inp == "ahoy"{
    "arggggggg"
}
else{
    ":("
};
```
```

## Do expressions
Do blocks are expressions with blocks that immidately execute, think of like this a `if true`
```swift
var num = do {
    var inserted = input();
    str_to_num(inserted)
};
```
## Loops
Loops are expressions that will continually evaluate a block
there are 2 types of loops, `while` loops and `loop`
### Break and Continue

`break` and `continue` allow to control the flow of execution of a loop
- `break` stops the loop
- `continue` continues to the next evaluation of the block ignoring all other code

Note using results or returns will have the same effect as break
### Loop
This loop will run indefinitely. 
```rs
loop {
    print("hi");
}
```
### While
This loop will run while a condition is true.
```swift
var a = 0;
while a < 10 {
    a += 1;
    print(a);
}
```