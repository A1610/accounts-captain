# Claude Captain

**Keep all your Claude Code accounts side by side, switch in one click, and see at a glance what Claude is doing.**

Unofficial. Not affiliated with, endorsed by or supported by Anthropic. For Windows.

![Switching accounts, live status and the usage ring](docs/images/demo.gif)

## What it does

- **Switch in one click.** Each VS Code window has its own account. New chats and its terminals use it.
- **Your chats stay.** All accounts show the same chats. Switch, and your open chats are still there, where they were. If Claude Code ties a chat to another login, it offers to continue it in a copy.
- **Outside VS Code too.** In cmd, PowerShell or WSL, type the name of an account, such as `demo1`, and Claude opens with it. Or type `captain` and choose with the arrow keys.
- **An account for a folder.** Pin an account, and that folder always opens with it.
- **Usage in a ring.** The status bar and the sidebar show how much of your 5-hour limit is used, and when it resets. The weekly limit is next to it.
- **Live status.** See when Claude is working, needs your answer, or is done. A soft sound calls you when Claude has waited for a few seconds.
- **Names by themselves.** Accounts are named after their login. You can rename them, or hide all names while you share your screen.

## Get started

1. Install [Claude Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code) and sign in to it as usual.
2. Open **Claude Captain**, the ship's wheel in the activity bar. Your account is already there.
3. Choose **Add account** and sign in to your other account in the browser. Then press **Switch** whenever you want to change.

Live status is off until you press **Turn on**. Claude Captain shows you what it will change first.

## A closer look

### Your accounts, side by side

![The sidebar with two accounts and their usage](docs/images/window.png)

### Switch in one click

Your chats stay where they are, also after a restart of VS Code. If Claude is still working, they follow when it is done.

Claude Code decides whether a chat can go on with another login. When it says that a chat belongs to another sign-in, press **Continue in a copy** in that chat: the copy has all earlier messages and goes on with the account in use. Or switch back to the first account. Claude Captain shows the same, and does not get around it.

When you continue a chat with another account, that account gets the whole chat, and the admins of its organization may be able to read it. If work and private chats must not mix, turn on **Separate Chats** in the settings of VS Code. Each account then shows only its own chats.

![After switching to the account Studio](docs/images/switch.png)

### It calls you when Claude needs an answer

The sidebar and the status bar turn yellow, and one click opens the chat that is waiting.

![Claude needs you](docs/images/needs-you.png)

### Everything in the status bar

Rest the pointer on the ring to see both limits, and to switch without opening the sidebar.

<img src="docs/images/card.png" width="400" alt="The card with both limits">

### The ring tells you where you stand

![Ready, working, needs you, and close to the limit](docs/images/states.png)

| Ring | 5-hour limit used |
|---|---|
| Green | Below 50% |
| Amber | 50% to 79% |
| Red | 80% or more |

### In any terminal

Turn on **Terminals outside VS Code** in the settings. Then just type the name of an account in cmd, PowerShell, WSL or Git Bash. It switches to that account and opens Claude. Or type `captain`, choose with the arrow keys and press Enter.

A switch in VS Code counts for new cmd and PowerShell windows too, also when you type `claude`.

![Choosing an account with the arrow keys](docs/images/terminal.png)

| Type | To |
|---|---|
| `demo1` | Switch to the account Demo 1 and open Claude |
| `demo2` | Switch to the account Demo 2 and open Claude |
| `captain` | Choose an account with the arrow keys |
| `captain list` | See your accounts, their usage and what to type |
| `captain 2` | Open Claude with account 2, only this time |

Words for Claude can follow, as in `demo2 -c`. When you rename an account, its command changes with it. A name that another program already uses is left alone. Use its number then.

### Simple pages

Add an account, choose your settings, look back at what happened, or hide all names while you share your screen.

![Add account, Settings, Activity, and hidden names](docs/images/pages.png)

