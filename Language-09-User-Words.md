
# Extended Terminal Words

These words allow scripts to query the user's environment and adapt itself to the computer it is running on.


## Available words


### All platforms

| Word                   | Description                                      |
|------------------------|--------------------------------------------------|
| `user.env@`            | Read a user's environment variable.              |
| `user.home`            | Get the user's current home path.                |
| `user.name`            | Get the current user's name.                     |

| Constant               | Description                                      |
|------------------------|--------------------------------------------------|
| `user.os`              | Currently one of MacOS, Linux, or Windows.       |
| `user.path_sep`        | The path separator on the current platform.


### Unix only

| Word                   | Description                                      |
|------------------------|--------------------------------------------------|
| `user.shell`           | The name of the user's default shell.            |
| `user.term`            | The name of the terminal we are running under.   |


## Detailed descriptions


## Examples
