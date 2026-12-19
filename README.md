# mimsy

A repository of AI agent skills, starting with software design.

## Skills

- **software-namespacing-analysis** ([skills/software/namespacing/analysis](skills/software/namespacing/analysis/SKILL.md)): analyses the namespace structure of proposed and existing codebases and data, and suggests consistent naming and namespacing throughout code, configuration, directory layouts, messages and logs. See the [rationale](skills/software/namespacing/analysis/rationale.md) for the thinking behind it.

## Installation

### As a Claude Code plugin (recommended)

In Claude Code, run:

```
/plugin marketplace add https://gitlab.com/orthographic/mimsy.git
/plugin install mimsy@mimsy
```

To pin a release, append a tag to the URL, e.g. `https://gitlab.com/orthographic/mimsy.git#v0.1.0`.

From a shell, the equivalents are `claude plugin marketplace add <url>` and `claude plugin install mimsy@mimsy`.

### Manually

Copy a skill folder into your personal or project skills directory, naming the folder after the skill:

```
git clone https://gitlab.com/orthographic/mimsy.git
cp -r mimsy/skills/software/namespacing/analysis ~/.claude/skills/software-namespacing-analysis
```

Use `.claude/skills/` inside a project instead of `~/.claude/skills/` to share the skill with everyone working on that project.

The skills follow the [Agent Skills](https://agentskills.io) open standard, so other agents that support it can use them too.

## Usage

Claude loads a skill automatically when a request matches its description, e.g. "review the naming in src/". To invoke it explicitly:

```
/mimsy:software-namespacing-analysis src/common, src/protocols/*buf*, not src/parsing
```

(or `/software-namespacing-analysis ...` after a manual installation).

## License

BSD-3-Clause; see [COPYING](COPYING).
