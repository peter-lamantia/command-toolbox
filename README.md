# command-toolbox
A list of commands I find useful in various scenarios

## tmux
- `Ctrl+B %`: split panes vertically, side by side
- `Ctrl+B "`: split panes horizontally, one above the other
- `Ctrl+B o`: flip between panes
- `Ctrl+B+o`: swap panes

https://opensource.com/sites/default/files/gated-content/osdc_cheatsheet-tmux-2021.6.25.pdf

## socat
https://www.redhat.com/en/blog/getting-started-socat

## venv
To make a venv: 
```shell
python3 -m venv <path/to/venv>
```

Typically I just do this, in a project root dir:
```shell
python3 -m venv .venv
```

## gitignore
Use this to generate: https://gitignore.io

## cat
Use `cat -v` to show non-printing characters.

## od 
Super useful for printing raw binary files or seeing *exactly* what the contents of a file are.

## uv
Good for managing python packages.

## httpie
Easy http calls. [Examples here](https://httpie.io/docs/cli/examples).

## postgres
Spin up an **ephemeral** local database with host auth:
```shell
docker run --rm -d --name my-postgres -e POSTGRES_HOST_AUTH_METHOD=trust -p 5432:5432 postgres:17
```

To connect:
```shell
psql -h localhost -p 5432 -U postgres
```

The connection string is `postgresql://postgres@localhost:5432/postgres`, or `postgresql://postgres@host.docker.internal:5432/postgres`.

## HTTP serve local dir

In the directory you want to serve files from:
```shell
python3 -m http.server 8080
```

## SSH keys

```shell
ssh-keygen -t rsa -b 4096 -C "email@example.com"
```

## Password generation
```shell
LC_ALL=C tr -dc 'A-Za-z0-9' < /dev/urandom | head -c 16; echo
```
Change 16 to the desired number of chars.

If you have openssl installed:
```
openssl rand -hex 32
```

## Pipe to clipboard
- macOS: `cat filename.txt | pbcopy`
- Linux/X11: `cat file | xclip -selection clipboard`
- Linux/Wayland: `cat file | wl-copy`

