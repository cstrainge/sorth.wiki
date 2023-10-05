
# Defining your own Words


## In Forth everything is a word

Things that are keywords in other languages are simply words in Forth.  There are not really built in words...  That is words that are recognized by the compiler.  There __are__ two kinds of words, but the difference between them in Forth is __when__ the word is executed.

Regular words execute after compiling is all said and done, however immediate words are run during the compilation phase.  This gives immediate words a chance to change what source code the compiler actually sees.  The word `if` is an example of an immediate word.  It examines the source code and creates the conditional code that allows for the branching `if` requires.  For the curious the implementation of the word if can be found in [std.f](https://github.com/cstrainge/sorth/blob/main/std.f)  Note that `if` is actually defined twice there.  In the first case the `else` isn't optional because there is't an `if` defined in the language, the second definition uses the first to make a version of if where the `else` clause is optional.

More will be said about immediate words in their own chapter.

What we'll cover here is the creation of regular words.


## So, what is a regular word?

As mentioned, a regular word is executed after the script has been compiled.  So there is no chance for a regular word to examine the token stream.  We have been using regular words throughout this text.  For example, `.cr` is a regular word and is also defined in the standard library.  There is nothing special about the standard library of words except that it is a script that gets loaded automatically every time the interpreter is run.


## The actual definition

To define a new word we start with the colon character, `:`, and give a name to that new word.  You can then give the word some flags to indicate anything special about the word and then supply the code that actually forms the body of that word.  At the end of the definition you close it off by using the semi-colon, `;`.

So for example, let's define the word `do-nothing`.  As implied by the name, the word doesn't actually do anything.  It's definition would look something like this:

```
>> : do-nothing ;
ok

>>
```

To run the word you simply give it's name like all the other words we've used so far:

```
>> : do-nothing ;
ok

>> do-nothing
ok

>>
```

But that's not super interesting.  Let's define and use word that prints something, the famous Hello world example.

```
>> : hello "Hello world." .cr ;
ok

>> hello
Hello world.
ok

>>
```

Now that's a start.  But words can be much more interesting than that.  Words can expect parameters to be present on the stack before they are executed.  They can also promise to leave a value or values behind on the stack after they are executed.  This is the word's stack signature.

In typical Forth there is no formal way to describe a words stack signature.  But what is usually done in source code is that a helper comment is left after the word's name that shows it's usage.  The convention is to give the values in the order that they are pushed, separated by a double hyphen, `--` to distinguish pre and post conditions.  So for example our hello word doesn't take any stack parameters and leaves nothing behind.  So it's definition in a forth script could look like:

```
: hello  ( -- )
    "Hello world." .cr
;
```

Because it's in a script and not at the repl we could break up the definition over multiple lines.

Lets write a word that takes two values and multiplies them then divides the result by a third value, the equivalent of (a * b) / c

```
: mul-div ( a b c -- result )

    rot    ( First rotate the stack so that 'c' is on the bottom. )
    *      ( Multiply the top two values. )
    swap   ( Swap the top two values so that we have result / c. )
    /      ( Perform the division and leave the result on the stack. )
;
```

So if we were to define our `mul-div` inside of the repl and call it with the values, `1.0`, `2.0`, and `3.0` it could look like this:

```
>> : mul-div rot * swap / ;
ok

>> 1.0 2.0 3.0 mul-div .cr
0.666667
ok

>>
```

You could also write the original `mul-div` into a file, say `mul-div.f` and load your definition into the repl by using include:

```
>> "mul-div.f" include
ok

>>
```

There is a special word, `show_word` that will display what the interpreter knows about the word.  If you were to invoke it for mul-div you would see something like the following.

```
>> show_word mul-div
Word, 353 -> mul-div
Defined at: mul-div.f:2:3.
     0  execute              111 -> rot
     1  execute              90 -> *
     2  execute              109 -> swap
     3  execute              91 -> /
ok

>>
```

`show_word` will even display the byte code of a word if it is a script defined word.  And once our word is loaded we can execute it as normal.

```
>> "mul-div.f" include
ok

>> 1.0 2.0 3.0 mul-div .cr
0.666667
ok

>>
```

You can put any Forth code into the body of a word.  Like our earlier hello `if` example, you can put the following into a file called `hello-if.f`:

```
: hello  ( bool -- )

    if
        "Hello world."
    else
        "Goodbye all."
    then

    .cr
;
```

Here we've declared that it takes a boolean value on the stack and leaves nothing behind.  As usual we execute it by calling it's name.

```
>> "hello-if.f" include
ok

>> true hello
Hello world.
ok

>> false hello
Goodbye all.
ok

>>
```

When writing scripts you can define as many words as you want.  Words can also contain variables and constants.  And like most languages, those variables only exist inside of the word.

So, using variables, we can capture the incoming stack parameters and rewrite our mul-div like the following:

```
: mul-div ( a b c -- result )
    variable! c
    variable! b
    variable! a

    variable result

    a @  b @  *  result !       ( Multiply the values and store in result. )

    result @  c @  /  result !  ( Read the result and store the divide back. )


    result @  ( Leave the result on the stack for the caller. )
;
```

Notice how we use `variable!` to pop the top value of the stack and store it into a new variable.  Also notice that we do this in reverse order to how it looks in the signature.  That's because the stack is last in and first out.  The signature is written to show the parameters in the order of how they were pushed.

That is one of the most important things to remember when programming in Forth.  You pop values out of the stack in reverse order to how they were pushed in.  First in, last out.
