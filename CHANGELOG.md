# Changelog

## 0.15.3

- **Fixed: Claude asking you to sign in again.** Whenever Claude's login files looked mixed up, Claude Switch rewrote them in `~/.claude` in the background. This often happened when Claude in a window with its own account wrote that account's details there. If Claude was refreshing the login at that moment, the tokens written back were ones Anthropic had just retired, and Claude signed out. Now Claude Switch writes to `~/.claude` only when you switch. It goes by the tokens there to tell which account Claude uses, whatever account details lie next to them. Picking the account that is already active puts its details back, and only those.
- Fixed: since 0.15.1, a switch could leave behind the newest tokens of the account it switched away from when Claude's CLI couldn't confirm whose they were. That account then needed a new sign-in. A switch now saves them unless they are known to be another account's.
- Fixed: a usage card could show numbers that didn't match what Claude said, for example 47% while Claude said the 5-hour limit was reached. Usage checks ran every few seconds after Claude replied, and Anthropic refuses requests that come that often, so the numbers stopped updating. Each account is now checked at most once a minute, and within a minute after Claude replies. Claude Code itself reuses usage numbers for a minute. `claudeSwitch.usageCheckSeconds` below 60 now counts as 60.
- A usage check of an account that no window uses now borrows its saved login only while the access token is good for 15 more minutes, so Claude never refreshes it outside its usual place. After that, that account's numbers wait until a window uses it.
- When Claude said a login belongs to an account you haven't saved, the error now names that account and suggests signing in again or adding it, instead of "Claude's tokens and account info don't match".

## 0.15.2

- **Keep an account as the one it is really signed in to.** When a sign-in, say after a login expired, picked another account in the browser, the account's card says **Wrong account**, "Signed in as …". Besides **Sign in again**, it now offers **Keep as …**: Claude is asked whose the login is, and the saved account becomes that one, under the same name and colour.
- Signing in again to an account and choosing another one in the browser now asks whether to make the saved account that one, or to add it as a new account. Before, it was added as a new account without asking.
- **Remove** is on the **This window** card too, next to **Edit**, and every account can be removed. A window that used the removed account goes back to the default account. Removing the default account leaves Claude signed in to it; Claude Switch only stops saving it.

## 0.15.1

- **Claude Switch now checks whose a login is.** Newer Claude Code versions no longer name the organization in a login's tokens, and that was how Claude Switch told logins apart. Since then, several things could go wrong with windows on different accounts: a login of another account, signed in to from a window, was saved as that window's account without notice; usage was shown under the wrong account; and Claude in one window could leave `~/.claude` unusable for the others, with "Claude's tokens and account info don't match". Now each usage check asks Claude whose login it was given, and:
  - New tokens are saved into an account only once Claude has confirmed they are that account's. A switch asks Claude at once rather than leave a refreshed login behind.
  - An account whose login turns out to be another account's says so on its card, **Wrong account**, "Signed in as …", with **Sign in again**, and keeps none of that account's usage.
  - Usage numbers go to the account whose login was used, and to no other.
  - `~/.claude` is judged by its tokens: when Claude in a window writes its account's details there, the default account's are put back, also when that window's account isn't saved in Claude Switch.

## 0.15.0

- **Every account's usage stays current.** Before, only the account a window uses was checked on a timer; the others showed their numbers from when they were last used, often days old. Now your other saved accounts are checked every 10 minutes too (`claudeSwitch.otherAccountsUsageCheckMinutes`; `0` turns it off), and within seconds after Claude replies on one. An account that no window uses gets its saved login lent to the check, in Claude Switch's own folder, for the few seconds the check takes; a token Claude refreshes meanwhile is saved back. Accounts whose saved login expired are skipped.
- A usage check that fails now slows down the checks of that account only, not of all of them, and the Activity log names the account.

## 0.14.3

