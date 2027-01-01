# Changelog

## 1.4.1

- Corrected: Claude Code can refuse to go on with a chat that was started with another login. Claude Captain now says so, and points to **Continue in a copy** in the chat
- Switching to another account and back while Claude is working: a chat that was opened in between no longer stays with the other account, and its account page no longer shows the other email
- A chat that stopped no longer hides that Claude is working in another one, and is forgotten after half an hour
- When Claude goes on by itself after a reply, the ring shows it
- Separate Chats: the first account no longer shows the chats that came from other accounts
- Accounts that keep old chats for a different time than the first one stay separate, so that no chat is removed too soon
- Live status: all windows know at once when it is turned on or off, and one account that cannot be connected no longer stops the others
- A sign-in that worked is kept, also when Claude Code does not answer right after it
- The alert for a limit never names the reset time of another limit
- Hidden names stay hidden in the sign-in terminal and in the question about terminals
- The copy of your Claude Code settings is always the one without our changes
- With chats in the side bar, a switch restarts the extensions only when a chat is open
- Folders with their own account are remembered when terminals outside VS Code are turned off and on

## 1.4.0

- Your chats stay when you switch. All accounts show the same chats, and open chats continue with the new account within seconds, also after a restart of VS Code
- When you continue a chat with another account, that account gets the whole chat. If chats must not mix, turn on `claudeCaptain.separateChats` in the settings of VS Code. Each account then has its own chats, as before
- Two terminals that start in the same second no longer mix up their accounts

## 1.3.0

- Type the name of an account in a terminal, for example `demo1`. It switches to that account and opens Claude
- Type `captain` and choose an account with the arrow keys
- Both also work in WSL and Git Bash. In WSL, Claude Code uses the logins of Windows, so you do not sign in again
- A switch in a terminal shows in the settings of the sidebar straight away, and chats in WSL can show their status

## 1.1.0

- Terminals outside VS Code: new cmd and PowerShell windows can follow the switch. Turn it on in the settings
- The `captain` command: open Claude with any account, and see all accounts and their usage in a terminal

## 1.0.2

- A new icon: a cream ship's wheel on terracotta

## 1.0.1

The first release.

- Several Claude Code accounts side by side, with their own chats and settings
- One click to switch, for each window, in chats and terminals
- An account for a folder
- A ring for the 5-hour limit in the status bar and the sidebar, with the weekly limit and the reset times
- Live status: working, needs you, done or stopped, with a soft sound
- Warnings close to a limit, at a limit and after a reset
- Four themes, high contrast, keyboard and screen reader support
