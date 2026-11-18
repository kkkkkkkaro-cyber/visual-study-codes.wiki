# Visual Study Codes

A skill for **Claude** and **OpenAI Codex** that turns any topic into a study visual or planner. Type a slash code followed by a topic, and it draws it for you.

一个同时支持 **Claude** 和 **OpenAI Codex** 的 skill：输入斜杠代码 + 主题，就会把这个主题画成学习图或计划表。

| | Claude | OpenAI Codex |
|---|---|---|
| Install / 安装 | See [README](https://github.com/kkkkkkkaro-cyber/visual-study-codes#install--安装) | Clone into the skills folder / 克隆到 skills 目录（见下方） |
| Use / 调用 | `/roadmap 咖啡从豆到杯` | `$visual-study-codes /roadmap 咖啡从豆到杯` |

## Install / 安装

### Claude
Follow the steps in the [README](https://github.com/kkkkkkkaro-cyber/visual-study-codes#install--安装).
按 [README](https://github.com/kkkkkkkaro-cyber/visual-study-codes#install--安装) 里的步骤在 Claude 中安装。

### OpenAI Codex
Clone the repo into a Codex skills folder. `SKILL.md` is at the repo root, so nothing else needs setting up. Requires a Codex version with Skills support.
把仓库克隆到 Codex 的 skills 目录即可，`SKILL.md` 就在仓库根目录，无需额外配置。需要支持 Skills 的 Codex 版本。

**All projects (recommended) / 所有项目通用（推荐）**
```bash
mkdir -p ~/.agents/skills
git clone https://github.com/kkkkkkkaro-cyber/visual-study-codes ~/.agents/skills/visual-study-codes
```

**Current project only / 仅当前项目**
```bash
mkdir -p .agents/skills
git clone https://github.com/kkkkkkkaro-cyber/visual-study-codes .agents/skills/visual-study-codes
```

More: [Codex Skills documentation](https://developers.openai.com/codex/skills/)

## How to use / 用法
Type a slash code followed by your input. The input can be:<br>
输入斜杠代码 + 内容，内容可以是：
- **Just a topic / 只给主题**: e.g. `/roadmap coffee from bean to cup`. Claude works out 4–8 key steps itself and checks numbers and dates before drawing.
  例如 `/roadmap 咖啡从豆到杯`。Claude 会自己整理 4–8 个关键步骤再画，遇到数字、日期这类信息会先查证。
- **A block of text / 一段文字**: e.g. `/sketchnotes` followed by your lecture notes or an article. Claude pulls out the key points and draws them.
  例如 `/sketchnotes` 后面贴上你的课堂笔记或一段文章。它会从里面提炼要点，画成对应的图。
- **Your own schedule / 计划类**: e.g. `/weekly-plan report due Wed, dinner with friends Fri, run 30 min daily`. Only what you give is filled in; empty slots stay blank and no tasks are invented.
  例如 `/weekly-plan 周三交报告，周五和朋友吃饭，每天跑步30分钟`。它只用你给的安排来填表，没写到的格子会留空，不会替你编任务。

No code? Send just a topic or text and Claude suggests 2–3 fitting codes. Text in the visual follows the language you write in.
不写代码也行：只发主题或文字，Claude 会推荐 2–3 个合适的代码让你选。图里的文字跟随你输入的语言。

> **In Codex / 在 Codex 中**：put `$visual-study-codes` in front of the code. 在代码前加上 `$visual-study-codes`：
> ```
> $visual-study-codes /flowchart how photosynthesis works
> $visual-study-codes /timeline World War II
> $visual-study-codes /weekly-plan exam revision for finals
> ```

## Examples / 示例

All content in these examples is made up to show the layouts.
示例图中的内容均为虚构，仅用于展示版式。

<table>
<tr><td align="center"><b><code>/roadmap</code></b></td><td align="center"><b><code>/decision-matrix</code></b></td></tr>
<tr><td align="center"><img src="https://raw.githubusercontent.com/kkkkkkkaro-cyber/visual-study-codes/main/examples/1794965912652_image.png" alt="roadmap" height="420"></td><td align="center"><img src="https://raw.githubusercontent.com/kkkkkkkaro-cyber/visual-study-codes/main/examples/1794965979252_image.png" alt="decision-matrix" height="420"></td></tr>
<tr><td align="center"><b><code>/weekly-plan</code></b></td><td align="center"><b><code>/project-planner</code></b></td></tr>
<tr><td align="center"><img src="https://raw.githubusercontent.com/kkkkkkkaro-cyber/visual-study-codes/main/examples/1794965983680_image.png" alt="weekly-plan" height="420"></td><td align="center"><img src="https://raw.githubusercontent.com/kkkkkkkaro-cyber/visual-study-codes/main/examples/1794965991369_image.png" alt="project-planner" height="420"></td></tr>
<tr><td align="center"><b><code>/handwritten</code></b></td><td align="center"><b><code>/canvas</code></b></td></tr>
<tr><td align="center"><img src="https://raw.githubusercontent.com/kkkkkkkaro-cyber/visual-study-codes/main/examples/1794965891438_image.png" alt="handwritten" height="420"></td><td align="center"><img src="https://raw.githubusercontent.com/kkkkkkkaro-cyber/visual-study-codes/main/examples/canvas_a4.png" alt="canvas" height="420"></td></tr>
</table>

## The 16 codes / 16 个代码

### Study visuals / 学习图
| Code 代码 | What it makes | 生成什么 |
|---|---|---|
| `/blueprint` | Technical blueprint-style breakdown | 工程蓝图式拆解 |
| `/roadmap` | Step-by-step learning roadmap | 分步骤的学习路线图 |
| `/handwritten` | Handwritten-notes style page | 手写笔记风格页面 |
| `/decision-matrix` | Options compared against criteria | 按指标打分比较多个选项 |
| `/flowchart` | Process or logic flow | 流程或逻辑图 |
| `/infographic` | Key facts in one visual | 一张图看懂要点 |
| `/canvas` | Business Model Canvas with sticky notes | 商业模式画布（九宫格便利贴） |
| `/layers` | Layered structure, outside to inside | 由外到内的分层结构 |
| `/cycle` | Repeating cycle or loop | 循环过程 |
| `/diagram` | Labelled diagram | 带标注的关系图 |
| `/sketchnotes` | Doodle-style visual notes | 手绘涂鸦式视觉笔记 |
| `/exploded-view` | Parts pulled apart to show structure | 部件拆开的爆炸图 |
| `/tree` | Hierarchy or mind-map tree | 层级树 / 思维导图 |
| `/timeline` | Events in order | 按时间排列的事件 |

### Planners / 计划表
| Code 代码 | What it makes | 生成什么 |
|---|---|---|
| `/weekly-plan` | Weekly study or task schedule | 一周学习或任务安排 |
| `/project-planner` | Project broken into tasks and milestones | 拆成任务和里程碑的项目计划 |
