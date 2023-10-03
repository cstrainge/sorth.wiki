
# Immediate Words and Code Generation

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


## Byte-Code words

These words directly write the named instruction to the outgoing byte-code stream.

| Argument   | Word                     | Description                                                  |
|------------|--------------------------|--------------------------------------------------------------|
| name       | `op.def_variable`        | Define and allocate a user variable.                         |
| name       | `op.def_constant`        | Define and allocate a user constant.                         |
|            | `op.read_variable`       | Read from a variable index on the stack.                     |
|            | `op.write_variable`      | Write to a variable index found on the stack.                |
| word/index | `op.execute`             | Execute a word index or the word named by a string.          |
| value      | `op.push_constant_value` | Push a value onto the stack.                                 |
| label      | `op.mark_loop_exit`      | Mark where a loop exit is in the byte-code.                  |
|            | `op.unmark_loop_exit`    | Leave the current loop and unmark the exit for it.           |
| label      | `op.mark_catch`          | Mark a location of a catch block in the byte-code.           |
|            | `op.unmark_catch`        | Clear a marked catch block.                                  |
| label      | `op.jump`                | Jump to a given label.                                       |
| label      | `op.jump_if_zero`        | Jump to a given label only if the top of the stack is false. |
| label      | `op.jump_if_not_zero`    | Jump to a given label only if the top of the stack is true.  |
|            | `op.jump_loop_start`     | Jump to the beginning of a marked loop.                      |
|            | `op.jump_loop_exit`      | Jump to the end of a marked loop.                            |
| label      | `op.jump_target`         | Mark the target of a regular jump.                           |


## Higher level code generation

| Word                       | Description                                                        |
|----------------------------|--------------------------------------------------------------------|
| `code.new_block`           | Create a new code block on the generation stack.                   |
| `code.merge_stack_block`   | Merge the top code block into it's parent.                         |
| `code.pop_stack_block`     | Pop a block from the code stack to the data stack.                 |
| `code.push_stack_block`    | Pop a block from the data stack and push it onto the code stack.   |
| `code.stack_block_size`    | How many instructions does the tos block hold?                     |
| `code.resolve_jumps`       | Take the tos block and resolve all jumps.                          |
| `code.compile_until_words` | Compile the token steam until one of the specified words is found. |
| `code.insert_at_front`     | If true, insert instructions at the beginning of the tos block.    |
| `code.execute_source`      | Take a string and execute it as source code.                       |
