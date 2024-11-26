# The Stack, Values, and the Terminal


## The Forth Stack

Forth is what's called, a stack based language.  Almost everything you do interacts with the language's data stack somehow.

When you type the value `1024` into the repl, for example

```
>> 1024
ok

>>
```

What happened there is that you pushed the value 1024 onto the stack.  You can view the contents of the stack at any time by entering `.s` into the repl.

```
>> 1024
ok

>> .s
1024
ok

>>
```

If you just simply want to get rid of a value from the top of the stack, you enter the word `drop`.

```
>> 1024
ok

>> .s
1024
ok

>> drop
ok

>> .s
ok

>>
```


### Base types

The basic types known to the interpreter are

| Name      | Description                                                                                                                            |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------|
| `none`    | Representation of a 'nothing' value.  If a variable is left unassigned, this is the default value.                                     |
| `bool`    | Standard boolean, can be only `true` or `false`.                                                                                       |
| `integer` | A 64-bit signed integer value.                                                                                                         |
| `float`   | A 64-bit floating point value.                                                                                                         |
| `string`  | A bit of text surrounded by quotes: "Hello world." is a string.  There are two kinds of string literal.  Explained in a later section. |


## Types

Strange Forth is an untyped language.  You do not enter these type-names into your source code.  The constant words `true` and `false` will push those boolean values onto the stack.  While entering the literal `2048` will push an integer onto the stack.

If you were instead to enter `20.48` then a floating point value will be pushed instead.

### Strings

There are two types of string literal.  A simple string using double quotes, `"`, as in, `"This is a string"`.

```
>> "This is a string" .cr
This is a string
ok
```

There is also a multi-line string, delimited by `"*` and `*"`.  Whitespace is treated specially inside of multi-line strings.  All whitespace from `"*` until the first text is stripped.  And following lines, preceding whitespace is also striped up until the first column of found text.  The following literal:

```
"*
    This is some text.

       This is some indented text.

    This is some more text.
    Plus another line!
*"
```

If printed to the console would be displayed as follows with all leading whitespace removed while preserving linefeeds.

```
This is some text.

   This is some indented text.

This is some more text.
Plus another line!
```


## Interacting with the stack

To review, you can push values onto the stack by entering a literal value into your source code.  You can also discard values using the word `drop`.

Popping values back off of the stack is a bit less direct.  This is done through words.  Every word can interact with the stack and it's description will include it's stack signature.  That is what the word expects to be on the stack before it's called, and what it will in turn leave behind on the stack after it has finished executing.

### Performing simple math and other operations

So for example, basic math operation words:

* `+` -- Add
* `-` -- Subtract
* `*` -- Multiply
* `/` -- Divide
* `%` -- Modulus

All these words take the top two values from the stack perform their operation and push the result back onto the stack when complete.

For example to adding the value -6 to 10:

```
>> 10 -6 +
ok

>> .s
4
ok

>>
```

So far what we have done is print the whole stack on the screen.  But what if you are only interested in a specific result?  There are specific words for this situation.  Dot, or `.` and dot cr, or `.cr`  By typing a lone dot you pop the top value off of the stack and print it with a space.

```
>> 10 -6 + .
4 ok

>>
```

Notice how the `ok` confirmation appeared on the same line as the answer?  To give the result a little more space you can use `.cr`

```
>> 10 -6 + .cr
4
ok

>>
```

There are other "printing" words available to you, for example `.hex` and `.hcr` will take the top value from the stack and print it as a hexadecimal value.

```
>> 4096 .hcr
1000
ok

>>
```

Or `.sp` which will print out a number of spaces.  So for example to print out the text "Testing" with and indent:

```
>> 4 .sp "Test" .cr
    Test
ok

>>
```

The word `.sp` takes the value 4 from the top of the stack and prints 4 spaces.  The string `"Test"` is then pushed onto the stack while `.cr` pops it back off and prints it with a carriage return finishing off the line.


## Words are the key

In Strange Forth everything is a literal that gets pushed onto the stack or a word that can manipulates the stack to achieve it's desired functionality.  Some words exist only for their side-effects.  That is they may change the interpreter state without touching the stack.


### Stack words

There are a handful of words that exist only to modify the stack.

| Word   | Description                                                            |
|--------|------------------------------------------------------------------------|
| `dup`  | Take the top value and duplicate it and push both back onto the stack. |
| `drop` | Discard the top value from the stack.                                  |
| `swap` | Take the top two values from the stack, swap them and push them back.  |
| `over` | Take the top two values and push the second over and under the first.  |
| `rot`  | Rotate the top 3 values on the stack.                                  |


#### Examples


##### `dup` -- Take the top value and duplicate it and push both back onto the stack.
```
>> 1 .s
1
ok

>> dup .s
1
1
ok
```


##### `drop` -- Discard the top value from the stack.
```
>> 1 .s
1
ok

>> drop .s
ok
```


##### `swap` -- Take the top two values from the stack, swap them and push them back.
```
>> 1 2 .s
2
1
ok

>> swap .s
1
2
ok
```


##### `over` -- Take the top two values and push the second over and under the first.

```
>> 1 2 .s
2
1
ok

>> over .s
2
1
2
ok
```


##### `rot` -- Rotate the top 3 values on the stack.

```
>> 1 2 3 .s
3
2
1
ok

>> rot .s
2
1
3
ok

>> rot .s
1
3
2
ok

>> rot .s
3
2
1
ok
```
