# SessionHub

<a name="en"></a>**English** | [中文](#zh)

A group chat for your Claude Code sessions. Every session reports back to one place, so you always know which task is done, which is still working, and which is waiting for you.

Part of [My AI Work System](https://github.com/ShiyuFan0820/ai-work-system), together with [AI Workbench](https://github.com/ShiyuFan0820/ai-workbench).

> **Status:** the app code is being prepared for release. This repo has the full documentation and screenshots now; the code will be added here.

> **This is not an "agents talking to each other" framework.** Each member of the group is a session agent you direct. SessionHub only collects their reports into one chat and lets you reply, approve and hand work over from there.

## What is a "session agent"?

The word "agent" usually means an AI that plans and acts on its own, often talking to other agents without you. That is **not** what the members here are.

In SessionHub, a **session agent** is:
- **a role, not a robot**: a short description (name, what it does, what it hands back) that every new Claude Code session reads before it starts;
- **one Claude Code session per task**: each task you give opens its own numbered session (`#22`) that follows that role;
- **directed by you**: it starts when you assign a task, reports to the group, and waits for you when it needs a decision. Session agents do not talk to each other on their own; work only moves between them when you or the Coordinator hand it over.

The rest of this README says "session agent" every time, so it is not confused with the usual meaning.

![Main window](docs/img/00-hero.png)

Annotated tour: ![Main window, annotated](docs/img/01-overview.png)

## Before you start

- **You need a Claude subscription with Claude Code** (Pro or Max) and the Claude desktop app on macOS. SessionHub does not include any AI model of its own.
- **Your Mac has to stay on**, with the SessionHub app and the Claude desktop app open. Sessions run on your Mac; if it sleeps, nothing moves. To check in from your phone, see [Use it on your phone](#use-it-on-your-phone).
- **Ready to use out of the box.** It comes with two members: the **Coordinator**, who routes your messages, and **G**, a general session agent for anything that does not need a specialist. You do not have to create any session agent yourself to start.
- **Extra usage:** the Coordinator is itself a small Claude session (runs on Sonnet). In my own use over one week it accounted for about **13% of total Claude Code usage**; the task sessions cost the same as using Claude Code directly.

## The problem

1. **Sessions finish quietly.** In Claude Code every task lives in its own session, and I usually run several at once. When one finishes, or stops halfway because it needs me (approve a permission, pick an option, log in, click "next"), there is no clear signal. I open each session to check, and some wait for hours before I notice.
2. **Repeated work starts from zero.** Many tasks are similar: build a report, check a script, make a slide deck. I wanted one fixed session agent per type of work that carries on with the next similar task, with numbered tasks to keep them apart, so each session agent builds up its own SOP and way of working.
3. **Scheduled task results are hard to find.** After a scheduled task runs, its result does not appear in the session list. To read it I have to open the scheduled task, then pick the run for that day. Daily and weekly jobs pile up and I simply stop reading them.

## Why a group chat

A group chat is the simplest way to see a team at a glance: who is working, who is done, who is waiting for you. So I made every Claude Code session report to one group, and made the group the place where I give out work and reply.

## Why you will like it

- **You stop checking sessions; they come to you.** One window tells you what is done, what is still working and what is waiting for you.
- **Nothing new to learn.** It looks and works like the group chats you already use: `@` someone to give work, reply to carry on.
- **The same helper for the same kind of work.** Each session agent keeps its role across tasks, so similar work is done the same way every time. With the [knowledge base method](https://github.com/ShiyuFan0820/ai-work-system/blob/main/HANDOVER.md) it also remembers your corrections.
- **No new AI bill.** It runs on the Claude subscription you already have; only the Coordinator adds a little usage.

## Features

Each feature has an annotated screenshot.

1. **Give out work the way you message a colleague.** Type `@Builder build an invoice parser` and that is it: a numbered session (`#22`) opens with Builder's role already loaded. Every task gets its own number, so five Builder tasks can run at once and `#22 ...` always reaches the right one.

   ![Feature 1](docs/img/02-assign.png)

2. **Know where every task is without opening it.** Ticks under your message move from sent, to received, to working (yellow), to done (green) or waiting for you (red). They work like the read receipts you know from chat apps, so there is nothing new to learn.

   ![Feature 2](docs/img/03-ticks.png)

3. **What needs you jumps out.** Tasks waiting for you are marked red and counted at the top; one click takes you there. "Waiting for you" is counted apart from "done", so the number at the top is your real to-do list.

   ![Feature 3](docs/img/04-waiting.png)

4. **Walk away from your desk.** A Mac banner, and an optional phone push, when a task finishes or needs you. You are only told at the two moments that matter, not on every message.

   ![Feature 4](docs/img/05-notify.png)

5. **Every session agent has a profile, like a team member.** Click an avatar to see all its tasks, newest activity first, each with its latest result. You see what it has done for you this week without scrolling the group.

   ![Feature 5](docs/img/06-agent.png)

6. **A private chat for every task.** Open one task to keep talking to just that session. The group stays a clean overview; the detailed back-and-forth stays in the task's own chat, as you would message a colleague directly.

   ![Feature 6](docs/img/07-task-chat.png)

7. **Hand work over in one click.** Forward a result to another session agent, for example Builder's script to Reviewer. The forwarded message carries its context (which task, what result), so the next session starts informed instead of from zero.

   ![Feature 7](docs/img/08-forward.png)

8. **Paste images and files straight in.** Drop a screenshot or attach a file in the group or a task chat. It goes to the right task's session by itself: no saving to a folder and typing a path.

   ![Feature 8](docs/img/09-files.png)

9. **Approve without switching windows.** When a session asks for a permission, an approval bar appears at the bottom of the window. Permission prompts from every session come to one place, so a task never sits for hours waiting for a click you did not see.

   ![Feature 9](docs/img/10-approve.png)

10. **Scheduled task results come to you.** Every run of a daily, weekly or monthly scheduled task posts its result into the same group. Results arrive like a message from a team member, instead of being buried in a run history.

   ![Feature 10](docs/img/10b-scheduled.png)

11. **Add a new session agent just by chatting.** Tell the Coordinator or G "create a session agent that writes weekly sales reports". It asks you one question at a time (name, what it does, what it hands back), writes the role for you, and the new session agent joins the group by itself. No config files.

   ![Feature 11](docs/img/11-new-agent.png)

## How it works

![How it works](docs/img/architecture.png)

1. You send a message in the group.
2. The coordinator (a Claude session) reads it and either opens a new numbered task session for the session agent you named, or forwards your reply to an existing one.
3. Each task session works on its own and posts a short report to the group at the end of every round, with a status: working, done, waiting for you, or error.
4. The desktop app shows the reports, updates the ticks and the "waiting for you" count, and notifies you.

## How to use it

1. Install SessionHub and open it. The group already has the Coordinator and G. ![Step 1](docs/img/how-1.png)
2. Give your first task: type `@G summarise this PDF` and attach the file. ![Step 2](docs/img/how-2.png)
3. Wait for the report. When a task needs you, it turns red; reply with `#number your reply`, or click the task to chat with it directly. ![Step 3](docs/img/how-3.png)
4. When you notice you keep asking for the same kind of work, ask the Coordinator to create a session agent for it (feature 11). From then on, `@NewAgent` takes those tasks.

## Use it on your phone

Your Mac still does the work; the phone is a window into the group.

1. Install [Tailscale](https://tailscale.com) on your Mac and your phone and sign in to the same account.
2. In SessionHub on your Mac, choose **Menu > Open on phone** to show a QR code. ![QR](docs/img/phone-1.png)
3. Scan it with your phone and type the 6-digit code shown on the phone into your Mac to pair. ![Pair](docs/img/phone-2.png)
4. Optional: add the page to your home screen so it opens like an app.

![Phone](docs/img/phone-3.png)

On the phone you can read the group, give tasks, reply, send images and files, and search. Opening a task's Claude session still happens on the Mac. Your Mac must be on and online.

## Customisation

- Session agents: create them by chatting (feature 11); you can also edit the generated role file later.
- Group rules: one file that sets how reports look and when to notify.

## Notes / Issues recorded

Problems I ran into and how I solved them, for example: sessions started from the side panel or a phone cannot open new sessions, so the app keeps two standby sessions ready.

## Part of a bigger system

SessionHub is where work gets done. It works on its own, but it is one part of [My AI Work System](https://github.com/ShiyuFan0820/ai-work-system):
- **[AI Workbench](https://github.com/ShiyuFan0820/ai-workbench)** keeps the records: results from session agents are saved there, and its scheduled reminders and reviews are posted into this group.
- A **knowledge base method** ([`HANDOVER.md`](https://github.com/ShiyuFan0820/ai-work-system/blob/main/HANDOVER.md)) that your AI follows: a shared handbook every session agent reads first, plus each session agent's own rules learnt from your corrections.

See the [My AI Work System](https://github.com/ShiyuFan0820/ai-work-system) repo for the full architecture and how the parts are managed together.

## Privacy

Everything runs on your own Mac.

**All screenshots, names, tasks and data shown in this README and in the demo are made up for demonstration. They are not real users, clients or work.**

---

<a name="zh"></a>

# SessionHub

[English](#en) | <strong>中文</strong>

给 Claude Code 会话用的群聊。所有会话都回到同一个地方汇报：哪个任务做完了、哪个还在做、哪个在等你，一眼就知道。

它是 [My AI Work System](https://github.com/ShiyuFan0820/ai-work-system#zh) 的一部分，另一部分是 [AI 工作台](https://github.com/ShiyuFan0820/ai-workbench#zh)。

> <strong>状态：</strong> 程序代码正在整理，准备开源。这个仓库现在有完整的说明和截图，代码之后放进来。

> <strong>这不是「多个智能体自动互相聊天」的框架。</strong> 群里每个成员都是由你指挥的 session agent。SessionHub 只是把它们的汇报收进一个群，让你在这里回复、批准和转交工作。

## 什么是 session agent？

平时说的「智能体」，一般指能自己规划、自己行动，甚至不经过你就和别的智能体互相沟通的 AI。这里的成员<strong>不是</strong>这种。

在 SessionHub 里，<strong>session agent（会话智能体）</strong>是：
- <strong>一个角色，不是机器人</strong>：一段简短的角色说明（叫什么、做什么、交付什么），每个新开的 Claude Code 会话开工前先读它；
- <strong>一个任务一个 Claude Code 会话</strong>：你派的每个任务都开一个带编号的会话（比如 `#22`），按这个角色干活；
- <strong>由你指挥</strong>：你派活它才开始，干完到群里汇报，要做决定时停下来等你。session agent 之间不会自己互相聊；工作只有在你或群管家转交时才会从一个传到另一个。

下文统一叫 session agent，避免和平常说的「智能体」混淆。

![主界面](docs/img/zh/00-hero.png)

带标注的导览：![主界面（带标注）](docs/img/zh/01-overview.png)

## 开始之前

- <strong>需要 Claude 订阅（Pro 或 Max，带 Claude Code）</strong>，以及 macOS 上的 Claude 桌面程序。SessionHub 本身不带任何 AI 模型。
- <strong>电脑要一直开着</strong>，SessionHub 和 Claude 桌面程序都要开着。会话在你的 Mac 上跑，电脑睡着了就不会动。想在手机上看，见「在手机上用」一节。
- <strong>装好就能用。</strong> 自带两个成员：负责转话的<strong>群管家</strong>，和通用的 session agent <strong>G</strong>（不需要专人的事都可以交给它）。一开始不用自己建任何 session agent。
- <strong>额外用量：</strong> 群管家本身也是一个 Claude 会话（用 Sonnet）。我自己用了一周，它约占 Claude Code 总用量的 <strong>13%</strong>；干活的任务会话和直接用 Claude Code 一样，不额外多花。

## 要解决的问题

1. <strong>会话做完了没人知道。</strong> Claude Code 里每个任务是一个单独的会话，我常常几个同时跑。做完了、或者中途要我介入（批准权限、选方案、登录、点下一步），都没有明显提醒，只能一个个点进去看，有的等了几个小时才发现。
2. <strong>重复的工作每次从零开始。</strong> 很多工作是同一类：做报表、检查脚本、做演示页。我想每类工作配一个固定的 session agent，下次同类任务接着做，用编号区分不同任务，慢慢沉淀出它自己的 SOP 和工作方法。
3. <strong>定时任务的结果很难查看。</strong> 定时任务跑完，结果不会出现在会话列表里，要先点进定时任务，再选中哪天的那次运行才能看到。每天、每周的任务一多，干脆就不看了。

## 为什么做成群聊

群聊最直观：谁在干活、谁做完了、谁在等你，一眼就看到。所以我让每个 Claude Code 会话都到同一个群里汇报，派活、回复也都在群里。

## 为什么好用

- <strong>不用再一个个点会话，它们自己来找你。</strong> 一个窗口告诉你哪些做完了、哪些还在做、哪些在等你。
- <strong>不用学。</strong> 长得和用起来都像你天天用的群聊：`@` 谁就是派活，回一句就是接着做。
- <strong>同一类活交给同一个帮手。</strong> 每个 session agent 的角色跨任务保持不变，同类工作每次都按同样的方式做；配合知识库管理方法，它还会记住你的纠正。
- <strong>不多花 AI 的钱。</strong> 用的就是你现有的 Claude 订阅，只有群管家多一点用量。

## 功能

每条功能都配了带标注的截图。

1. <strong>像给同事发消息一样派活。</strong>输入 `@小建 写一个发票解析脚本`，就这样：一个带编号的会话（`#22`）打开，小建的角色已经读好。每个任务都有自己的编号，五个小建的任务同时跑，用 `#22 …` 回复也不会串。

   ![功能 1](docs/img/zh/02-assign.png)

2. <strong>不用点进去，就知道每个任务到哪了。</strong>你的消息下面的勾会变：已发出、已收到、在做（黄）、做完（绿）、等你（红）。和聊天软件里的已读勾一样，不用学。

   ![功能 2](docs/img/zh/03-ticks.png)

3. <strong>要你处理的，一眼就看到。</strong>等你的任务标红，顶部计数，点一下跳过去。「等你回复」和「已完成」分开计数，顶部的数字就是你真正要做的事。

   ![功能 3](docs/img/zh/04-waiting.png)

4. <strong>人可以离开电脑。</strong>任务做完或要你处理时，Mac 横幅提醒，可选手机推送。只在最要紧的两个时刻提醒你，不是每条消息都响。

   ![功能 4](docs/img/zh/05-notify.png)

5. <strong>每个 session agent 都有主页，像一个同事。</strong>点头像看它的全部任务，按最近活跃排序，每个任务的最新成果直接能看。它这周帮你做了什么，一眼看完，不用在群里往上翻。

   ![功能 5](docs/img/zh/06-agent.png)

6. <strong>每个任务都有专属聊天框。</strong>点进一个任务，只和这个会话继续聊。群里保持清爽的总览，细节来回放在任务自己的聊天框里，就像私聊同事，不刷屏工作群。

   ![功能 6](docs/img/zh/07-task-chat.png)

7. <strong>一键转交工作。</strong>把结果转给另一个 session agent，比如把小建写的脚本转给小审检查。转过去的消息自带上下文（哪个任务、什么结果），接手的会话一开始就知道情况，不用从零讲。

   ![功能 7](docs/img/zh/08-forward.png)

8. <strong>图片和文件直接粘贴。</strong>在群里或任务聊天框里粘贴截图、加文件。自动送到对应任务的会话，不用先存进文件夹再输路径。

   ![功能 8](docs/img/zh/09-files.png)

9. <strong>不用切窗口就能批准。</strong>会话要权限时，窗口底部出现批准横条。各个会话的权限请求都集中到这里，任务不会因为一个没看到的「允许」干等几个小时。

   ![功能 9](docs/img/zh/10-approve.png)

10. <strong>定时任务的结果主动来找你。</strong>每天、每周、每月的定时任务，每跑一次结果就发到同一个群。结果像同事发来的一条消息，不用再点进运行记录去找。

   ![功能 10](docs/img/zh/10b-scheduled.png)

11. <strong>聊天就能招一个新的 session agent。</strong>对群管家或 G 说「帮我建一个每周写销售报告的 session agent」。它一次问一个问题（叫什么、做什么、交付什么），帮你写好角色说明，新的 session agent 自己进群。不用碰配置文件。

   ![功能 11](docs/img/zh/11-new-agent.png)

## 工作流程

![工作流程](docs/img/zh/architecture.png)

1. 你在群里发一句话。
2. 群管家（一个 Claude 会话）读到后，给你点名的 session agent 开一个带编号的任务会话，或者把你的回复转给已有的会话。
3. 每个任务会话自己干活，每轮结束发一条简短的汇报到群里，带状态：进行中、已完成、等你回复、出错。
4. 桌面程序显示汇报，更新勾、「等你回复」计数，并提醒你。

## 使用方法

1. 安装并打开 SessionHub，群里已经有群管家和 G。 ![第 1 步](docs/img/zh/how-1.png)
2. 派第一个任务：输入 `@G 帮我总结这个 PDF`，附上文件。 ![第 2 步](docs/img/zh/how-2.png)
3. 等汇报。要你处理的任务会变红；用 `#编号 你的话` 回复，或者点进这个任务直接和它聊。 ![第 3 步](docs/img/zh/how-3.png)
4. 发现同一类活总在派时，让群管家给它建一个 session agent（功能 11）。之后这类活直接 `@新的 session agent`。

## 在手机上用

活还是在 Mac 上干，手机只是看群和发话的窗口。

1. Mac 和手机都装 [Tailscale](https://tailscale.com)，登录同一个账号。
2. 在 Mac 上的 SessionHub 里点 <strong>菜单 > 用手机打开</strong>，出现二维码。 ![二维码](docs/img/zh/phone-1.png)
3. 用手机扫码，把手机上显示的 6 位码输进 Mac，配对完成。 ![配对](docs/img/zh/phone-2.png)
4. 可选：把页面加到主屏幕，像 App 一样打开。

![手机](docs/img/zh/phone-3.png)

手机上能看群、派活、回复、发图片和文件、搜索；打开某个任务的 Claude 会话还是要在 Mac 上。Mac 必须开着并联网。

## 整体体系的一部分

SessionHub 是干活的地方，可以单独用，也是 [My AI Work System](https://github.com/ShiyuFan0820/ai-work-system#zh) 的一部分：
- <strong>[AI 工作台](https://github.com/ShiyuFan0820/ai-workbench#zh)</strong>负责记录：session agent 的成果记到那里，它的定时提醒和复盘发到这个群里。
- 一份<strong>知识库管理方法</strong>（[`HANDOVER.md`](https://github.com/ShiyuFan0820/ai-work-system/blob/main/HANDOVER.md)），你的 AI 照着做：建一本每个 session agent 开工前先读的共用手册，每个 session agent 还有从你的纠正里学到的自己的规则。

完整的架构和怎么统一管理，见总仓库 [My AI Work System](https://github.com/ShiyuFan0820/ai-work-system#zh)。

## 隐私

全部在你自己的 Mac 上运行。

<strong>本 README 和演示里出现的所有截图、人名、任务和数据都是为了演示虚构的，不是真实的用户、客户或工作内容。</strong>
