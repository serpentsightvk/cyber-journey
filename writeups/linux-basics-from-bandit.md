# Linux basics from OverTheWire Bandit (early levels)

Concept notes only. No passwords and no level walkthroughs.

## 1. Connecting over SSH

```
ssh <user>@<host> -p <port>
```

- SSH opens an encrypted terminal session on a remote machine.
- `-p` sets the port when the server doesn't use the default (22).
- Linux shows nothing while you type a password, not even dots. A "frozen" cursor is normal.
- `-4` forces IPv4 and can fix hangs. `-o ServerAliveInterval=30` stops a connection from stalling.

## 2. Looking around: `pwd`, `ls`, `cd`

| Command | What it does |
|---|---|
| `pwd` | Prints the directory you are in |
| `ls` | Lists files |
| `ls -l` | Long format: permissions, owner, size, date |
| `ls -a` | Includes hidden files (names that start with a dot) |
| `ls -la` | Both of the above |
| `ls -R` | Lists folders recursively, which shows the directory structure |
| `cd <dir>` | Moves into a directory (`cd ..` up, `cd ~` home, `cd -` previous) |

**Why it works:** a leading dot only hides a file from a plain `ls`. It's still an ordinary file, and `ls -a` reveals it.

## 3. Reading files: `cat`

- `cat <file>` prints the contents of a file.
- With no filename, `cat` reads standard input (your keyboard). That's why `cat -` seems to hang.

## 4. Filenames that confuse the shell

- **Names that start with a dash.** Commands treat arguments starting with `-` as options. Writing `./-name` gives a path instead, so it can't be read as an option.
- **A file named `-`.** A lone `-` means "standard input" to `cat`. `cat -- -` does not fix this, because `--` only ends options. Use `./-`.
- **Names with spaces.** The shell splits words on spaces. Protect the name with quotes (`cat "my file"`), a backslash before each space (`my\ file`), or let Tab complete it.

## 5. Finding out what a file is: `file`

- `file <name>` identifies a file by its content (ASCII text, data, executable), not by its extension.
- `file ./*` checks every file in the current directory at once. The shell expands `*` into the list of names, and `./` keeps dash-named files safe.
- Run it before `cat`: printing a binary file fills your terminal with garbage. If that happens, type `reset`.

## 6. Searching and sizes: `find` and `du`

- `find` searches by criteria such as name, size, type or date. Examples: `find . -name "*.txt"`, `find . -type f`, `find . -size 1033c`.
- `du` shows disk usage: `du -h <file>` for one file, `du -sh <folder>` for a whole folder.
- `find` does not show a directory's structure. Use `ls -R` for that.

## 7. Habits worth keeping

- Write one line per command: what it does and why it worked.
- Use `man <command>` and `<command> --help` before searching online.
- Keep credentials outside any Git repo. Never commit them.

## 8. Self-check (answer from memory, then verify in the terminal)

1. How do you show hidden files, and why can a file be hidden at all?
2. Why does `cat -` appear to hang, and what reads the real file?
3. Give two ways to read a file with spaces in its name.
4. What does `file ./*` do, and why is it safer than `cat ./*`?
5. What is the difference between `ls -R` and `find`?
