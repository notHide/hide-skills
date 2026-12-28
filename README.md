# hide-skills

notHide's agent skills, for Codex, Antigravity and other agents that support `SKILL.md`. Each skill lives in its own folder under `skills/`, and every agent uses the same files through symlinks.

## Skills

| Skill | What it does | Requires |
| --- | --- | --- |
| [mermaid-cli](skills/mermaid-cli) | Writes Mermaid source and checks its syntax, renders it live in HTML reports, and exports SVG, PNG or PDF only on request. [Details](#mermaid-cli) | Node.js, global `mmdc` |

## Install

The commands below use `$HOME/hide-skills`. To use another location, change `repo` in each code block. Install each skill's requirements separately, as described in its section.

### 1. Clone the repository

```sh
repo="$HOME/hide-skills"
git clone git@github.com:notHide/hide-skills.git "$repo"
```

### 2. Link the skills

| Agent | User-level skills folder |
| --- | --- |
| Codex | `~/.agents/skills/` |
| Antigravity | `~/.gemini/config/skills/` |

This links every skill in the repository for both agents:

```sh
repo="$HOME/hide-skills"
for dir in "$HOME/.agents/skills" "$HOME/.gemini/config/skills"; do
  mkdir -p "$dir"
  for skill in "$repo"/skills/*; do
    entry="$dir/$(basename "$skill")"
    [ -e "$entry" ] || ln -s "$skill" "$entry"
  done
done
```

If you use only one agent, remove the other agent's folder. To install a single skill, replace `"$repo"/skills/*` with its folder, for example `"$repo/skills/mermaid-cli"`. Existing entries are skipped, so you can run this again safely.

## Update

```sh
repo="$HOME/hide-skills"
git -C "$repo" pull --ff-only
```

The symlinks point to the repository, so installed skills update without relinking. When the repository gains a new skill, run install step 2 again.

## mermaid-cli

By default the skill outputs only Mermaid source and checks its syntax. In HTML reports the browser renders the source. It exports SVG, PNG or PDF files only when you explicitly ask, for every diagram type Mermaid supports and with one consistent theme. It needs Node.js and the global `mmdc` command:

```sh
npm install -g @mermaid-js/mermaid-cli@12.2.0
```

Once it is installed, ask your agent for a diagram. You can also run the scripts in `skills/mermaid-cli/scripts/` yourself:

```sh
check.sh diagram.mmd                # checks syntax only; also accepts Markdown files and - for stdin
render.sh diagram.mmd diagram.svg   # writes SVG, PNG or PDF
html.sh report.html                 # renders <pre class="mermaid"> source in the browser; viewing needs network access
```

To make agents use this skill for diagrams by default, add this rule to `~/.codex/AGENTS.md` for Codex and `~/.gemini/GEMINI.md` for Antigravity:

```text
When generating flowcharts, architecture diagrams or any other diagram Mermaid CLI supports, use the mermaid-cli skill by default. Skip it only when the user explicitly asks you to.
```

The theme is set in `config.json`. See [SKILL.md](skills/mermaid-cli/SKILL.md) for detailed usage and limits.

## Adding a skill

1. Create `skills/<name>/SKILL.md` with `name` and `description` in its YAML front matter. `name` must match the folder name. Keep the skill's scripts and config in the same folder.
2. Add a row to the [Skills](#skills) table. If the skill has requirements or usage to explain, add a section named after it.
3. Run install step 2 to link it.
