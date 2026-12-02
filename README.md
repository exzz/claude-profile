# cprof

Claude Code profiles: named launch configurations for [Claude Code](https://claude.com/claude-code),
each bundling a working directory, MCP servers, `op run` env files, skills, an extra `CLAUDE.md`
and a pinned auto-memory directory.

A profile is a directory `~/.claude-profiles/<name>/` that holds **symlinks only**, so it is cheap
to create, local to each host, and never contains secrets or copies of your files.

## At a glance

The catalogs a profile links to (MCP configs, env files, skills, memory) can live in a synced
folder (Syncthing, Dropbox, a git repo…), so every machine sees the same ones. Profiles
themselves are per host: create each one on the machine where Claude will run.

| Profile entry | Links to | Effect at launch |
| --- | --- | --- |
| `workdir` | a project directory | Claude starts there (else: the current dir) |
| `CLAUDE.md` | extra instructions | loaded on top of the project's own |
| `memory` | a memory directory | one memory for the profile, whatever the start dir |
| `mcp/<srv>.json` | an MCP config in the catalog | one link = one MCP server |
| `env/<name>.env` | an env file in the catalog | `op run` resolves its `op://` refs for Claude's own shell |
| `.claude/skills/<n>` | a local skill or a fetched git repo | skill available to Claude |

### Daily use

Everything after the profile name goes to `claude` untouched, so `--continue`, `--resume` and
`-p` work as usual.

| Task | Command |
| --- | --- |
| Menu: pick a profile, then run / edit | `cprof` |
| List profiles / show one | `cprof list` · `cprof show monitoring` |
| Start a session | `cprof run monitoring` |
| Resume the last session | `cprof run monitoring --continue` |
| Pick a session to resume | `cprof run monitoring --resume` |
| One-shot question | `cprof run monitoring -p "why is the backup alert firing?"` |
| Show the command without running it | `cprof run -n monitoring` |

**Resume pitfall:** Claude Code stores sessions per start directory. A profile without `workdir`
starts in the current directory, so `--continue` only finds sessions started from that same
directory. Launch it from the same place, or pin one with `cprof dir monitoring <dir>`. Memory is
not affected: it is pinned by `memory`, whatever the start directory.

### Recipe: a web app project

```sh
cprof new webapp --dir ~/src/webapp --mem vault --mcp context7 --mcp playwright --skill global
cprof run webapp
```

- `--dir`: the project; its own `CLAUDE.md` and `.claude/` load as usual.
- `--mem vault`: creates `$CPROF_MEMORY_ROOT/webapp` and pins the profile's memory there.
- Passing any `--mcp`/`--skill` skips the pickers; with none, cprof asks with fzf.

### Recipe: an Ansible repository on a server

```sh
cprof new infra --dir /srv/ansible --mem vault --mcp context7 --skill global --skill infra
cd /srv/ansible && cprof run infra
```

- `cd` first when a tool like mise or direnv sets the environment (virtualenv, vault password
  file…) on entering the directory: Claude inherits the environment of the shell that started it.
- On a headless host, load the 1Password service account token first (see
  [1Password without the desktop app](#1password-without-the-desktop-app-headless-hosts)).

### Editing a profile

Every change creates or removes a link; cprof never deletes a real file. Without `+`/`-`
operations, `mcp`, `env` and `skill` open an fzf picker with the current state preselected.

| Task | Command |
| --- | --- |
| Add / remove MCP servers | `cprof mcp monitoring +grafana -context7` |
| Add / remove env files (`op://` refs) | `cprof env monitoring +alerts` |
| Add / remove skills | `cprof skill monitoring +oncall -global` |
| Skill from a fetched repo | `cprof skill monitoring +owner/repo:name` |
| Fetch a GitHub skills repo and pick | `cprof skill monitoring +gh:owner/repo` |
| Set / show / unset the working dir | `cprof dir monitoring <dir>` · `cprof dir monitoring` · `cprof dir monitoring --unset` |
| Profile instructions | `cprof md monitoring <file>` |
| Pin memory | `cprof mem monitoring vault` |
| Delete a profile (links only) | `cprof rm monitoring` |

### Growing the catalog

1. MCP server: write `$CPROF_MCP_DIR/<name>.json` (`mcpServers` format). Put secrets as `op://`
   refs in `env` and wrap the command in `op run --no-masking --`, so they never sit in the file
   or on a command line. Pin the package version.
2. Env file: `$CPROF_MCP_DIR/<name>.env`, `KEY=op://…` lines only.
3. Skill: `$CPROF_SKILLS_DIR/<name>.md` with `name` and a quoted `description` in its YAML
   frontmatter, or `cprof fetch gh:owner/repo`.
4. Then `cprof mcp|env|skill <profile> +<name>`.

### Troubleshooting

Start with `cprof doctor`: it checks tools, dangling links, skill frontmatter, env files and, on
Linux, the 1Password token.

| Symptom | Cause | Fix |
| --- | --- | --- |
| `1Password token not loaded in the kernel keyring` | reboot or new headless host | load the token into the keyring |
| `no account found for filter` from `op` | `op` started without a token or desktop app | load the token, relaunch through cprof |
| MCP server shows failed in `/mcp` | missing token, package download, or secret not in 1Password | `cprof run -n <p>`, then run its command by hand |
| `dangling … link, skipped` | catalog file renamed or deleted | `cprof mcp\|skill <p> -<name>`, re-add the new one |
| Skill not offered by Claude | no `name`/`description` frontmatter | fix the frontmatter (`cprof doctor` lists it) |
| `--continue` finds no session | started from another directory | launch from the same directory, or set a workdir |

## Requirements

- Python 3.9+ (standard library only)
- [`claude`](https://claude.com/claude-code) (Claude Code CLI)
- [`fzf`](https://github.com/junegunn/fzf) for the interactive menu and pickers
- [`op`](https://developer.1password.com/docs/cli/) (1Password CLI) when a profile uses env files
- `git` for fetching skill repositories

## Install

```sh
git clone <this repo> ~/local/cprof
ln -s ~/local/cprof/cprof ~/.local/bin/cprof   # any directory on your PATH
cprof doctor
```

## Profile layout

```
~/.claude-profiles/<name>/
├── workdir                      -> directory to start Claude in (optional; else the current dir)
├── CLAUDE.md                    -> extra instructions for the profile (optional)
├── memory                       -> auto-memory directory (optional; else one memory per start dir)
├── mcp/<server>.json            -> MCP server config (one link = one enabled server)
├── env/<name>.env               -> env file for `op run` (op:// refs; alphabetical, last wins)
└── .claude/skills/
    ├── <n>/SKILL.md             -> single-file local skill
    └── <n>                      -> skill directory (local, or from a fetched git repo)
```

When launched, cprof runs `claude` from the profile's working directory with:

- `--add-dir <profile>` so the profile's skills and `CLAUDE.md` are picked up
  (`CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1` is set when a `CLAUDE.md` is linked),
- `--mcp-config` with every linked MCP config,
- `--settings '{"autoMemoryDirectory": ...}'` when a memory directory is linked,
- wrapped in `op run --no-masking --env-file ... --` when env files are linked,
- `CPROF_PROFILE=<name>` in the environment.

## Usage

```sh
cprof                               # interactive menu (fzf)
cprof list                          # list profiles
cprof show <profile>                # show a profile's links
cprof new <profile> [--dir D] [--md FILE] [--mem DIR|vault] \
                    [--mcp S]... [--env E]... [--skill N]...
cprof run [-n] <profile> [claude args...]   # launch (-n: print the command only)
cprof rm [-y] <profile>             # delete a profile (links only)

cprof dir  <profile> [path] [--unset]       # working directory
cprof md   <profile> [file] [--unset]       # profile CLAUDE.md
cprof mem  <profile> [dir|vault] [--unset]  # auto-memory directory

cprof mcp   <profile> [+name -name ...]     # MCP servers (no ops: picker)
cprof env   <profile> [+name -name ...]     # env files   (no ops: picker)
cprof skill <profile> [+name +owner/repo:name +gh:owner/repo[/path] -name ...]

cprof skills                        # list available skills (local + fetched)
cprof fetch gh:owner/repo[/path]    # clone a skills repo (or any git URL)
cprof update                        # git pull every fetched skills repo
cprof doctor                        # check tools, dangling links, frontmatter, env files
```

Everything after the profile name in `cprof run` is passed to `claude` untouched, e.g.
`cprof run work --continue`.

### Skill sources

- **Local**: `<SKILLS_DIR>/<n>.md` (single file) or `<SKILLS_DIR>/<n>/SKILL.md` (directory).
- **Fetched**: `cprof fetch gh:owner/repo` (or `https://github.com/owner/repo/tree/<branch>/<path>`,
  or any git URL) shallow-clones into `<REPOS>/owner/repo`; its skills are then addressable as
  `owner/repo:name`, or just `name` when unambiguous.

Skills need `name` and `description` in their YAML frontmatter, otherwise Claude Code skips them;
cprof warns when adding one without it, and `cprof doctor` reports them.

### Env files and secrets

Env files are meant to hold [1Password secret references](https://developer.1password.com/docs/cli/secret-references/)
(`KEY=op://vault/item/field`), resolved by `op run` at launch. `cprof doctor` flags keys that look
like secrets (`TOKEN`, `SECRET`, `PASSW`, `API_KEY`, `CREDENTIAL`) but are not `op://` references,
and keys defined in more than one linked file.

### 1Password without the desktop app (headless hosts)

On a machine with the 1Password desktop app, `op` authenticates through the app. On a remote Linux
host with only the `op` CLI, `op` needs a [service account](https://developer.1password.com/docs/service-accounts/)
token in `OP_SERVICE_ACCOUNT_TOKEN`. cprof reads it from the Linux kernel keyring (user keyring,
key type `user`, description `op_token`), where it can be kept in memory only:

```sh
printf '%s' "$token" | keyctl padd user op_token @u   # needs keyutils
```

When a profile uses `op` (linked env files, or MCP configs whose `command` is `op`) and
`OP_SERVICE_ACCOUNT_TOKEN` is not already set, cprof puts the keyring token in the environment of
the launch, so both `op run` (env files) and the MCP servers Claude starts through `op run` can use it.
A shell wrapper around `op` is not enough: cprof and Claude run the `op` binary directly.
Without `keyctl` (macOS), nothing changes. If the token is not loaded, `cprof run` refuses to start a profile
with env files, warns for `op`-based MCP servers, and `cprof doctor` reports it.

Note: the token is then in Claude's environment, so its shell can use `op` with the service account's
rights. That is not new exposure, since any process of the same user can read the user keyring anyway,
but limit the service account to the vault(s) Claude needs.

## Configuration

Catalog locations can be overridden with environment variables:

| Variable            | Default                                 | Contents                          |
| ------------------- | --------------------------------------- | --------------------------------- |
| `CPROF_HOME`        | `~/.claude-profiles`                    | profiles                          |
| `CPROF_MCP_DIR`     | `~/obsidian/Vault/DotFiles/.config/mcp` | `*.json` MCP configs, `*.env` files |
| `CPROF_SKILLS_DIR`  | `~/obsidian/Vault/Skills`               | local skills                      |
| `CPROF_REPOS`       | `~/.local/share/cprof/repos`            | fetched skill repositories        |
| `CPROF_MEMORY_ROOT` | `~/obsidian/Vault/Memory`               | base for `--mem vault`            |
| `CPROF_OP_KEY`      | `op_token`                              | kernel keyring key holding the 1Password token |

## Shell completion

Hidden subcommands print candidates one per line for completion scripts:
`cprof _profiles`, `cprof _mcps`, `cprof _envs`, `cprof _skills`.
