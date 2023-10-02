
# Exceptions

Strange Forth has a very simple exception mechanism.  The exception itself is thrown as a string.  For example if we try to pop a value off of an empty stack, a "Stack underflow" exception is thrown.

If you try that in the repl you'll get an output like the following.


```
>> .s
ok

>> drop

<repl>:1:1: Error: Stack underflow.

Call stack:

    src/builtin_words.cpp:2360:1 -- drop
    <repl>:1:1 -- <repl>
    src/builtin_words.cpp:2023:1 -- code.execute_source
    std/repl.f:344:13 -- repl


>>
```

it is possible to catch exceptions from within Forth code.  The syntax of a `try`/`catch` is as follows:

```
try
    <user-code>
catch
    <handler-code>
endcatch
```

Note that the exception string is placed onto the stack prior to the `catch` block being executed.  So if you wish to print the exception you can use something like `.cr`.

```
>> try drop catch "Exception Caught!" .cr .cr endcatch
Exception Caught!
<repl>:1:5: Error: Stack underflow.

Call stack:

    src/builtin_words.cpp:2360:1 -- drop
    <repl>:1:5 -- <repl>
    src/builtin_words.cpp:2023:1 -- code.execute_source
    std/repl.f:344:13 -- repl

ok

>>
```
