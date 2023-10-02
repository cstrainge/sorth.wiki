
# Extended I/O Words

Strange Forth included a set of standard words that facilitate reading and writing files, and also IPC connections.

Right now we are limited to client socket connections, however more forms of IPC will be added in the future.


## Available words

| Word                   | Description                                                           |
|------------------------|-----------------------------------------------------------------------|
| `file.open`            | Open an existing file.                                                |
| `file.create`          | Create a new file.                                                    |
| `file.close`           | Close an open file handle.                                            |
| `socket.connect`       | Connect to a named socket on Unix, or a named pipe on Windows.        |
| `file.size@`           | Read the size of the open file, if it is a file object.               |
| `file.exists?`         | Does the given file actually exist?                                   |
| `file.is_open?`        | Does the given file handle represent an open file?                    |
| `file.is_eof?`         | Is the file pointer at the end of the file?                           |
| `file.char`            | Read a single character from the file handle.                         |
| `file.string`          | Read a string of n characters from the file handle.                   |
| `file.!`               | Write a value or byte-buffer to the file handle.                      |
| `file.line@`           | Read a string from the file up until a new-line is found.             |
| `file.line!`           | Write a string to the file without a trailing 0, but with a new-line. |

| Constants              | Description                                 |
|------------------------|---------------------------------------------|
| `file.r/o`             | Open the file for reading only.             |
| `file.w/o`             | Open the file for writing only.             |
| `file.r/w`             | Open the file for both reading and writing. |


## Detailed descriptions


## Examples