- Fixed: Claude in a window with its own account wrote that account's details into the shared `~/.claude.json`, next to the default account's tokens. Every window then said "Claude's tokens and account info don't match" and refused to switch until you signed in again. Claude Switch now puts the default account's details back by itself, within a second. Other mix-ups, such as an old login written back, are still reported.
- Fixed: the same error when a Claude still running on an account that has a login folder of its own (one started while that account was the default, or `claude` run outside VS Code) saved that account's tokens into `~/.claude`. Meanwhile, new conversations in windows on the default account ran on the other account. Claude Switch now puts the default account's tokens back, keeps the stray ones in a backup, and says in the Activity log which account's Claude to close.
- Fixed: after **Switch All Windows** in the instant modes, a rewritten `oauthAccount` that Claude Switch had already put back could still bring up a "Claude's login was overwritten" warning.
- Fixed: usage checks left temporary files behind in Claude Switch's storage folder, about 10 MB over a month on one computer. When a check failed, Claude Switch stopped Claude's CLI at once, often while it was still saving its settings. Claude's CLI now exits by itself, and files left behind before are deleted at the next check.
- Fixed: a failed usage check only said "Claude did not return the usage". The Activity log now gives the reason Claude gave.

## 0.14.2

- The Marketplace lists the extension as **Claude Switch - Account per Window**: another extension already has the name Claude Switch. Inside VS Code it is still called Claude Switch.
- Fixed: clicking the **Switch** label that appears on an account when you point at it did nothing, nor did clicking just left of it, so it took a second click elsewhere on the account to switch. The whole account now switches, apart from its Edit and Remove buttons.
- The question before switching this window now appears as soon as you click, instead of up to a second later, and the account list dims at once to show the click landed. Claude's login files are checked in the background while you read it, so **Switch and reload** doesn't wait for them either. Nothing changes unless that check passes.
- Fixed: two windows could hold the switch lock at once. When the lock was released at the moment another window found it taken, that window deleted the lock a third window had just taken, so a switch could run alongside a usage check, folder update or another switch.
- Fixed: on Windows, a switch could fail with "EPERM: operation not permitted" when another window was releasing the switch lock at that moment. It now waits its turn. Usage checks and refreshes no longer log this error or slow down because of it.
- Fixed: a usage check that found a switch running waited a full `claudeSwitch.usageCheckSeconds` before trying again. It now tries again within seconds.
- Fixed: **Re-capture Current Login** did not update this window's card and the status bar until the next refresh, or at all with `claudeSwitch.autoRefreshSeconds` at `0`.
- Fixed: a folder added to the workspace while the window was open did not count as this window's. Claude replying in it was taken for the default account, and the wrong account's usage was checked.
- Fixed: typing in a box in the tab, the caret jumped to the end whenever the tab updated, for example when a usage check finished.
- Fixed: a sign-in code typed but not submitted came back in the next **Add Account**.
- Fixed: `claudeSwitch.claudePath` set to a bare name such as `claude` did not find an npm-installed Claude Code CLI on Windows. Bare names are now looked up on PATH.

## 0.14.1

- The Marketplace lists the extension as just **Claude Switch**. Its description still says it is not affiliated with Anthropic.

## 0.14.0

- **One name everywhere.** Settings, commands and the tab now go by Claude Switch inside too, under `claudeSwitch.*`, as do the files Claude Switch makes. Nothing to do on your part:
  - Your saved accounts, backups and each project's account carry over.
  - Settings you changed move to the new names the first time this version starts. VS Code lets no extension remove settings it no longer declares, so the old entries stay in `settings.json`, greyed out and unused; you can delete them.
  - Keybindings you made for Claude Switch's commands keep working.
  - If you moved the Accounts view elsewhere in VS Code, it is back in its own tab in the activity bar.

Bug fixes:

