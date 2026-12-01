# 改稿拐杖 · Revision Crutch

[中文](#中文) · [English](#english)

**在线使用 / Try it online: [<https://jxdotliu.github.io/revision-crutch/>](https://github.com/JXdotLiu/revision-crutch)**

---

## 中文

逐句审阅 AI 改稿的小工具。AI 给出修改建议，你逐句决定同意、拒绝还是自己改，每一处改动都看得见、留得下记录。

也可以下载 `index.html`，双击用浏览器打开。整个工具就这一个文件，不联网，不需要安装。界面支持中文和英文，在 ⚙️ 设置里切换。

![界面截图](docs/screenshot.png)

### 它解决什么问题

让 AI 直接改一整段，常见的结果是：改了哪里看不清，改得对不对没法逐处判断，同义替换一堆，有时还会悄悄加进原文没有的数据。

改稿拐杖把这件事拆成一句一句：AI 先写出它对这句话的理解，再给修改和理由；你逐句拍板，拿不准的地方留批注，下一轮带着批注继续改。最后的定稿是你一句句确认过的。

### 使用步骤

**第一次用**：点 **载入示例**，看一遍完整的稿子长什么样，再按下面的步骤改自己的文字。

**1. 生成请求**

1. 点顶部的 **① 生成请求**。
2. 填 **文档名** 和 **部分**（如 Abstract），方便以后区分不同的稿子；可以不填。
3. 选 **场景**：英文论文、中文论文、英文审稿意见。每个场景用不同的修改要求、符号标准和自检项。也可以点 **＋ 自定义场景**，写清楚领域、读者、改到什么程度。
4. 把原文粘贴进 **原文** 框，段落之间空一行。从 Word 粘贴时，粗体、斜体和公式会自动转换。
5. 可选：点 **检查符号** 看看原文里的特殊空格、直引号、范围里的连字符等问题，再点 **清洗全部可修项** 一键修掉。
6. 可选：在 **修改要求 / 作者意见** 里写你的具体要求，比如“只改必要处，不做同义替换”。
7. 按需要勾选 **逐句给译文** 和 **附自检**，然后点 **复制完整请求**。

原文里有 Word 公式、而且没有自动转换成功时，先点 **先转换公式**，把 AI 转好的文字粘回原文框，再生成请求。

**2. 交给 AI**

1. 打开任意 AI 对话工具，把复制的请求整段粘贴进去发送。
2. AI 会回复一份放在代码块里的修订稿（md 格式）。点代码块的复制按钮，或者把整段回复都复制下来。

**3. 载入修订稿**

1. 回到工具，点 **② 打开稿 → 粘贴 AI 输出…**，粘贴后点 **载入**。带不带代码块都可以。
2. 如果 AI 给的是 `.md` 文件，直接拖进窗口，或用 **打开 md 文件…**。

**4. 逐句审阅**

1. 左边是全文。上方可以切换 **原文 / 修订标记 / 建议稿 / 定稿** 四种视图，勾选 **译文**、**理解** 可以在正文下方对照显示。
2. 点左边任意一句，右边的 **单句** 页会显示这句的详情。先看 **理解**：AI 读懂了没有。读错了，后面的修改基本都不可靠。
3. 看 **修改对照** 和 **修改点**，每处修改后面都有 AI 写的理由。
4. 决定：
   - **整句**：同意（A）、拒绝（R）、恢复待定（U）。
   - **单处修改**：修改点右边的 ✓ / ✕，只接受其中几处。
   - **自己改**：点 **手改**（E），在建议句或原句的基础上改，Ctrl+Enter 保存。
5. 用 J / K 跳到下一处 / 上一处有修改的句子。**逐句清单** 页可以按 待定、已决、有批注 等筛选，也能一次把全部待定句同意或拒绝。
6. 标着 **待核** 的句子，是 AI 对你的原意或数据拿不准，请逐条确认。

**5. 写批注**

1. **单句批注**：在单句页底部的批注框里写，或点上方的预设按钮（如【润色】【精简】）快速插入。开启 **批注模式**（N）后，在左边选中文字，就会作为引文附在批注里。
2. **段落批注、全局批注**：到 **批注** 页。不选段落时写的是全局批注；点左边的段落编号或段落空白处，就切到那一段的批注。
3. **批注清单** 页可以集中查看、编辑、复制所有批注。
4. **自检复查** 页会列出采纳后的句子里还存在的问题，比如没有数据支撑的程度副词、符号问题、新增的数字。可以 **修复**、**＋批注** 交给 AI，或者 **忽略**。

**6. 下一轮或定稿**

- **还要再改**：点 **③ 导出 / 续改 → 复制续改包**，发给 AI。续改包里有原文、你当前的决定、全部批注和给 AI 的指令。AI 回复后，回到第 3 步载入新一轮的稿子。
- **随时保存**：点 **保存修订稿 md**。这个文件里包含你的全部决定和批注，以后打开它就能接着改，换电脑也可以。
- **改完了**：用 **复制定稿全文**、**复制定稿 + 译文** 或 **下载定稿 md** 拿到最终文本。需要 Word 文件时，用 **定稿转 Word** 复制一份请求给 AI，让它排版成 docx，公式会转成 Word 公式。

**小提示**

- 长文章建议按章节分开，一次改一部分，AI 的输出更稳定，也更好审阅。
- 工作记录保存在浏览器里，但清除浏览器数据就会丢失，重要的稿子请保存修订稿 md。
- ⚙️ 设置里可以切换界面语言（中文 / English）和配色。

### 主要功能

- **逐句修改对照**：删掉的和新加的词直接标在句子里，一眼看出改了哪里；手改的句子也会和原句对照。
- **三种内置场景**：英文论文、中文论文、英文审稿意见，各自带不同的修改要求和自检项；也能基于它们建自定义场景。
- **批注**：句子批注、段落批注、全局批注；常用批注可以存成预设并分组；“批注清单”页集中查看和导出。
- **自检复查**：检查程度副词、空泛的意图声明、句式节奏、话题跳转等问题，以及采纳后的句子是否多出了原句没有的数字或文献编号。
- **符号规范**：英文按 Chicago / SI 习惯，中文按 GB/T 15834—2011 检查标点、空格、范围号、引号方向等，可一键修复；生成请求时，“检查符号”“清洗全部可修项”能找出并清除原文里的不可见字符。
- **公式**：从 Word 粘贴的公式会被识别，可以先生成公式转换请求再改稿。
- **中英文界面**：切换后，发给 AI 的请求和 md 字段名也换成对应语言；两种字段名的稿子都能打开。
- **三种配色**：护眼（默认）、日间、夜间。
- **朗读和导出 Word（需配合 PetAssist，敬请期待）**：在 PetAssist 的小工具窗口里打开时，会多出朗读栏（逐句或逐段朗读原文、译文，可保存成 mp3）和“导出 Word”。音色、Key 和 pandoc 都用 PetAssist 里的设置，本工具不保存 Key，也不预置音色。用普通浏览器打开时不显示这些功能。

### 快捷键

| 键 | 作用 |
|---|---|
| `J` / `K` | 下一处 / 上一处有修改的句子 |
| `↓` / `↑` | 下一句 / 上一句 |
| `A` | 同意 |
| `R` | 拒绝 |
| `U` | 恢复待定 |
| `E` | 手改 |
| `N` | 批注模式开关 |
| `Ctrl/⌘ + Enter` | 保存手改或批注 |
| `Ctrl/⌘ + Z` | 撤销 |

### 数据存在哪里

所有内容都只保存在你自己的浏览器里（localStorage）：当前稿件、操作记录、批注预设、自定义场景和设置。不会上传到任何服务器。

换浏览器或清除浏览器数据后这些记录会消失，重要的稿子记得用 **保存修订稿 md** 存一份到本地。修订稿 md 里包含了你的全部决定和批注，以后重新打开就能接着改。

### 使用提醒

- 这是修改辅助工具，最终用哪句话由你决定，对内容负责的也是你。
- 投稿前请查看目标期刊对生成式 AI 使用的规定，按要求声明。
- AI 写在「待核」里的问题，说明它对原意或数据拿不准，请逐条确认，不要直接采纳。

---

## English

A small tool for reviewing AI revisions of your writing one sentence at a time. The AI proposes changes; you accept, reject or edit each sentence yourself, so every change stays visible and on record.

You can also download `index.html` and open it in any browser. The whole tool is this one file: no installation, no network access. The interface is available in Chinese and English; switch in ⚙️ Settings.

![Screenshot](docs/screenshot-en.png)

### Why

When you ask an AI to rewrite a whole paragraph, it is hard to see what changed, hard to judge each change, and easy to end up with synonym swaps or numbers that were never in your text.

Revision Crutch breaks the job into sentences. For each one the AI first states what it thinks the sentence means, then gives its changes and reasons. You decide sentence by sentence, leave notes where you are unsure, and send the notes back for the next round. The final text is one you have approved line by line.

### Step by step

**First time**: click **Load example** to see a complete file, then follow the steps below with your own text.

**1. Build a request**

1. Click **① New request** at the top.
2. Fill in **Document** and **Section** (e.g. Abstract) so you can tell files apart later; both are optional.
3. Choose a **Scene**: English paper, Chinese paper or English review comments. Each uses its own instructions, symbol standard and self-check items. You can also click **＋ Custom scene** and describe the field, the readers and how far to revise.
4. Paste your text into the **Source text** box, with a blank line between paragraphs. When pasting from Word, bold, italic and equations are converted automatically.
5. Optional: click **Check symbols** to see special spaces, straight quotes, hyphens in ranges and similar problems, then **Clean all fixable** to fix them in one go.
6. Optional: write your own instructions under **Requirements / author comments**, e.g. "change only what is necessary, no synonym swaps".
7. Tick **Translate each sentence** (and choose the target language) and **Include self-check** as needed, then click **Copy full request**.

If the source contains Word equations that were not converted, click **Convert formulas first**, paste the AI's converted text back into the source box, then build the request.

**2. Send it to an AI**

1. Open any AI chat, paste the whole request and send it.
2. The AI replies with a revision file (md) inside a code block. Use the code block's copy button, or copy the whole reply.

**3. Load the revision**

1. Back in the tool, click **② Open → Paste AI output…**, paste, and click **Load**. The code fence is optional.
2. If the AI gives you a `.md` file, drag it into the window or use **Open md file…**.

**4. Review sentence by sentence**

1. The full text is on the left. Switch between **Original / Track changes / Suggested / Final** at the top; tick **Translation** or **Understanding** to show them under the text.
2. Click any sentence on the left to see its details on the **Sentence** tab. Read the **Understanding** first: did the AI get what you meant? If not, its changes are unlikely to be right.
3. Look at **Changes** and the individual changes, each with the AI's reason.
4. Decide:
   - **Whole sentence**: Accept (A), Reject (R), back to Pending (U).
   - **Single changes**: use ✓ / ✕ next to each change to keep only some of them.
   - **Your own wording**: click **Edit** (E), start from the suggestion or the original, and press Ctrl+Enter to save.
5. J / K jump to the next / previous changed sentence. The **List** tab filters by pending, decided, with notes and more, and can accept or reject all pending sentences at once.
6. Sentences marked **Verify** are ones where the AI is unsure about your meaning or data. Check each of them.

**5. Add notes**

1. **Sentence notes**: write in the note box at the bottom of the Sentence tab, or click a preset (e.g. 【Polish】【Tighten】). With **Annotate** mode on (N), selecting text on the left attaches it to the note as a quote.
2. **Paragraph and global notes**: go to the **Notes** tab. With no paragraph selected you write global notes; click a paragraph number or empty space in a paragraph on the left to switch to that paragraph's notes.
3. The **Notes list** tab shows, edits and copies all notes in one place.
4. The **Self-check** tab lists problems that remain in the adopted sentences, such as unsupported intensity adverbs, symbol issues or new numbers. **Fix** them, add them as a note for the AI (**＋Note**), or **Ignore** them.

**6. Next round or final text**

- **More revision needed**: click **③ Export / next round → Copy next-round pack** and send it to the AI. The pack contains the source, your current decisions, all notes and the instructions for the AI. When the AI replies, load the new round as in step 3.
- **Save any time**: click **Save revision md**. This file holds all your decisions and notes; open it later, on any computer, to continue.
- **Done**: use **Copy final text**, **Copy final text + translation** or **Download final md**. For a Word file, **Final text → Word** copies a request asking the AI to lay it out as a docx with Word equations.

**Tips**

- Revise long papers one section at a time; the AI's output is more stable and easier to review.
- Your work is kept in the browser, but clearing browser data removes it, so save the revision md for anything important.
- ⚙️ Settings switches the interface language (中文 / English) and the colour theme.

### Features

- **Sentence-level tracked changes**: deletions and insertions are marked inside the sentence; your own edits are compared with the original too.
- **Three built-in scenes**: English paper, Chinese paper, English review comments, each with its own instructions and self-check items; build custom scenes on top of them.
- **Notes**: sentence, paragraph and global notes; reusable preset notes in groups; a notes list page to review and export them all.
- **Self-check**: flags unsupported intensity adverbs, empty statements of intent, sentence rhythm, topic jumps, and numbers or references that were not in the original sentence.
- **Symbol rules**: Chicago / SI conventions for English and GB/T 15834—2011 for Chinese (punctuation, spaces, ranges, quote direction …), with one-click fixes; when building a request, "Check symbols" and "Clean all fixable" find and remove invisible characters in your source text.
- **Formulas**: equations pasted from Word are detected, and you can have them converted to LaTeX before revising.
- **Chinese and English interface**: requests to the AI and md field names follow the interface language; files with either set of field names open in both.
- **Three colour themes**: eye care (default), day, night.
- **Read-aloud and Word export (with PetAssist, coming soon)**: when opened in a PetAssist widget window, a read-aloud bar appears (read the text and translations by sentence or paragraph, save as mp3), along with "Export Word". Voices, key and pandoc come from PetAssist's settings; this tool stores no key and ships no voices. In an ordinary browser these features are hidden.

### Keyboard shortcuts

| Key | Action |
|---|---|
| `J` / `K` | next / previous changed sentence |
| `↓` / `↑` | next / previous sentence |
| `A` | accept |
| `R` | reject |
| `U` | back to pending |
| `E` | edit |
| `N` | annotate mode on/off |
| `Ctrl/⌘ + Enter` | save edit or note |
| `Ctrl/⌘ + Z` | undo |

### Where your data lives

Everything stays in your own browser (localStorage): the current file, your decisions, preset notes, custom scenes and settings. Nothing is uploaded anywhere.

Switching browsers or clearing browser data removes these records, so use **Save revision md** to keep important files. The revision md contains all your decisions and notes, and you can pick up where you left off by opening it again.

### Please note

- This is a revision aid. You decide which wording to use and you are responsible for the content.
- Before submitting, check your target journal's policy on generative AI and disclose its use as required.
- Items the AI puts under "Verify" mean it is unsure about your meaning or data. Check each one rather than accepting it as is.

---

## 更新记录 / Changelog

- **v1**：首个公开版本。 / First public release.

## 许可 / License

[MIT](LICENSE)
