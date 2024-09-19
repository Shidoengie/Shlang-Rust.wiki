
## Expressions and implicit returns

In Shlang everything is a expression as such theres a way of returning from a block.

Implicit returns work by returning the last statement in a block and only if that last statement doesnt have a semicolon

```swift
var foo = do {
    1;
    2;
    3 //results in 3
};//foo now has 3 
```

```swift
var foo = do {
    1
    2
    3;
};
//foo is now null as no value was returned 
```

Implicit returns can be used in variable assignment and binary ops

```swift
print("hi" + if true {"a"} else {"b"})
```

## Void expressions / Statements

In Shlang when something should not be used in an expression like declaring a variable it will return `void`, void cannot be used in essentially any context where a value of an expression is required, as such there exists no keyword to declare `void`.

Void cannot be returned or used as value to assign to a variable.

The following expressions will result in an error:

```swift
var a = var b = 10;

var c = a = 10;

var d = struct Foo{};

var e = func bar(){};

func fizz(){
    return var f = 10;
}
```

All declarations and assignments will return void.
## Comments

Coments are lines of code that are used for documentation, and are completly ignored.

- Single line comments

```py
# weeee
```

or

```swift
// weeee
```

- Mutiline line comments

```swift
/* 
weeee
*/
```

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

Numbers can also be seperated with `_` for clarity

```swift
1_000_000
0.000_000_1
```

## Strings

Strings are a way of representing text

Strings are made by putting quotes arround what you want to say like so:

```swift
"heyo!"
```

Strings in shlang can also be made using single quotes like this:

```js
'hello!'
```

And they can also span multiple lines:

```rust
"
hello
world!
"
```

And each character can be indexed

```swift
var foo = "abcdefg"[2];
// >: c 
```

*Note: direct index is only safe for ASCII strings but is O(1) to get a unicode scalar use the `.char_at(index)` method*

```swift
var a = "ãbçéfg"[2];
// ERROR!: Index out of bounds

var a = "ãbçéfg".char_at(2);
// >: ç
```

## Booleans

Booleans can be either `true` or `false`, booleans are used to build complex logic.

### Boolean logic

In shlang you can use `and`,`or`,`not` or `&&`,`||`,`!` for boolean algebra.

- `and` will return the value to its right if the left value is `true`
- `or` will return the value to its right if the left value is `false` if the left value is `true` itll return true

```swift
(true and false) or (true && false) and (not true) || (!true)
```

## Null

Null is a way of representing a non existent value.
You can use the null coaleascing operator `??` to return the right hand value if the left hand is null

```swift
var a = null;
var b = a ?? 20;
```

## Do expressions

Do blocks are expressions that evaluate a codeblock.

```swift
var num = do {
    var inserted = input();
    str_to_num(inserted)
};
```

## Functions and closures

### Functions


Functions are a way of storing units of code that perform something given some data and give some data back

You can define a function by giving a name after `func`

```swift
func foo(bar){
    ...
}
```


Functions are called by giving parameters after parentheses like so `foo()`

Functions can also be annonymous

```swift
var foo = func (bar){
    ...
};
```

If you dont return anything just like a block the value of the call will be `null`

If a function is declared on the top scope of the program then it will be able to be hoisted/called before declaration

```swift
if __name == "main"{
    main()
}
func main(){
    ...
}
```

*Note: This is an example of the main function pattern*

### Return

The `return` keyword is used to return values from functions.

```swift
func foo() {
    return 1;
}
```

Appon a return all other code will be ignored

### Closures

Normally functions are *dynamically* scoped meaning undesired behavior like this can happen

```swift
var a = 10;

func test() {
    println(a);
}
test(); // prints 10
func main(){
    var a = 20;
    test(); // prints 20 
}
main()
```

And to fix it you can use closures.
```swift
var a = 10;

func test() {
    println(a);
}
test(); // prints 10
func main(){
    var a = 20;
    test(); // prints 10
}
main()
```

Closures capture their scope and instead of accessing the current call scope it will access the captured scope.

Closures are declared like so `$(args){...}` or like so `$(args) ...`

```swift
var a = $(inc) {
    return PI*inc;
};

var double = $(num) num * 2;
```

Closures work by copying the captured scope and then storing a reference to that so you could build a incrementor with just closures

```swift
func counter(){
    var tally = 0;
    return $() {
        tally += 1;
        tally
    }
}
var inc = counter();
func main(){
    println(
        inc(),
        inc(),
        inc()
    ); // Prints: 1 2 3

}
main();
```

However 2 different closures in the same scope will not share the same reference to that scope instead each will have its own copy

```swift
func next() {
    var d = 0;
    
    var a = $() {
        d += 1;
        return d;
    }

    var b = $() {
        d += 1;
        return d;
    }

    return [a, b]
}

func main(){
    var pair = next();
    var a = pair[0];
    var b = pair[1];
    println(a(), b()); //prints 1 1
}

main()
```


When returning functions or declaring a function outside of the top scope it will get turned into a closure

```swift

func a(){
    func c(){
        ...
    }   //becomes closure
}

func b(){
    return a; //becomes closure
}

```

## Lists

Lists are a collection of values surrounded by brackets and seperate with commas

```swift
var a = [1,2,4]
```

## If expressions

Ifs are expressions which their block will only be evaluated if a condition is true.

Since if is an expression you can use it in assignment/declaration, turning it into a sort of ternary expression 

```swift
var inp = input();
var stuff = if inp == "hey" {"heyo!"} else {":("};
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
else {
    ":("
};
```

## Loops

Loops are expressions that will continually evaluate a block
there are 3 types of loops, `while` loops, infinite loops with `loop` and `for` loops

### Break and Continue

`break` and `continue` allow to control the flow of execution of a loop

- `break` stops the loop
- `continue` continues to the next iteration of the loop ignoring all other code
    *Note: using returns or implicit returns will have the same effect as break*

### While

This loop will run while a condition is true.

```swift
var a = 0;
while a < 10 {
    a += 1;
    print(a);
}
```

### Loop

This loop will run forever.

```rs
loop {
    print("hi");
}
```

### For

For loops work by iterating each item over a list

```swift
for i in ["a","b","v"]{
    print(i); // Prints: abv 
}
```

you can also use the `range()` function for a loop with a range of iterations

```swift
for i in range(10){
    print(i); 
    print(" "); // Prints: 0 1 2 3 4 5 6 7 8 9
}

for i in range(10,20){
    print(i); 
    print(" "); // Prints: 10 11 12 13 14 15 16 17 18 19
}
for i in range(10,20,2){
    print(i); 
    print(" "); // Prints: 10 12 14 16 18
}
```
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

Note: The first argument of a struct method will always be the reference to that struct, it is recomended to name it `self`

To construct the struct ie: making a new instance of that struct you use the `new` keyword

```swift
var new_foo = new foo{msg:1};
```

Note modifying the instance with `.` will not modify its definiton

```swift
foo.msg = "hey";
var new_foo = new foo{};
// msg is stil null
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

You can make annonymous struct using `{field:value}` or `struct {}`

```swift
var anon1 = {
    a:10;
}
var anon2 = struct{
    var a = 10;
};
```
