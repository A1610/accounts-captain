# Claude Captain

**Keep all your Claude Code accounts side by side, switch in one click, and see at a glance what Claude is doing.**

Unofficial. Not affiliated with, endorsed by or supported by Anthropic. For Windows.

![Switching accounts, live status and the usage ring](docs/images/demo.gif)

## What it does

- **Switch in one click.** Each VS Code window has its own account. New chats and terminals use it, and open chats stay on the account they started with.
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

New chats in this window use the other account. Open chats stay where they are.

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
| Your normal Claude account | Stays in `.claude`, where it always was |

## Settings

Theme, sound, the level for warnings (70, 80 or 90%), the name in the status bar, and hiding names. They are behind the sliders at the top of the sidebar.

## Good to know

- **For Windows only, for now.** It was tested on Windows 11, with VS Code 1.94 and 1.151 and Claude Code 2.1.354. Remote windows, WSL and containers have not been tested.
- Live status needs Claude Code 2.1.335 or newer.
- Each account has its own chats and its own Claude Code settings, so a chat cannot move to another account.
- Accounts without plan limits, for example with API billing, show no number.
- If you answer Claude late and the command then runs for a long time, "Claude needs you" can stay until the command ends.
- Switching a single window relies on how Claude Code works today. An update of Claude Code could change that.

## Remove it

Uninstall the extension. Its hooks are then taken out of Claude Code's settings. Your accounts and chats stay on your computer, in `.claude-accounts`. Delete that folder if you no longer need them.

## Help

Ask a question in the **Q & A** tab of the Marketplace, or [report a problem on GitHub](https://github.com/A1610/accounts-captain/issues). GitHub holds this page and the reports, not the source code.

Free to use. See the [license](LICENSE.txt). Claude and Claude Code are trademarks of Anthropic.
