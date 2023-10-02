
# Variables and Constants


Outside of the stack there are two main ways to store values for later use.  Variables and constants.  Variables support both reading and writing and constants are simply read only.


## Variables in Forth

Variables when declared are allocated a slot in a specific variable space.  Each variable is assigned it's own unique index.  So when you write to a variable, you are writing a value to an allocated slot in "variable space."  You do not need to use these indices directly and are in fact are accessed through the variable's name.


### The two forms of a variable declaration

Declaring a variable is done by using the word `variable` and giving the new variable a name.


```
variable my_var
```

This gives us a new variable and a word to refer to it, `my_var`.  The variable is given a default value of `0` and is ready to access.

However you can also supply your own default value for example:

```
1024 variable! my_var
```

Gives you a variable, again called, `my_var` with an initial value of `1024`.  Notice we use a different keyword, `variable!` that is, `variable` with a `!`.


### `@` and `!`

To actually read and write from the variable you need to use the read and write words.  `@` and `!` respectively.

Now, given a variable my_var let's print out it's value:

```
>> 1024 variable! my_var
ok

>> my_var @ .cr
1024
ok

>>
```

In the above example multiple things are happening.  First we declare `my_var` and give it a value of `1024` like in the previous section.  Secondly, in the line `my_var @ .cr` we do a few things.

* `my_var` -- push the index of the variable `my_var` onto the stack.
* `@` -- pop the variable index off of the stack and get the value from that index and push the value of the variable onto the stack.
* `.cr` -- pop the value from the top of the stack and print it with a carrage return.

Writing to a variable is done with the write word, `!`.  So, to write the value `2048` to `my_var` we:

```
>> 2048 my_var !
ok

>> my_var @ .cr
2048
ok

>>
```

When writing to the variable we:

* `2048` -- Push the new value onto the stack.
* `my_var` -- Push the index of the variable onto the stack.
* `!` -- Pop the variable index, and then the value and write that value to the variable.  The write doesn't leave anything extra on the stack when it's done.


## Defining a constant.

Constants are a lot like variables.  Except that you always supply a default value and accessing them is much more direct.

For example:

```
>> 4096 constant my_constant
ok

>>
```

Declares a new constant, `my_constant` with the value `4096`.  If we want to read the constant value back, we do not need the word `@`.  Instead we just ask directly:

```
>> 4096 constant my_constant
ok

>> my_constant .cr
4096
ok

>>
```

So, in this case

* `my_constant` -- Directly pushes the value of the constant onto the stack.
* `.cr` -- Reads that value and prints it out.

Keep in mind, there is no way to write a value to a constant once it is created.
