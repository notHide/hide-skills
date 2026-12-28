# hide-skills

通用 Agent Skill 仓库，供 Codex、Antigravity 等支持 `SKILL.md` 的代理使用。各代理通过软链引用仓库内的同一份技能。

```text
hide-skills/
├── README.md
└── skills/
    └── mermaid-cli/
        ├── SKILL.md
        ├── config.json
        └── scripts/
            ├── html.sh
            └── render.sh
```

`mermaid-cli` 通过官方 `mmdc` 将 Mermaid 源码渲染为 SVG、PNG 或 PDF，也可在 HTML 报告中保留 Mermaid 源码，由浏览器实时渲染。

## 前置依赖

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

## 安装

以下命令使用 `$HOME/hide-skills`。要放在其他目录时，修改各代码块中的 `repo`。

### 1. 克隆仓库

```sh
repo="$HOME/hide-skills"
git clone git@github.com:notHide/hide-skills.git "$repo"
```

### 2. 创建入口

| 代理 | 用户级入口 |
| --- | --- |
| Codex | `~/.agents/skills/mermaid-cli` |
| Antigravity | `~/.gemini/config/skills/mermaid-cli` |

```sh
repo="$HOME/hide-skills"
link_skill() {
  entry=$1
  src=$(CDPATH= cd -P "$repo/skills/mermaid-cli" && pwd) || return 1
  if [ -e "$entry" ] || [ -L "$entry" ]; then
    current=$(CDPATH= cd -P "$entry" 2>/dev/null && pwd)
    if [ "$current" = "$src" ]; then
      echo "已安装: $entry"
      return 0
    fi
    echo "入口已存在，未作修改: $entry" >&2
    return 1
  fi
  mkdir -p "$(dirname "$entry")" && ln -s "$src" "$entry" && echo "已创建: $entry"
}
link_skill "$HOME/.agents/skills/mermaid-cli"
link_skill "$HOME/.gemini/config/skills/mermaid-cli"
```

只使用一个代理时，删去另一行 `link_skill` 调用。命令同时用 `-e` 和 `-L` 检查入口，失效软链也算已存在。不要跳过检查直接执行 `ln -s`：入口是目录时，它会在该目录内部创建链接。

### 3. 处理已有的旧入口

提示“入口已存在，未作修改”时，先核对旧内容，确认可以移走后再备份。备份须放在代理的 skills 目录之外，否则可能被识别为重复技能。

```sh
entry="$HOME/.agents/skills/mermaid-cli"
backup="$HOME/skill-backups/codex-mermaid-cli"
if [ -e "$backup" ] || [ -L "$backup" ]; then
  echo "备份位置已存在，未作修改: $backup" >&2
elif [ -e "$entry" ] || [ -L "$entry" ]; then
  mkdir -p "$(dirname "$backup")" && mv "$entry" "$backup" && echo "已备份到: $backup"
else
  echo "没有旧入口: $entry"
fi
```

Antigravity 的旧入口用同样方式处理，将 `entry` 改为 `$HOME/.gemini/config/skills/mermaid-cli`，将 `backup` 改为 `$HOME/skill-backups/antigravity-mermaid-cli`。备份后重新执行第 2 步。

### 4. 设为默认优先

将下面这条规则追加到 Codex 的 `~/.codex/AGENTS.md` 和 Antigravity 的 `~/.gemini/GEMINI.md`。保留文件原有内容，只在末尾追加。已有同义规则时跳过。

```text
生成流程图、架构图等 Mermaid CLI 支持的任何图时，默认优先使用 mermaid-cli Skill，只有用户明确要求禁用时才停用该 Skill。
```

## 使用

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

## 配置与限制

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

## 更新

```sh
repo="$HOME/hide-skills"
git -C "$repo" pull --ff-only
```

入口软链指向仓库目录，更新后无需重建。
