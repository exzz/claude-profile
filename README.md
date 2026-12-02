# cprof

Claude Code profiles: named launch configurations for [Claude Code](https://claude.com/claude-code),
each bundling a working directory, MCP servers, `op run` env files, skills, an extra `CLAUDE.md`
and a pinned auto-memory directory.

A profile is a directory `~/.claude-profiles/<name>/` that holds **symlinks only**, so it is cheap
to create, local to each host, and never contains secrets or copies of your files.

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
