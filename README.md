# Java Mini Projects

Small Java console apps I built to practice the fundamentals. They go from a basic calculator to a login system that registers users and saves them to a file.

## Projects

| Folder | What it does | What it practices |
|--------|--------------|-------------------|
| `calculator` | Adds, subtracts, multiplies and divides two numbers | Input, conditionals |
| `calculator-menu` | Calculator with a menu that runs until you exit | Loops, `switch` |
| `guess-number-game` | Guess a number between 1 and 100 with hints | Loops, `Random` |
| `number-guess-with-attempts` | The same game written with a `do-while` loop | `do-while`, counters |
| `password-checker` | Checks that a password has at least 8 characters | Strings |
| `login-system-basic` | Login with one fixed user (messages in Spanish) | String comparison |
| `login-system-attempts` | Login that locks after 3 failed attempts | Control flow |
| `login-system-file` | Login that reads the users from a file | Reading files |
| `login-register-system` | Register and log in, with users saved to a file | Methods, reading and writing files |

## Run a project

You need Java 11 or later. From the root of the repository:

```
java login-register-system/AuthSystem.java
```

Change the path to run any other project.

`login-system-file` reads its users from `data/users.txt`, with one `username,password` per line. The easiest way to create that file is to register a user with `login-register-system` first.

## Known limits

These are learning projects. The login systems store passwords as plain text, which a real application must never do. The next step is to save a salted hash instead.
