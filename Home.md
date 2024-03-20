## Hello World

As with any programming language, let's start with a simple hello world example. Create `hello_world.pb` with the following text inside:

```
print "Hello, World!"
```

Then to compile and run the program, use `cpbpl` and `pbpl` respectively.
```sh
cpbpl hello_world.pb
pbpl hello_world.nut  # Notice the change in file extension.
```

After compiling, the file extension changes from `.pb` to `.nut`. The `.nut` file is the compiled bytecode format for the Peanut Butter Virtual Machine, similar to how a `.class` file works in Java.


## Comments
To write a comment, use parentheses.
```
(This is a comment)
(This is another comment)
print "Hello, World!"  (This prints out "Hello, World!")
```


## Variables
To declare a variable, use the `let` keyword.
```
let a be 5.  (This assigns 5 to the variable 'a')
```
In declarations, you use `let` and `be` to create the variable and a period to finish off a statement. If you want to reassign a variable, use `set` and `to`.
```
set a to 7. (Changes a's value to 7)
```


## Data Types
There are three different data types in Peanut Butter: `String`, `Boolean`, and `Integer`. (Floating point numbers are overrated anyways, right?)

```
let string be "Hello". (Can also use single quotes as in 'Hello')
let integer be 123.
let boolean be true.  (Or false) 
```