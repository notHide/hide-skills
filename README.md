# hide-skills

notHide 的通用 Agent Skill 仓库，供 Codex、Antigravity 等支持 `SKILL.md` 的代理使用。每个 Skill 放在 `skills/` 下的独立目录中，各代理通过软链引用同一份文件。

## Skills 目录

| Skill | 用途 | 依赖 |
| --- | --- | --- |
| [mermaid-cli](skills/mermaid-cli) | 将 Mermaid 源码渲染为 SVG、PNG 或 PDF，也可在 HTML 报告中保留源码，由浏览器实时渲染。[说明](#mermaid-cli) | Node.js、全局 `mmdc` |

## 安装

以下命令使用 `$HOME/hide-skills`。要放在其他目录时，修改各代码块中的 `repo`。各 Skill 的依赖需另行安装，见对应说明。

### 1. 克隆仓库

```sh
repo="$HOME/hide-skills"
git clone git@github.com:notHide/hide-skills.git "$repo"
```

### 2. 创建入口

| 代理 | 用户级 Skill 目录 |
| --- | --- |
| Codex | `~/.agents/skills/` |
| Antigravity | `~/.gemini/config/skills/` |

以下命令将仓库中的所有 Skill 安装到两个代理：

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

只使用一个代理时，删去另一个代理的目录。只安装某个 Skill 时，将 `"$repo"/skills/*` 改为该 Skill 的目录，例如 `"$repo/skills/mermaid-cli"`。已有入口会跳过，可重复执行。

## 更新

```sh
repo="$HOME/hide-skills"
git -C "$repo" pull --ff-only
```

入口软链指向仓库目录，已安装的 Skill 更新后无需重建入口。仓库新增 Skill 时，重新执行安装第 2 步。

## mermaid-cli

用统一主题生成 Mermaid 支持的各类图。需要 Node.js 和全局 `mmdc`：

```sh
npm install -g @mermaid-js/mermaid-cli@12.2.0
```

安装后直接让代理画图即可。也可以手动运行 `skills/mermaid-cli/scripts/` 中的脚本：

```sh
render.sh 流程图.mmd 流程图.svg   # 输出 SVG、PNG 或 PDF
html.sh 报告.html                 # 让报告中的 <pre class="mermaid"> 源码在浏览器中渲染，查看时需联网
```

要让代理画图时默认使用此 Skill，将下面这条规则加入 Codex 的 `~/.codex/AGENTS.md` 和 Antigravity 的 `~/.gemini/GEMINI.md`：

```text
生成流程图、架构图等 Mermaid CLI 支持的任何图时，默认优先使用 mermaid-cli Skill，只有用户明确要求禁用时才停用该 Skill。
```

主题配置在 `config.json`，详细用法和限制见 [SKILL.md](skills/mermaid-cli/SKILL.md)。

## 新增 Skill

1. 创建 `skills/<name>/SKILL.md`，文件开头的 YAML 写明 `name` 和 `description`，`name` 与目录名相同。脚本和配置放在同一目录内。
2. 在“Skills 目录”表中增加一行。需要说明依赖或用法时，增加以 Skill 名称为标题的一节。
3. 执行安装第 2 步创建入口。
