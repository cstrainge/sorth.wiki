
# Conditionals Loops and Case Statements

Strange Forth has a few built in control structures.  They are very similar to the corresponding structures found in other languages.  However they can differ in subtile ways.

For example, the body of the if statement blocks are not enclosing scopes.  What this means is that variables declared within the body of an if or other similar statement is not confined to that block of code and in fact, "leaks out" to the code after that block.

If you declare a variable within the body of a loop, that variable is redeclared once for every time that loop executes.  Thus leaving a 'dead' version of that variable in it's wake.  What this means is that every time the variable declaration is encountered a new variable slot is allocated leaving the previous slot inaccessible.

What this can mean is that this can lead to "variable leak" where a long running loop in top level code can leave a wake of hundreds or even thousands of leaked variables in it's wake.


## Ifs

Like most languages Forth has an if statement.  However, the test is performed before the if as opposed to part of the if found in many languages.

The structure of Strange Forth's ifs:

```
<test>
if
    <user-code>
else
    <user-code>
then
```

With the else clause being optional.  Note however there is no `else if` built into the language so nested ifs tend to look like:

```
<test>
if
    <user-code>
else
    <second-test>
    if
        <user-code>
    else
        <user-code>
    then
then
```

Using an if at the repl we can try this:

```
>> true if "Hello world." else "Goodbye all." then .cr
Hello world.
ok

>> false if "Hello world." else "Goodbye all." then .cr
Goodbye all.
ok

>>
```


## Loops

There are two forms of loop built into Strange Forth.  `begin`/`until` and `begin`/`while`/`repeat`.

* `begin`/`until` executes until it's test evaluates to true.  This loop only runs while it's test is false.  Once true the loop exits.
* `begin`/`while`/`repeat` executes only while it's test evaluates to true.  Once true the loop exits.

The structure of the too loops are as follows:

```
begin
    <user-code>

    <test>   ( The test is executed after the user code. )
until
```

```
begin
    <test>  ( The test is executed before the user code. )
while
    <user-code>
repeat
```

So, here's a quick example of the two forms of loop in action in the repl:

```
>> 5 begin "Looping until:" . -- dup .cr dup 0<= until drop
Looping until: 4
Looping until: 3
Looping until: 2
Looping until: 1
Looping until: 0
ok

>> 5 begin -- dup 0>= while "Looping while:" . dup .cr repeat drop
Looping while: 4
Looping while: 3
Looping while: 2
Looping while: 1
Looping while: 0
ok

>>
```

The way both of these loops work is to place an index on the stack.  Decrement that index.  Duplicate the index and burn up one copy in performing the test leaving a boolean value on the stack.  The loop test is run and the decision is made whether or not to keep looping.


## Case statements

The structure of a case statement is very similar to that of C's, you provide an example value and each test block will compare their value with the sample.  If there is a match that block is executed.  Otherwise the other blocks are tested.  If no match is found, the default block is executed.

```
<value>

case
    <test-value> of
        <user-code>
        endof

    <test-value> of
        <user-code>
        endof
    ...

    <default-user-code>
endcase
```

So, using a case in the repl:

```
>> 1 case 1 of "Hello world." endof 2 of "Goodbye all." endof "Something else!" endcase .cr
Hello world.
ok

>> 2 case 1 of "Hello world." endof 2 of "Goodbye all." endof "Something else!" endcase .cr
Goodbye all.
ok

>> 10 case 1 of "Hello world." endof 2 of "Goodbye all." endof "Something else!" endcase .cr
Something else!
ok

>>
```