### Light, dark and three more themes

Clay is the normal look: warm charcoal in a dark VS Code, ivory in a light one. The others are Match VS Code, Lagoon and Paper. High contrast themes are always respected.

![The light look](docs/images/light.png)

![Clay in dark and in light, Match VS Code, and Lagoon](docs/images/themes.png)

## It never touches your login

- Claude Code does every sign-in itself. Claude Captain never reads, copies or stores passwords, tokens or keys.
- It makes no network requests and collects no data. Everything stays on your computer.
- It never saves your messages, Claude's replies, commands or code.
- Usage comes from Claude Code's own `/usage` command, which costs nothing.
- It never switches accounts by itself, also not at a limit. You choose.

Use it only with accounts that belong to you. Anthropic does not allow sharing a login.

## What it changes on your computer

| What | Where |
|---|---|
| A folder for each account you add | `.claude-accounts` in your home folder |
| Live status, if you turn it on | A few hooks in each account's Claude Code `settings.json`. Your own settings stay, and a copy is kept next to the file |
| Terminals outside VS Code, if you turn it on | Small commands (`captain` and one for each account) in a folder of yours that Windows already searches, and the variable `CLAUDE_CONFIG_DIR` of your Windows user |
| The same chats for all accounts, unless you turn on Separate Chats | The folders `projects` and `file-history` of your other accounts become links to those in `.claude`. Their own folders are kept next to them, with the ending `.before-captain`, and come back when you turn on Separate Chats |
| Your normal Claude account | Stays in `.claude`, where it always was |

## Settings

Theme, sound, the level for warnings (70, 80 or 90%), the name in the status bar, hiding names, live status, and terminals outside VS Code. They are behind the sliders at the top of the sidebar. Separate Chats is only in the settings of VS Code: search for `claudeCaptain.separateChats`.

## Good to know

- **For Windows only, for now.** It was tested on Windows 11, with VS Code 1.94 and 1.151 and Claude Code 2.1.358. VS Code windows that are connected to WSL, to another computer or to a container have not been tested.
- Live status needs Claude Code 2.1.335 or newer.
- Each account has its own Claude Code settings, also when the chats are shared.
- To move your open chats, the extensions of that window start again. It takes a few seconds. Files, terminals and text that you have not sent stay. While you debug, it waits until you press **Move Open Chats**. Without live status it cannot see that Claude is working, so it also waits for you if a chat has just changed.
- When you turn on Separate Chats, each account gets its own chats back, and your first account no longer shows them. Chats from the time in between stay with your first account. If two accounts had notes from Claude on the same project, those of the first account count while the chats are shared.
- An account whose settings keep old chats for a shorter or longer time than your first account (`cleanupPeriodDays`) stays separate, so that no chat is removed too soon.
- A terminal that is already open keeps its account. Open a new one after a switch, or type the name of the account.
- **In WSL,** Claude Code has to be installed in that Linux once. You do not sign in again: it uses the same accounts and logins as Windows. It was tested with Kali Linux, also going on with one chat with two accounts. It needs the search path of Windows inside WSL, which is there unless you turned it off.
- Accounts without plan limits, for example with API billing, show no number.
- If you answer Claude late and the command then runs for a long time, "Claude needs you" can stay until the command ends.
- Switching a single window relies on how Claude Code works today. An update of Claude Code could change that.

## Remove it

Uninstall the extension. Its hooks are then taken out of Claude Code's settings, the commands for terminals are removed, and each account gets its own chat folder back. Your accounts and chats stay on your computer, in `.claude-accounts`. Delete that folder if you no longer need them.

## Help

Ask a question in the **Q & A** tab of the Marketplace, or [report a problem on GitHub](https://github.com/A1610/accounts-captain/issues). GitHub holds this page and the reports, not the source code.

Free to use. See the [license](LICENSE.txt). Claude and Claude Code are trademarks of Anthropic.
