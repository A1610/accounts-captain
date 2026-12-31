# Changelog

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
