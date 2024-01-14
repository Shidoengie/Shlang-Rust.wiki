- `.char_at(index)` returns a character from a specified index returning `null` if the index is out of bounds
```swift
"abc".char_at(1); # "b"
"a".char_at(9); # null
```
- `.substr(start,length)` returns a slice of the string that starts at the start index and towards a length, returning null if either value is invalid
```swift
"hello world".substr(0,4); # "hello"
"a".substr(1,4); # null
```
- `.parse_num()` parses a number from a value returning null if the number is invalid
```swift
"1_000.1".parse_num(); # 1000.1
"abc".parse_num() # null
```
- `.len()` returns the length of a string
- `.remove(what)` removes either a charater at a index or a string and returns the changed string
```swift
var a = "foobar";
a.remove(1); #fobar
a.remove("bar"); #foo
```
- `.replace(target,with)` replaces a specified pattern with another string and returns the changed string
```swift
var a = "foobar";
a.replace("bar","buzz"); # foobuzz
```