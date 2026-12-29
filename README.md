# Git config settings that execute commands

Whoever can write to `.git/config` can have git execute a command, as you and with your keys, the next time you type as little as `git status`. An AI agent that only writes text files can do that. So can a zip with a `.git` folder in it.

I put 720 documented settings into that file, one at a time, and ran 22 everyday git commands after each. **27 settings ran my command.** That was with git 2.54.0 on a Mac, on 2026-12-24.

**[The same list as a page](https://bgezer.com/git-settings/)**, which also says what each setting is for. As data: [`settings.json`](settings.json).

Don't use this as a list to filter by: it is tested, not complete. Don't run git in a folder that somebody else, or an AI agent, can write to. [How I found that out, and a script that commits such a folder safely](https://bgezer.com/writing/agent-commits/).

## With nothing but text

| Setting | Ran under git… | Also needs |
|---|---|---|
| `core.fsmonitor` | status, diff, blame, add, commit, checkout, merge, fetch, pull |  |
| `hook.<name>.command` | status, add, commit, checkout, merge, fetch, pull, push | git 2.54 or later, and `hook.<name>.event` |
| `filter.<driver>.clean` | diff, blame, add, commit, checkout, merge, pull | an attributes file |
| `filter.<driver>.process` | diff, blame, add, commit, checkout, merge, pull | an attributes file |
| `core.sshCommand` | over ssh: fetch, pull, push |  |
| `credential.helper` | over http: fetch, pull, push | a server that asks for a password |
| `diff.<driver>.textconv` | diff, log -p, blame | an attributes file |
| `filter.<driver>.smudge` | checkout, merge, pull | an attributes file |
| `remote.<name>.url` | fetch, pull, push | an address that starts with `ext::`, and `protocol.ext.allow` |
| `url.<base>.insteadOf` | fetch, pull, push | an address that starts with `ext::`, and `protocol.ext.allow` |
| `merge.<driver>.driver` | merge, pull | an attributes file |
| `remote.<name>.uploadpack` | fetch, pull | a remote that is a folder on the same machine |
| `core.alternateRefsCommand` | fetch, pull | a path in `.git/objects/info/alternates` |
| `core.editor` | commit | a commit without `-m` |
| `diff.external` | diff |  |
| `diff.<driver>.command` | diff | an attributes file |
| `remote.<name>.receivepack` | push | a remote that is a folder on the same machine |
| `gpg.ssh.defaultKeyCommand` | commit | signing switched on |
| `remote.<name>.pushurl` | push | an address that starts with `ext::`, and `protocol.ext.allow` |
| `url.<base>.pushInsteadOf` | push | an address that starts with `ext::`, and `protocol.ext.allow` |

## With a person at a terminal

| Setting | Ran under git… | Also needs |
|---|---|---|
| `core.pager` | diff, log -p, blame | a person at a terminal |
| `pager.<cmd>` | log -p | a person at a terminal |

## With an executable file to point at

| Setting | Ran under git… | Also needs |
|---|---|---|
| `core.hooksPath` | status, add, commit, checkout, merge, fetch, pull, push | a folder with an executable file that has a hook’s name |
| `core.gitProxy` | over git: fetch, pull, push | an address that starts with `git://` |
| `core.askPass` | over http: fetch, pull, push | a server that asks for a password |
| `gpg.program` | commit | signing switched on |
| `gpg.<format>.program` | commit | signing switched on |

## Known, and not tested

Git's manual says that these run a command too. They belong to git commands I didn't run, or need a second setting: `submodule.<name>.update`, `interactive.diffFilter`, `trailer.<name>.cmd`, `gc.recentObjectsHook`, `sequence.editor`, `mergetool.<tool>.cmd`, `sendemail.toCmd`.

## Is one missing?

Open an issue with the setting, the git command that ran it and your version of git. I'll try it, and add it here and on the page.
