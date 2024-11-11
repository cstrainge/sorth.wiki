
# Script Phases and Code Generation

## The Phases of a Script's Lifetime

A script has two phases.  The first phase is compilation, the second is execution.  During compilation the script text is tokenized then all found words are compiled to byte-code.  If a word is marked as `immediate` it is executed directly when it is found during the compilation phase instead of in the execution phase.

It is this property that allows Forth words to interact with the script's token list and dynamically change how the bytecode is compiled.  Thus allowing much of the syntax of the language to be defined within the language itself.  In fact the built-in byte-code compiler written in C++ only knows how to generate two byte-code instructions, `push_constant_value` and `execute`.  Everything else is defined in the standard library as defined in `std.f` and it's includes.

There are a variety of predefined words that execute at compile time.  For example words like `[if]` will be evaluated at compile time and only the code in the taken branch is compiled.  For example from the standard library:

```
[defined?] user.env@
[if]
    [is-windows?]
    [if]
        [include] std/win_user.f
    [else]
        [include] std/user.f
    [then]
[then]
```

This code checks to see if the word user.env@ is defined, then it checks the operating system that the script is running on and includes the appropriate source file.

There are two versions of the `include` statement, `include` and `[include]`.  With the latter executing at compile time, and the first executes at run time.  When using `[include]` the source file to include is given as the next word in the token stream.

When you use `include` the file to include is given as a string on the data stack.  So it looks like:

```
"file/to/include.f" include
```

Instead of :

```
[include] file/to/include.f
```

This is used to allow scripts to compute an include path at runtime and dynamically load code.  For example the 'fancier' version of the REPL includes the user config at runtime to better be able to control exactly when to load/run that code.  This also allows the REPL to detect the existence of a user config file before even trying to `include` it.


## Declaring Immediate Mode Words.

To declare a word as immediate one adds the immediate flag to it's definition:

```
: my_word immediate
    <code body>
;
```

Now when the compiler encounters this word in the source code it knows to execute that word immediately instead of compiling a call to that word for later.

When running inside of this context you have access to special words like `word` or bytecode generation instructions.

`word` gives you the next word in the source code input stream.  The byte-code generation instructions directly output code to the code generator.

The code generator works as a stack, with each block of code intended on either being merged down into the lower block or turned into it's own word.

One common idiom used by the standard library is to generate code locally in a block with text labels for all the jump targets.  Once the word has finished generating it's code all jumps are resolved and the block merged back into it's parent block.