- Fixed: a window could give the default account a login folder too, so one login was in two places and one copy could sign the other out. It happened when the default account changed after the window last looked, for example during the confirmation before a switch, or in another window at the same moment. Login folders now go by the login in `~/.claude` at the time they change.
- Fixed: switching only this window while Claude's login files disagreed (tokens of one account next to another's details) could copy the default account into a login folder. Claude Switch now says what is wrong and switches nothing; **Switch All Windows** still works.
- Fixed: **Switch All Windows** and **Restore Last Backup** saved the account's newest tokens from its login folder, and removed the folder, in separate steps. A Claude that refreshed the login in between left `~/.claude` with a refresh token that no longer worked. Both now happen in the switch itself.
- Fixed: **Restore Last Backup** replaced a login that isn't saved in Claude Switch without backing it up, so it was lost. It is now backed up first, and restoring again brings it back.
- Fixed: a window that held the switch lock for longer than 2 minutes deleted the lock another window had taken over since, so two switches could run at once.
- Fixed: a refresh asked for while another was running, for example right after a switch, could show what the files held before the switch. Two refreshes could also update this window's account at the same time, which right after VS Code started could ask for a reload that wasn't needed.
- Fixed: errors from **Sign in again** on an expired account, **Switch now** after adding one, signing in in a terminal, a write-back check and the checks when a window starts went unreported. They now show in the tab.
- Fixed: on Linux, WSL and Remote SSH, watching for Claude's replies made Node walk and watch every file under `~/.claude`, which could make VS Code slow to start and use up the system's file watches. Claude Switch now watches only `~/.claude/projects`, with one watch per project folder on Linux.
- Fixed: a sign-in folder from an Add Account that a closing or reloading window did not finish stayed in the temp folder, with any tokens in it. Claude Switch now deletes such folders when it starts, once they are half an hour old, including ones older versions left.
- Fixed: a failed write could leave a temporary file next to a Claude file.
- Fixed: the Accounts view kept the listeners of every earlier copy of itself each time it was hidden and shown.
- Development: **Run Extension (sandbox Claude folder)** now also uses a VS Code profile folder of its own. Before, it showed and changed the accounts saved in your real VS Code, so **Remove All Saved Data** there removed them. It also works on Linux and macOS now.

## 0.13.0

- **Every window shows the same usage at the same time.** Windows without the focus now show what the focused window found within a second, from memory, without reading any files.
- **The account that replied is the one checked.** When Claude replies in another window, the window you are in checks that window's account, with its login: a conversation's project folder tells which window, and so which account, replied.
- Windows that chose their account before this version record their project folders as soon as they start.
- Usage checks no longer need the Claude Switch tab to be open, so the status bar's numbers stay current too. Only the focused window checks, so there are no duplicate checks.

## 0.12.0

- **Usage follows your use.** Claude Switch checks usage a few seconds after Claude replies, in any window, instead of on a fixed timer: once a reply has finished, or every 10 seconds during a long one, and never two checks within 5 seconds. It notices replies by watching for changes to Claude Code's conversation files under `~/.claude/projects`, without reading them.
- While Claude is idle, usage is checked every minute again (`claudeSwitch.usageCheckSeconds`, now 60 by default), to catch usage on claude.ai or another computer. Fewer requests overall, and none while you are not using Claude.

## 0.11.3

- The tab and status bar re-read the login every second (`claudeSwitch.autoRefreshSeconds`, now 1 by default), so a switch in another window or a `/login` shows within a second. These are local file reads.
- Reset countdowns and "Updated … ago" update every second.
- A switch in another window is noticed within a second, and a terminal sign-in is picked up within a second.
- Usage checks stay at most every 10 seconds: each one starts the Claude CLI and asks Anthropic, which takes a few seconds.

## 0.11.2

- Usage is checked every 10 seconds instead of every minute (`claudeSwitch.usageCheckSeconds`, now 10 by default and at least 10). Each check gets fresh numbers: Claude Switch clears the ones the CLI saved in the check's own settings folder, which it would otherwise reuse for a minute.
- After a failed usage check, for example when Anthropic limits requests, the next one waits longer: 30 seconds, doubling up to 10 minutes.

## 0.11.1

Bug fixes and polish.

