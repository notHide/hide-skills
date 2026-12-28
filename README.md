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
link_skill() {
  src=$(CDPATH= cd -P "$1" && pwd) || return 1
  entry="$2/$(basename "$src")"
  if [ -e "$entry" ] || [ -L "$entry" ]; then
    current=$(CDPATH= cd -P "$entry" 2>/dev/null && pwd)
    if [ "$current" = "$src" ]; then
      echo "已安装: $entry"
      return 0
    fi
    echo "入口已存在，未作修改: $entry" >&2
    return 1
  fi
  mkdir -p "$2" && ln -s "$src" "$entry" && echo "已创建: $entry"
}
for skill in "$repo"/skills/*/; do
  link_skill "$skill" "$HOME/.agents/skills"
  link_skill "$skill" "$HOME/.gemini/config/skills"
done
```

只使用一个代理时，删去另一行 `link_skill` 调用。只安装某个 Skill 时，将 `"$repo"/skills/*/` 改为该 Skill 的目录，例如 `"$repo/skills/mermaid-cli"`。

命令同时用 `-e` 和 `-L` 检查入口，失效软链也算已存在。不要跳过检查直接执行 `ln -s`：入口是目录时，它会在该目录内部创建链接。

### 3. 处理已有的旧入口

提示“入口已存在，未作修改”时，先核对旧内容，确认可以移走后再备份。备份须放在代理的 Skill 目录之外，否则可能被识别为重复 Skill。

```sh
skill="mermaid-cli"
entry="$HOME/.agents/skills/$skill"
backup="$HOME/skill-backups/codex-$skill"
if [ -e "$backup" ] || [ -L "$backup" ]; then
  echo "备份位置已存在，未作修改: $backup" >&2
elif [ -e "$entry" ] || [ -L "$entry" ]; then
  mkdir -p "$(dirname "$backup")" && mv "$entry" "$backup" && echo "已备份到: $backup"
else
  echo "没有旧入口: $entry"
fi
```

将 `skill` 改为提示中的 Skill 名称。Antigravity 的旧入口用同样方式处理，将 `entry` 改为 `$HOME/.gemini/config/skills/$skill`，将 `backup` 改为 `$HOME/skill-backups/antigravity-$skill`。备份后重新执行第 2 步。

## 更新

```sh
repo="$HOME/hide-skills"
git -C "$repo" pull --ff-only
```

入口软链指向仓库目录，已安装的 Skill 更新后无需重建入口。仓库新增 Skill 时，重新执行安装第 2 步。

## mermaid-cli

### 依赖

需要 Node.js、npm 和全局 `mmdc`。缺少 `mmdc` 时安装：

```sh
npm install -g @mermaid-js/mermaid-cli@12.2.0
```

核对路径和版本，`mmdc` 应为 12.2.0：

```sh
node --version
npm --version
command -v mmdc
mmdc --version
```

### 设为默认优先

将下面这条规则追加到 Codex 的 `~/.codex/AGENTS.md` 和 Antigravity 的 `~/.gemini/GEMINI.md`。保留文件原有内容，只在末尾追加。已有同义规则时跳过。

```text
生成流程图、架构图等 Mermaid CLI 支持的任何图时，默认优先使用 mermaid-cli Skill，只有用户明确要求禁用时才停用该 Skill。
```

### 使用

可在任意目录调用。示例使用 Codex 入口，只安装了 Antigravity 时改用对应入口。执行前确认当前目录可写，且没有同名的 `.mmd` 和输出文件。

流程图：

```sh
render="$HOME/.agents/skills/mermaid-cli/scripts/render.sh"
printf '%s\n' 'flowchart LR' '  A[请求] --> B[响应]' > "流程图.mmd"
"$render" "流程图.mmd" "流程图.svg"
```

从标准输入生成时序图：

```sh
render="$HOME/.agents/skills/mermaid-cli/scripts/render.sh"
printf '%s\n' 'sequenceDiagram' '  Client->>Server: Request' '  Server-->>Client: Response' > "时序图.mmd"
"$render" - "时序图.svg" < "时序图.mmd"
```

思维导图：

```sh
render="$HOME/.agents/skills/mermaid-cli/scripts/render.sh"
printf '%s\n' 'mindmap' '  root((项目计划))' '    开发' '    测试' > "思维导图.mmd"
"$render" "思维导图.mmd" "思维导图.svg"
```

将输出扩展名改为 `.png` 或 `.pdf` 可生成对应格式。

HTML 报告：每张图写成 `<pre class="mermaid">`，内容为 Mermaid 源码，`&` 和 `<` 分别写为 `&amp;` 和 `&lt;`。然后运行：

```sh
html="$HOME/.agents/skills/mermaid-cli/scripts/html.sh"
"$html" "报告.html"
```

脚本直接在报告中写入渲染代码，并用浏览器检查每张图。全部通过才修改文件。修改图的源码后重新运行即可。

### 配置与限制

| 图种 | layout | look | theme |
| --- | --- | --- | --- |
| 思维导图（`mindmap`） | `tidy-tree` | `neo` | `redux-color` |
| 其他图种 | `elk` | `neo` | `redux-color` |

- `config.json` 保存 `elk`、`neo`、`redux-color` 三项配置。两个脚本仅在渲染思维导图时临时覆盖 `layout`，不修改该文件。
- 直接运行 `mmdc` 不会加载此配置，请通过 `render.sh` 或 `html.sh` 生成。
- `render.sh` 在输出文件或链接已存在时拒绝执行，不会覆盖。`html.sh` 直接修改传入的报告。
- HTML 报告从 jsDelivr 加载 Mermaid JS，打开时需要联网。ZenUML 和 Font Awesome 图标只能用 `render.sh`。
- 源码含 YAML 前置区或 `%%{init}%%` 等内联指令时拒绝执行。
- 输出目录所在的文件系统须支持硬链接。

## 新增 Skill

1. 创建 `skills/<name>/SKILL.md`，文件开头的 YAML 写明 `name` 和 `description`，`name` 与目录名相同。脚本和配置放在同一目录内。
2. 在“Skills 目录”表中增加一行。需要说明依赖或用法时，增加以 Skill 名称为标题的一节。
3. 执行安装第 2 步创建入口。
