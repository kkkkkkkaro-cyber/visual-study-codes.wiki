# Visual Study Codes

A Claude skill that turns any topic into a study visual or planner. Type a slash code followed by a topic, and Claude draws it for you.

一个 Claude skill：输入斜杠代码 + 主题，Claude 就会把这个主题画成学习图或计划表。

## How to use / 用法
1. Install the skill in Claude (see the [README](https://github.com/kkkkkkkaro-cyber/visual-study-codes#install--安装)).
   在 Claude 里安装这个 skill（步骤见 [README](https://github.com/kkkkkkkaro-cyber/visual-study-codes#install--安装)）。
2. Type a slash code followed by your input. The input can be:
   输入斜杠代码 + 内容，内容可以是：
   - **Just a topic / 只给主题**: e.g. `/roadmap coffee from bean to cup`. Claude works out 4–8 key steps itself and checks numbers and dates before drawing.
     例如 `/roadmap 咖啡从豆到杯`。Claude 会自己整理 4–8 个关键步骤再画，遇到数字、日期这类信息会先查证。
   - **A block of text / 一段文字**: e.g. `/sketchnotes` followed by your lecture notes or an article. Claude pulls out the key points and draws them.
     例如 `/sketchnotes` 后面贴上你的课堂笔记或一段文章。它会从里面提炼要点，画成对应的图。
   - **Your own schedule / 计划类**: e.g. `/weekly-plan report due Wed, dinner with friends Fri, run 30 min daily`. Only what you give is filled in; empty slots stay blank and no tasks are invented.
     例如 `/weekly-plan 周三交报告，周五和朋友吃饭，每天跑步30分钟`。它只用你给的安排来填表，没写到的格子会留空，不会替你编任务。

No code? Send just a topic or text and Claude suggests 2–3 fitting codes. Text in the visual follows the language you write in.
不写代码也行：只发主题或文字，Claude 会推荐 2–3 个合适的代码让你选。图里的文字跟随你输入的语言。

## Examples / 示例

All content in these examples is made up to show the layouts.
示例图中的内容均为虚构，仅用于展示版式。

| `/roadmap` | `/decision-matrix` |
|---|---|
| ![roadmap](https://raw.githubusercontent.com/kkkkkkkaro-cyber/visual-study-codes/main/examples/1794965912652_image.png) | ![decision-matrix](https://raw.githubusercontent.com/kkkkkkkaro-cyber/visual-study-codes/main/examples/1794965979252_image.png) |
| **`/weekly-plan`** | **`/project-planner`** |
| ![weekly-plan](https://raw.githubusercontent.com/kkkkkkkaro-cyber/visual-study-codes/main/examples/1794965983680_image.png) | ![project-planner](https://raw.githubusercontent.com/kkkkkkkaro-cyber/visual-study-codes/main/examples/1794965991369_image.png) |

<p align="center"><b><code>/handwritten</code></b><br><img src="https://raw.githubusercontent.com/kkkkkkkaro-cyber/visual-study-codes/main/examples/1794965891438_image.png" width="420" alt="handwritten"></p>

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

<h2><span>Using with OpenAI Codex</span></h2><p><span>Visual Study Codes also supports </span><strong><span>OpenAI Codex</span></strong><span>. You can use the same 16 visual study commands in Codex without changing the original Claude setup.</span></p><h3><span>Installation</span></h3><p><strong><span>Option 1: User-level installation (recommended)</span></strong></p><p><span>Install the skill for all your Codex projects:</span></p><pre><code><span>mkdir -p ~/.agents/skills
git clone https://github.com/kkkkkkkaro-cyber/visual-study-codes ~/.agents/skills/visual-study-codes</span></code></pre><p><strong><span>Option 2: Project-level installation</span></strong></p><p><span>Install the skill only for your current project:</span></p><pre><code><span>mkdir -p .agents/skills
git clone https://github.com/kkkkkkkaro-cyber/visual-study-codes .agents/skills/visual-study-codes</span></code></pre><h3><span>How to use</span></h3><p><span>Once installed, Codex can discover the skill from its skills directory.</span></p><p><span>Invoke it by typing:</span></p><pre><code><span>$visual-study-codes</span></code></pre><p><span>You can then describe what you want to visualize.</span></p><p><span>For example:</span></p><pre><code><span>$visual-study-codes /flowchart how photosynthesis works</span></code></pre><pre><code><span>$visual-study-codes /timeline World War II</span></code></pre><pre><code><span>$visual-study-codes /weekly-plan exam revision for finals</span></code></pre><h3><span>Available visual codes</span></h3><p><span>Codex supports the same 16 visual codes:</span></p>
Category | Codes
-- | --
Planning | /blueprint, /roadmap, /weekly-plan, /project-planner
Analysis | /decision-matrix, /layers, /tree, /timeline
Structure | /flowchart, /diagram, /cycle, /exploded-view
Visual learning | /handwritten, /infographic, /canvas, /sketchnotes

<h3><span>Requirements</span></h3><ul><li><p><span>OpenAI Codex with Skills support.</span></p></li><li><p><span>The skill repository installed in a recognized skills directory.</span></p></li><li><p><span>The skill's </span><code><span>SKILL.md</span></code><span> file available at the repository root.</span></p></li></ul><p><span>For more information, see the </span><a href="https://developers.openai.com/codex/skills/"><span>official Codex Skills documentation</span></a><span>.</span></p><p><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/kkkkkkkaro-cyber/visual-study-codes"><span>https://github.com/kkkkkkkaro-cyber/visual-study-codes</span></a></p>## Using with OpenAI Codex

Visual Study Codes also supports **OpenAI Codex**. You can use the same 16 visual study commands in Codex without changing the original Claude setup.

### Installation

**Option 1: User-level installation (recommended)**

Install the skill for all your Codex projects:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/kkkkkkkaro-cyber/visual-study-codes ~/.agents/skills/visual-study-codes
```

**Option 2: Project-level installation**

Install the skill only for your current project:

```bash
mkdir -p .agents/skills
git clone https://github.com/kkkkkkkaro-cyber/visual-study-codes .agents/skills/visual-study-codes
```

### How to use

Once installed, Codex can discover the skill from its skills directory.

Invoke it by typing:

```text
$visual-study-codes
```

You can then describe what you want to visualize.

For example:

```text
$visual-study-codes /flowchart how photosynthesis works
```

```text
$visual-study-codes /timeline World War II
```

```text
$visual-study-codes /weekly-plan exam revision for finals
```

### Available visual codes

Codex supports the same 16 visual codes:

| Category | Codes |
|---|---|
| Planning | `/blueprint`, `/roadmap`, `/weekly-plan`, `/project-planner` |
| Analysis | `/decision-matrix`, `/layers`, `/tree`, `/timeline` |
| Structure | `/flowchart`, `/diagram`, `/cycle`, `/exploded-view` |
| Visual learning | `/handwritten`, `/infographic`, `/canvas`, `/sketchnotes` |

### Requirements

- OpenAI Codex with Skills support.
- The skill repository installed in a recognized skills directory.
- The skill's `SKILL.md` file available at the repository root.

For more information, see the [[official Codex Skills documentation](https://developers.openai.com/codex/skills/)](https://developers.openai.com/codex/skills/).

**Repository:** https://github.com/kkkkkkkaro-cyber/visual-study-codes
