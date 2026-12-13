---
title: Shells
---

# Shells
## sh - bourne shell
The bourne shell (`sh`) is the OG shell. On most of todays systems, it is not present anymore and just a symlink to another shell (`dash` for Debian/Ubuntu or mostly `bash`).

Today it's more seen as a **standard** than an implementation, meaning something like

> When `#!/bin/sh` is specified, only use POSIX features.

## bash - bourne again shell
Bash is the standard shell on most Linux distributions. Its commonly used for scripting for compatibility reasons, since its default for most linux systems. There are less comfortability features in bash than in zsh.

## zsh - z shell
Zsh has more interactive / comfort features than bash. It is better for daily use because of its features.
- Better tab-completion
- Spelling-correction
- Better glob-patterns

It is default on macOS since 2019 and commonly used with `Oh my Zsh` for themes and plugins. 



---

# Interactive vs. Login Shell

## Interactive Shell
An interactive shell is basically a shell, where you can type something in. In an interactive shell, `.bashrc` gets loaded. An interactive shell can be called with `bash`or `bash -i`.

## Login Shell

A login shell is startet, when logging in to the system (with SSH for example). A login shell loads `.bash_profile`. It can also be called with `bash -l`.

Often times, `.bashrc` gets called within `.bash_profile`, meaning everything in the `.bashrc` also gets loaded in a login shell.

## The four combinations
### login + interactive
This is the most common case, for example when SSHing into a server with `ssh user@host`. A login is performed and y0u get an interactive shell. 

> Loads `.bash_profile` 

### interactive, but not login
This is the case, when you open a new terminal or type in `bash`in your existing shell. No login is performed, but you get an interactive shell.

> Loads `.bashrc` 

### login, but not interactive
An example for only a login shell is when using `ssh user@host 'command'`. It logs into the system, but there is no interactive shell. 

> Loads `.bashrc` 

### neither login, nor interactive
There is neither a login shell, nor an interactive shell when you execute a script, except you call it explicitly with a login shell for example `bash -l script.sh`.

> Doesn't load anything.