- Fixed: while the default login could not be read for a moment, Claude Switch could give the default account a login folder too, so the same login was in two places and one copy could sign the other out.
- Fixed: Restore Last Backup put back the backup's tokens even when the account had been used since and its refresh token replaced, which signed out windows on the default account. It now restores the newest tokens.
- Fixed: signing in again to an account that a window uses with its own login folder left that folder on the old, possibly expired, login.
- Fixed: an instant switch removed the login folder that the window's open conversations still used, so a token they refreshed could be lost. A folder that no window uses now stays a day.
- Fixed: "Switch again" after a Switch All Windows that did not stick switched only the current window.
- Fixed: a change of the default account in another window asked windows with their own account to reload. Windows whose login did move now ask to reload in every switch mode.
- Fixed: Switch All Windows could report a failure after the switch itself had worked.
- Fixed: with `CLAUDE_SECURESTORAGE_CONFIG_DIR` set by you, switching changed a login file Claude does not read. It now switches the login in that folder.
- Fixed: a window's account choice older than 30 days came back after a restart and switched the window a few seconds later.
- Fixed: after a failed sign-in, Add account did nothing until the error was dismissed.
- Fixed: errors from clicks in the tab, such as saving an edit to an account another window had just removed, went unreported. They now show in the tab.
- Fixed: usage checks only ran as often as auto-refresh; they now follow `claudeSwitch.usageCheckSeconds` on their own.
- Fixed: the loading screen could stay up if a reload was cancelled. The status bar's Reload button now restarts extensions only, in that mode.
- Keyboard and screen readers: focus stays where it was when the tab updates and returns after a dialog closes; notices are read out once; each account row has a proper button, with Edit and Remove beside it.
- An expired account shows **Sign in again** instead of suggesting `/login`, which in a window with its own account would mix up the shared account details.
- "Last used" now counts switching a single window.
- Clearer wording: the note under this window's account for every kind of default login, Restore Last Backup, the reload banner, settings descriptions, and a new Troubleshooting section in the README.
- The status bar says Claude Switch is loading until the first check is done, and a loading screen that takes long suggests what to do.
- The Accounts view has an icon, for when it is moved to another part of VS Code.
- README: a Highlights section, and new pictures of the tab, two windows on different accounts, the Edit account dialog, the loading screen and the sign-in card.

## 0.11.0

- **Each VS Code window can use its own Claude account.** Clicking an account switches only the window you are in; other windows keep theirs. Each workspace remembers its account. Claude Code in that window, and its terminals, read the account's login from a folder of its own (through `CLAUDE_SECURESTORAGE_CONFIG_DIR`), while settings, history and MCP servers stay shared in `~/.claude`.
- Each login lives in exactly one place, so two copies can never sign each other out: the default account's in `~/.claude`, every other account's that a window uses in its own folder, which goes away when no window uses it.
- New **Switch All Windows** (right-click an account, or the **⋯** menu): the old behaviour, which changes the default login in `~/.claude` and puts every window back on it.
- The tab's top section is now **This window**, and says which account other windows use by default when this window has its own.
- Usage checks run with a settings folder of their own per account, so each window shows its own account's numbers; Claude Code's shared usage cache is ignored while windows use different accounts, because Claude labels it with the default account.
- Claude Switch now starts with VS Code, before Claude Code, so a window's Claude starts on the window's account.
- Add Account and its terminal fallback ignore the window's login folder, so a new sign-in never lands in it.
- A loading screen while VS Code starts or the window reloads after a switch: a spinner in the middle of the tab, with what is happening below it, such as "Switching to Work…". The tab no longer shows the previous account until the extension catches up, or "signed out" for a moment.
- Fixed: in a narrow sidebar, an estimated renewal date's "estimated" tag could stick out of the card.

## 0.10.1

Bug fixes.

