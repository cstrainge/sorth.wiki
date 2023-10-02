
# Extended Terminal Words

These words allow greater access to the terminal the script is running within.


## Available words

| Word                   | Description                                                             |
|------------------------|-------------------------------------------------------------------------|
| `term.raw_mode`        | Switch the terminal from 'cooked' to 'raw' mode and back.               |
| `term.size@`           | The size of the current terminal in lines and columns.                  |
| `term.key`             | Read a key press from the terminal.                                     |
| `term.expect_key`      | Read a key from the terminal and throw an exception if it isn't what's expected. |
| `term.flush`           | Flush out the terminal's buffers.                                       |
| `term.readline`        | Read a full line of text from the terminal.                             |
| `term.!`               | Write a value as text to the terminal.                                  |
| `term.is_printable?`   | Is the given character printable on the terminal?                       |
| `term.read_num_until`  | Read a numeric value from the terminal until a given character is seen. |
| `term.cursor_position` | Get the cursor's current position.                                      |
| `term.cursor_column`   | Get just the cursor's current column.                                   |
| `term.cursor_left`     | Move the cursor left by n spaces.                                       |
| `term.cursor_right`    | Move the cursor right by n spaces.                                      |
| `term.cursor_save`     | Save the cursor's current position.                                     |
| `term.cursor_restore`  | Restore the cursor to a previously saved position.                      |
| `term.clear_line`      | Clear the line that the cursor is currently on.                         |


## Detailed descriptions


## Examples
