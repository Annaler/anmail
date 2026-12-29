# anmail

A thin wrapper around [himalaya](https://github.com/pimalaya/himalaya).

**Version**: v0.3.5 (2026-12-29)

## What it is

anmail is a thin wrapper around himalaya that aims to fill the gaps in `himalaya`'s interaction.

It doesn't implement IMAP/SMTP, nor does it manage authentication or passwords.

All receiving, sending, authentication, and synchronization are handled by `himalaya`.

anmail doesn't keep its own account list either — accounts are read straight
from himalaya's config. The only thing anmail remembers is which tag you
last picked with `anmail use`. (stored as local state, see below).

## Why

`himalaya`'s `message compose` doesn't auto open an editor,
and `message send` requires the `stdin` to be a complete MIME message.

Composing mail directly with `himalaya` means either assembling headers
in the terminal, or relying on a Vim/Neovim plugin — and
the plugin will hang when it calls `sudo` from a child process without a TTY.

`anmail` decouples these two steps:

1. The editor runs in the foreground of the terminal

2. ~~After you save & quit, the same shell process pipes the content to `himalaya`.~~
   (chaneged now for supporting attachment)

2. After you save & quit, anmail calls `himalaya message compose .., --send`
   with `--body-file` (plus your subject, attachments, and flags), letting
   himalaya build the MIME message and send it.

Now sudo has a TTY and the editor stays interactive — each does its job.

This is where anmail starts. I can use `himalaya` in my own way now.

## Requirements

- [himalaya](https://github.com/pimalaya/himalaya) — **IMAP/SMTP must be configured**
  - `--no-save` passthrough needs himalaya **2.2.1+**
- An `VISUAL` [defaults to `$EDITOR` (defaults to `nvim`)]
- bash **3.2+**

ps: `VISUAL`/`EDITOR` must be a single executable path.
Values with arguments (e.g. `code --wait`) are not supported.
If you really want, may tryna write a wrapper script?

(Vim fam — `vim`, `nvim`, `gvim`, `mvim`
 automatically get `-c 'set ft=mail'`.)

## Install

Put `anmail` in `$PATH` (e.g. `~/.local/bin/`), and yep,
don't forget that you should `chmod +x` the guy:

```bash
git clone https://github.com/Annaler/anmail && cd anmail
cp anmail ~/.local/bin/anmail
chmod +x ~/.local/bin/anmail
```

Or... u can use soft link, belike:

```bash
git clone https://github.com/Annaler/anmail && cd anmail
chmod +x anmail
ln -sv "$(pwd)/anmail" ~/.local/bin/ama
#Use any name u like here           ^^^
```

By the way, just by `git pull`, u can update the script.

## Configuration

Accounts come from himalaya. anmail reads
`$XDG_CONFIG_HOME/himalaya/config.toml`
(or `~/,config/himalaya/config.toml if unset)

It picks up the `<tag>`, `email` (or `from`) and `display-name` (or `from=name`)
from every `[accounts.<tag>]` section:

```toml
[accounts.me]
email = "you@example.com"
display-name = "Your Name"
```

The tag is what u pass to -t / --tag, and it must match what's in
himalaya's config — because it is himalaya's config. anmail never
writes that file.

Check what it sees with `anmail show`.

## Usage

`anmail <command> --help` for the details.

```bash
anmail send <To> [Subject] [options]
```
Write the body in your editor (default); the header comes from your command.
And `himalaya` "send them home".

The account is picked in this order: `-t`/`--tag`, then what
anmail use stored, then himalaya's own default.

```bash
anmail list [options]...
```
Passes the command straight through to `himalaya envelope list`.
Simple as this — ashit.

```bash
anmail read <ID> [options]
```
Just like the previous one, but `himalaya message read`.

```bash
anmail show
```
List accounts as anmail sees them (tag + From), with * marking the
currently selected one.

```bash
anmail use
anmail use <tag>
```
Show the account you're using,
or switch to account `<tag>`.

ps: `anmail` use stores a tag in
`${XDG_STATE_HOME:-~/.local/state}/anmail/current`.

It doesn't touch himalaya's config — so himalaya's own default still
applies when nothing is selected.

## Roadmap

- [x] `send <To> [Subject]` — compose and send a mail
- [x] `list` — just pass "words" to himalaya (1st working ver.)
- [x] `read <ID>` — same as the previous one
- [x] `show` — list account from `himalaya` config
- [x] `use [account]` — switch account to use (local state only)
- [x] read accounts from himalaya's config (drop `accounts.config`)
- [ ] `reply <ID>` — 考虑加入自动对原文保留
- [ ] ...

## Versioning

- `0.x.y` — `x` increments on new features, `y` on fixes & optimizations.
- `1.0.0` — if it is, it's the almost complete primary realization of basic features.
ps: before `v1.0.0` is released, breaking changes may occur
    even if there are not major version updates.