- Fixed: an account's new name or colour could be lost, or take a while to show, when it was saved while Claude Switch was updating usage in the background. Saved data is now written one change at a time and checked afterwards, and nothing is written when nothing changed.
- Fixed: a window that reloaded while it held the switch lock, for example during a usage check, blocked switching in every window for 2 minutes. A lock whose window is gone is now taken over at once.
- Fixed: in the instant modes, an older conversation writing back only its tokens made the tab re-check the login files about once a second, without saying why. It now warns once.
- Fixed: in the instant modes, switching in another window could show a false "login changed back" warning, and a newly opened window could say the last switch "did not stick".
- Fixed: **Show Log** from the Command Palette opened the accounts page instead of the log when the tab had been hidden.
- Fixed: the account list was greyed out during any background task, such as a terminal sign-in; now only while switching. Two tasks running at once no longer clear each other's progress banner.
- Fixed: clicking **Add account** twice could start two sign-ins, leaving one running out of sight.
- Fixed: on Windows, Add Account and usage checks could not start an npm-installed `claude` when the Claude Code extension's own CLI was missing.
- Fixed: "Last used" counted 24-hour periods, so an account used this morning could show "yesterday".
- The pencil button's tooltip says **Edit** rather than Rename.

## 0.10.0

- New setting `claudeSwitch.switchMode` chooses what happens after a switch: `reloadWindow` (default, as before), `restartExtensions` (restart extensions only, a few seconds), or one of two instant modes that restart nothing: `newConversation` opens a new Claude Code conversation on the new account, and `instant` doesn't. In the instant modes, conversations that were already open keep the previous account until you start a new one.
- After an instant switch, Claude Switch watches for older conversations writing the previous login back. It quietly repairs a rewritten `oauthAccount`, and warns you, with a **Switch again** button, if the whole old login comes back.
- Clicking accounts repeatedly no longer starts one switch per click. While a switch runs, the account list is greyed out and further clicks are ignored. A notice that repeats replaces the one showing instead of stacking.
- Usage is up to date. Once a minute, while the tab is open, Claude Switch asks Claude Code's own CLI for the current usage, as Claude Code's Account & Usage panel does, instead of waiting for Claude Code to save it. Claude Switch still makes no network requests and never handles your token. New setting `claudeSwitch.usageCheckSeconds` (default 60, `0` turns it off). After a switch, the new account's usage is checked right away.
- A limit that resets within the hour shows a countdown, such as "Resets in 23 minutes", instead of the clock time. It counts down while the tab is open.
- Usage bars turn yellow from 70% and red from 80% (were 75% and 90%), for an earlier warning.
- A switch now waits a few seconds for another window's switch or a usage check to finish, instead of failing.
- **Edit** (the pencil button, formerly Rename) changes an account's avatar colour as well as its name. Pick one of 12 colours, with a live preview.
- Notices now appear at the bottom of the tab, newest lowest, like VS Code's own notifications. They float over the tab, so nothing else moves when one appears.
- Fixed: after adding the account Claude was already signed in to, the log said "Kept the saved login … because it is newer than the live one" every 10 seconds. It now says it once, and auto-refresh no longer takes the switch lock for it.

## 0.9.0

- Everything now happens inside the Claude Switch tab. Name boxes, confirmations, account choices, progress and messages appear in the tab instead of VS Code input boxes, pick lists, dialogs and notifications. Press Escape to cancel a dialog.
- Saving the first account happens in the tab. The tab shows the current login with a **Save** button, and its icon shows a badge until the login is saved; there is no pop-up anymore.
- The status bar and **Switch Account** in the Command Palette open the tab, which is the account picker.
- Answers from the tab are checked again before Claude Switch uses them.

## 0.8.3

- README: added an Install section with a screenshot of the Extensions view, and a screenshot of the sign-in card.

## 0.8.2

- Fixed the layout in narrow sidebars. The sign-in card's Submit button no longer sticks out of the card; it moves under the code box when there isn't room. Long email addresses are shortened or wrapped instead of widening the cards. Checked at widths from 220 to 600 pixels.

## 0.8.1

- README: added a screenshot of the Claude Switch tab.

## 0.8.0