As always you can refer to the [Standard Library](https://github.com/cstrainge/sorth/blob/main/std.f) to see how these words are used in practice.


## The Example of `if`

For example, the base word `if` is defined in `std.f` as:

```
: if immediate
    unique_str variable! else_label
    unique_str variable! end_label

    code.new_block

    else_label @ op.jump_if_zero
    "else" 1 code.compile_until_words
    drop

    end_label @ op.jump

    else_label @ op.jump_target

    "then" 1 code.compile_until_words
    drop

    end_label @ op.jump_target

    code.resolve_jumps
    code.merge_stack_block
;
```

We start off by defining 2 strings for jump labels `else_label` and `end_label` using the word `unique_str` which generates unique strings.

The word `code.new_block` creates a new temporary block of byte-code on the code generation stack.

The next line `else_label @ op.jump_if_zero` generates an optional jump instruction that will land the `PC` on the label `else_label`.

The next two lines do something interesting:

```
"else" 1 code.compile_until_words
drop
```

The word `code.compile_until_words` takes a list of boundary words and a word count and will compile the incoming token stream until one of the specified words is found.  Once one of the words is found, it is pushed onto the data stack.  If the end of the token stream is reached before an expected word is found, an exception is thrown.  Because in this instance we're only looking for 1 word, `else` we can safely drop it off of the stack.

At this point we know that the body of the if clause has been compiled and we have hit the else clause.  So we generate another jump instruction for the case the if statement was evaluated to true we need to skip the else clause:

```
end_label @ op.jump
```

In this case it is an unconditional jump.

Now we need to compile the body of the else clause.  We start off with the target of the first jump.  All jumps are expected to land on a `jump_target` instruction, which we generate next with the `else_label` we previously defined.

```
else_label @ op.jump_target
```

To compile the user code for the else body we again break out the word `code.compile_until_words` again.  This time looking for the final then statement:

```
"then" 1 code.compile_until_words
drop
```

Now we can generate the final jump target instruction for the final end label.

```
end_label @ op.jump_target
```

The final two statements of this word perform the final clean up.

```
code.resolve_jumps
code.merge_stack_block
```

First we resolve all jump labels to the numeric jumps that the interpreter expects.  Then we merge this wip block of code into the upper block in the stack.

### Bringing it all Together

Now, lets use this version of the if statement.  Define a new word:

```
: testing
    if
       "True." .cr
    else
       "False." .cr
    then
;
```

If we use the word `show_bytecode` on the word `testing` we should get something like the following generated byte-code:

```
     0  jump_if_zero         4
     1  push_constant_value  "True."
     2  execute              .cr, (271)
     3  jump                 7
     4  jump_target
     5  push_constant_value  "False."
     6  execute              .cr, (271)
     7  jump_target
```

> [!note]
> When jumps are resolved the label is removed from the jump target instruction.  Before jumps are resolved the bytecode would look something like:
> ```
>     0  jump_if_zero         "unique-str-0005"
>     1  push_constant_value  "True."
>     2  execute              .cr, (271)
>     3  jump                 "unique-str-0006"
>     4  jump_target          "unique-str-0005"
>     5  push_constant_value  "False."
>     6  execute              .cr, (271)
>     7  jump_target          "unique-str-0006"
>```

In the version of the word `if` we examined the `else` clause is not optional.  This is because at this point of the language definition we do not have an `if` construct to optionally compile the `else` if it isn't present.  So what the standard library does is bootstrap the `if` by first defining a simple version of the `if` statement that we examined.  Then it immediately redefines the `if` statement using the first version of the if in order to have optional code paths.

We'll leave examining the second version of the `if` statement as an exercise for the reader.  Note the there are no comments in std.f until we define them later with the word `(` because we need to have loops in order to properly implement it.


## Byte-Code words

These words directly write the named instruction to the outgoing byte-code stream.  These words will only work properly during the script's compile phase and should only ever be called from `immediate` words.  The virtual machine has a fairly limited op-code set.

| Argument   | Word                     | Description                                                                 |
|------------|--------------------------|-----------------------------------------------------------------------------|
| name       | `op.def_variable`        | Define and allocate a user variable.                                        |
| name       | `op.def_constant`        | Define and allocate a user constant.                                        |
|            | `op.read_variable`       | Read from a variable index on the stack.                                    |
|            | `op.write_variable`      | Write to a variable index found on the stack.                               |
| word/index | `op.execute`             | Execute a word index or the word named by a string.                         |
| value      | `op.push_constant_value` | Push a value onto the stack.                                                |
| label      | `op.mark_loop_exit`      | Mark where a loop exit is in the byte-code.                                 |
|            | `op.unmark_loop_exit`    | Leave the current loop and unmark the exit for it.                          |
| label      | `op.mark_catch`          | Mark a location of a catch block in the byte-code.                          |
|            | `op.unmark_catch`        | Clear a marked catch block.                                                 |
|            | `op.mark_context`        | Mark a new variable/word context in the interpreter.                        |
|            | `op.release_context`     | Free all variables and words in the current context then drop that context. |
| label      | `op.jump`                | Jump to a given label.                                                      |
| label      | `op.jump_if_zero`        | Jump to a given label only if the top of the stack is false.                |
| label      | `op.jump_if_not_zero`    | Jump to a given label only if the top of the stack is true.                 |
|            | `op.jump_loop_start`     | Jump to the beginning of a marked loop.                                     |
|            | `op.jump_loop_exit`      | Jump to the end of a marked loop.                                           |
| label      | `op.jump_target`         | Mark the target of a regular jump.                                          |


## Higher level code generation

The following words manage code at a higher level than the single instruction.  Again these words are expected to be run at the script's compile time as opposed to it's runtime.  That is, they should be only run from `immediate` words.

| Word                       | Description                                                                                |
|----------------------------|--------------------------------------------------------------------------------------------|
| `code.new_block`           | Create a new code block on the generation stack.                                           |
| `code.merge_stack_block`   | Merge the top code block into it's parent.                                                 |
| `code.pop_stack_block`     | Pop a block from the code stack to the data stack.                                         |
| `code.push_stack_block`    | Pop a block from the data stack and push it onto the code stack.                           |
| `code.stack_block_size`    | How many instructions does the top code block hold?                                        |
| `code.resolve_jumps`       | Take the top of stack block and resolve all jumps.                                         |
| `code.compile_until_words` | Compile the token steam until one of the specified words is found.                         |
| `code.insert_at_front`     | Pass a `true` or `false`.  If true, insert instructions at the beginning of the tos block. |
| `code.execute_source`      | Take the given string and execute it as source code.  For example it's used in the REPL.   |