- First Marketplace release, published as `wattanun42.claude-switch-accounts` under the MIT license.
- Renamed to **Claude Switch** (unofficial). The tab, commands ("Claude Switch: Switch Account"), status bar, Output channel and messages all use the new name. Settings and saved accounts are unchanged.

## 0.7.1

- The log link is now a full-width **Activity log** button. It shows the entry count, plus a yellow or red dot for warnings or errors you haven't seen.
- Redesigned log page:
  - the entry count and start time in the header
  - filter chips (All, Info, Warnings, Errors) with counts
  - entries grouped by day on a timeline with coloured dots
  - account names in bold, and times shown as "7:06 PM · 1 minute ago"
  - a friendlier empty state

## 0.7.0

- Auto-refresh: while the window is focused, the tab and status bar re-read the login and Claude Code's usage numbers every 10 seconds. Change the interval with `claudeSwitch.autoRefreshSeconds`, or set it to `0` to turn it off. These are local file reads only, and the view redraws only when something changed.
- Removed text the tab didn't need:
  - the "Unofficial" badge and the footer disclaimer
  - the "Restore last backup" link (the command is still in the Command Palette and the ⋯ menu)
  - "via Claude Code"
  - the sign-in card's long hint
  - the log page's description and duplicate "Back" link

## 0.6.0

- **Show Log** now opens an activity log page in the Claude Switch tab instead of the Output panel. Entries are newest first, with info, warning and error markers, plus **Copy**, **Clear** and **Open in Output panel** buttons. The command, the footer link and the "Show Log" buttons on error messages all open it.
- Facebook blue replaces the multi-colour gradient: in the accents, the active account's outline, plan badges, sign-in steps and the logo. Dark themes use Facebook's lighter dark-mode blue.
- Usage bars are blue, then yellow when nearly full (75%) and red when almost full (90%).

## 0.5.2

- Each account under "Switch to" is now a card with its own background and border. The border lights up on hover and is amber for accounts whose sign-in has expired.
- Hover buttons sit beside the account name, so they no longer cover the usage lines.

## 0.5.1

- Accounts under "Switch to" now show every limit (session and weekly) with its reset time, how old the numbers are, and the renewal date. Before, they showed only the weekly percentage.

## 0.5.0

- Usage meters on the active account for the 5-hour session and weekly limits, with reset times. They come from Claude Code's own `/usage` cache, with no network calls.
- Other accounts show their usage from when they were last active.
- Each account shows its plan (Pro, Max 20x, Team and so on) and its renewal date. The date is estimated for Pro and Max, shows "Billed by your organization" for Team and Enterprise, and you can set the exact date with **Set date**. A **Billing** link opens the claude.ai billing page.
- The status bar tooltip shows the active account's usage.
- The view now fades in only when it first opens, and refreshes relative times every minute.

## 0.4.0

- Redesigned the Claude Switch tab as a custom view:
  - A welcome page with an **Add account** button.
  - The active account in a highlighted card, and other accounts with coloured avatars and one-click switching.
  - A step-by-step sign-in card with a box for pasting the code.
  - Banners for reloads and errors.
- New logo, extension icon and activity bar icon.
- Right-click an account in the view to rename or remove it.

## 0.3.0

- Add Account signs in through your browser instead of a terminal. It runs `claude auth login` in the background, and the Claude Switch tab offers to open or copy the sign-in link, paste a code, or cancel.
- Signing in again to an expired account pre-fills its email.
- The old `claudeCommand` setting is replaced by `claudeSwitch.claudePath`. By default, Claude Switch uses the CLI bundled with the Claude Code extension.

## 0.2.0

- New Claude Switch tab in the activity bar. Click an account to switch to it, or hover for buttons to switch, rename or remove it.
- The tab shows a badge when an account needs a new sign-in or the window needs a reload.
- New commands: Save Current Login and Refresh.

## 0.1.0

- First version: switch, add, rename and remove accounts, re-capture the current login, restore the last backup, and remove all saved data.
- Status bar shows the active account and flags expired logins.
- Switches validate the result and roll back on any failure. Other windows are prompted to reload.
