# Changelog

Releases are in the [release notes](https://github.com/aaskjer/Slot-Machine-Game/releases).
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [16.4.4] - 2026-12-14

### Changed

- The settings action is 1.0.0, the host block UIFramework 3.0.1's. The window offers UIFramework 3.0.1 on its next
  open. Nothing in your settings changes.
- **The window's layout file has moved.** `uiframework.layout.json`, which keeps the theme and your layout of the
  window, lies in the folder `UIFramework` next to `SMG-Settings.json` now. The window moves it there by itself.
- **An update straight from a version before v16.0.0** starts the window dark: `DarkMode` in the old settings file is
  no longer taken over. The button at the bottom left picks the theme; the settings themselves are read as before.

## [16.4.3] - 2026-11-15

### Changed

- **The settings window speaks French and Brazilian Portuguese too,** beside English, German and Spanish: its
  pages, buttons and dialogs and the settings this game shares with the other chat games. The settings only the
  slot machine has stay in English, or German.
- **Blocked groups and Addicted groups suggest your Streamer.bot groups.** Click into the field and a list shows
  the groups not added yet, narrowed as you type.
- The settings action is 0.3.2, the host block UIFramework 2.0.0's. The window is offered UIFramework 2.0.0 from
  now on; a game on an older settings action stays on 1.9.0. Nothing in your settings changes.

### Fixed

- **The emote pictures no longer hold the window still.** The window asked the game for them on its own thread and
  froze for up to five seconds when the game was busy. Each picture now shows once it has come.
- **The question after the check before saving belongs to the window.** Switched to another window meanwhile, the
  settings window could be clicked and closed with the question still open, and didn't open again until it was
  answered.
- **The Log page's folder button opens `Chat Games\Logs` beside Streamer.bot,** also after an export or import
  in the window. Spins logged in the same second show newest first.
- **The update notice at Streamer.bot's start** takes the next older UIFramework when the newest is damaged, and
  no longer names a UIFramework release you skipped.
- **A UIFramework another game loaded for a newer settings action no longer stops this window,** and a damaged
  download is set aside and offered again also while an older UIFramework runs.

## [16.4.2] - 2026-11-12

### Added

- **aaskjer on Twitch** is back among the links of the About page.
- **What really comes out is back on the Game page.** Its button works out the odds of the settings as they stand,
  from 30,000 test spins: jackpot, win and loss as a bar, and what a bet of 100 comes back as. It went missing
  with 16.1.0.

### Changed

- **The update question says when Streamer.bot needs a restart.** A newer UIFramework can be used at once only
  while none is running in your Streamer.bot; otherwise it takes effect after a restart. The dialog now says which
  of the two it is, and after such a download a note says it again: restart when it suits you, everything goes on
  as before until then.
- **No and Cancel swap places in the update question.** *Yes* takes the new UIFramework, *No* now skips that
  version, and *Cancel*, the X and Esc ask again at the next open. Up to 16.4.1, *No* asked again, and *Cancel* or
  closing the dialog skipped the version for good.
- **A skipped version is skipped in every game** on settings action 0.3.0 or newer. It is kept once, in
  `UIFramework\loader.json` beside Streamer.bot, and so is `"autoUpdate": false`. What a game's
  `uiframework.layout.json` holds is still read, and it is all a game on an older settings action reads.
- **The game action is precompiled on application start**, as 16.4.0 meant it to be: the update notice and the
  custom triggers now come with Streamer.bot's start instead of with the first spin or the first open of the window.
- The settings action is 0.3.1, the host block UIFramework 1.9.0's with the fixes below. Nothing in your settings
  changes.

### Fixed

- **A download GitHub does not deliver is tried three times** before the settings action gives up, also when the
  connection breaks off while the file comes in. Only after the last try does the dialog say the file doesn't match.
- **No answer from the game shows as no answer.** A Try button said "done" and a table showed as empty when the
  game action did not answer, and a game action that ran without answering counted as an empty answer, so a save
  went on as checked.
- **A UIFramework that needs a newer settings action no longer locks the window.** When another game had installed
  one, the update notice loaded it at Streamer.bot's start, and since only one UIFramework runs in a Streamer.bot,
  this window then failed on every open. The game now loads the newest one its settings action fits.
- **A list where a version belongs no longer breaks every open.** `skipVersion` in `loader.json` or the layout
  file, or `minHostStub` in `latest.json`, made the window fail; such a value now counts as missing.
- **An unreadable `UIFramework\loader.json` is not written over.** *No* replaced it with a file holding only the
  skip; now the log says it can't be read, and the skip goes into this game's layout file.
- **A run that a later one took over ends there.** When the game had hung for a minute and answered after all, the
  first run went on to the update dialog and opened the window a second time.
- **Two runs that end together leave the window free.** Neither handed it back, and the next open showed the old
  window without asking the game.
- **A late answer is not taken for the next one.** Every request to the game has a variable of its own.
- **`!SetFreeSlots` and `!EndFreeSlots` leave a damaged settings file alone.** They wrote a file with nothing but
  the Free mode switch in its place, and the damaged one over the `.bak`, so every setting was gone. Now Free mode
  stays as it is and the log says why.
- **The check before saving names the Default bet again**: 0, or below the Minimum or above the Maximum, so that a
  spin without an amount is refused. It also names a Fixed bet outside Minimum and Maximum.
- **Nobody spins for 0.** A viewer with no points could bet 0 with `all`, `random` or a typed 0 while the Minimum
  was 0, and with no bet needed for the Jackpool, win the whole pool. Now they hear that they don't have enough.
- **Free mode spins a "Typed amount" redemption for free.** It was refused and refunded when the viewer had fewer
  points than they typed.
- **Points another action credits during a spin are kept.** The spin now settles on the balance as it is when it
  writes, not as it was when it started; the Jackpool is taken and filled one spin at a time.
- **`StartFreeGame` and `EndFreeGame` from an action of your own read the settings again.** They used those of the
  last spin and could take Free mode for on when the window had turned it off since, or answer in the wrong chat.
- **The log keeps its time on every Windows.** On a system whose time separator is not a colon (Finnish, Danish,
  Indonesian) the Log page found no time in the lines.
- **A message of exactly 500 characters goes out as one** (200 on YouTube); it was cut in two.

## [16.4.1] - 2026-11-12

### Fixed

- **The settings action passes over a UIFramework it is too old for.** Every game in a Streamer.bot shares the
  installed UIFramework.dll. Should a later one need a newer settings action than this game's, the action now
  leaves that file alone and opens the window with an older one that fits, with a line in the log; it used to
  load whatever was newest. (Settings action 0.2.1.)
- **The update notice works with a UIFramework.dll you put in by hand.** A file saved from the browser carries
  Windows' "downloaded from the internet" mark, and the game did not load it: the notice at Streamer.bot's start
  never came. A file damaged since its download is no longer loaded for it.

### Changed

- The host block is UIFramework 1.8.4's. Nothing in your settings changes.

## [16.4.0] - 2026-11-08

### Added

- **Tells you about updates.** Once per Streamer.bot start, about 20 seconds in, one notice names new releases of
  this game, of the other UIFramework games and of UIFramework: in every chat whose broadcaster account is
  connected (Twitch, YouTube, Kick), or as a Windows notification while none is. The links are in Streamer.bot's
  log. *Tell me about updates* on the About page turns it off for this game. The game action is precompiled on
  application start, so the notice starts with Streamer.bot.
- The host block is UIFramework 1.4.0's; the settings window offers the newest UIFramework on its next open.

## [16.3.0] - 2026-11-07

### Added

- **A tour of the settings window.** The first time the window opens, a short tour rings one part after the other
  (the pages, saving, the customise mode) and says what it does; the **?** at the top right shows it again.
- **UIFramework 1.0.0.** Problems the window finds sit behind a red **i** in its header instead of on the About or
  Log page, and *How to play*, *Log* and *About* sit together at the foot of the page list. The settings action
  offers the new framework on its next open.

### Changed

- **Only the fields your setup uses.** *Fixed bet* shows while the channel point bet mode is *Fixed*, and the
  *3 alike*, *4 alike* and *5 alike* payouts only with enough slots to pay them (4, 5, 6); before, they stood
  there greyed out.
- **The settings action is UIFramework's stub 0.2.0.** When the game action hangs, the settings window waits 30
  seconds for its answer, then carries on and can be closed; before, it waited for good. A game that has not
  described itself for a minute no longer locks the settings until Streamer.bot restarts: the next run opens the
  window.
- The host block is UIFramework's current one (1.0.0). It names every type in full, so it no longer depends on the
  action's `using` lines, and it can declare a tour of the window. Nothing changes in the window.

## [16.2.0] - 2026-11-06

### Added

- **Free mode from chat.** `!SetFreeSlots` turns Free mode on and `!EndFreeSlots` turns it off (moderators; two
  new commands in the import, disabled until you enable them). The switch is written into the settings file, so the
  window's pill shows it, and chat gets the new Started and Ended messages (Messages page, Free mode). An action of
  your own can do the same with an Execute C# Method on `StartFreeGame` or `EndFreeGame`.
- **Three more custom triggers.** `SMG: Free Game Start` and `SMG: Free Game End` fire when Free mode is switched;
  `SMG: Spin Free` fires on every free spin, on top of its Win, Loss or Jackpot trigger.

### Changed

- **Emote lists without a name column.** The name of an emote is in its code: a Twitch emote is its name, a Kick
  emote's name follows its ID, a YouTube emoji's name sits between its colons. The weight column is last.
- **YouTube's own emojis.** The YouTube list takes the emojis YouTube's chat has (typed as `:name:`, like
  `:face-purple-rain-drops:`), shows their pictures and starts with ten of them; the fruit emoji of earlier versions
  were only emotes to viewers with BetterTTV. A Unicode emoji still works and shows itself.
- **Kick emotes typed short.** `1730803:emojiRich` is enough; the game sends it as `[emote:1730803:emojiRich]`, the
  form Kick's chat renders (that form still works in the list too). The defaults are the short form.
- Needs UIFramework 0.9.4 or newer for the pictures of YouTube's emojis and of short Kick codes in the window; an
  older DLL shows the lists without those pictures.
- The host block is UIFramework's current one (0.9.10); nothing changes in the window. The window itself, with
  UIFramework 0.9.10, puts the weight column at half width and lets the customise mode place fields side by side.

## [16.1.0] - 2026-11-06

Not released on its own: it went out with 16.2.0.

### Added

- **Custom triggers.** Every settled spin fires `SMG: Spin Win`, `SMG: Spin Loss` or `SMG: Spin Jackpot` (Custom >
  Chat Game > Slot Machine Game) with the spin as arguments: `spinOutcome`, `spinUser`, `spinPlatform`, `spinSlots`,
  `spinBet`, `spinAmount`, `spinPreviousPoints`, `spinNewPoints`, `spinCurrency`, `spinJackpotPoolWon`, `spinFree`.
  `GetLastSpinResult`, run with an Execute C# Method sub-action on the game action, hands the same arguments to any
  other action.
- **Stats per viewer, for a leaderboard of your own.** Every spin updates the viewer's user variables on the platform
  it was made on: `smg_spins`, `smg_wins`, `smg_losses`, `smg_jackpots`, `smg_totalBet`, `smg_totalWon`,
  `smg_totalLost`, `smg_netProfit`, `smg_biggestWin`, `smg_biggestBet`, `smg_poolWon`, `smg_currentStreak`,
  `smg_bestStreak`, `smg_userName`, `smg_firstPlayed`, `smg_lastPlayed`. Free spins count as spins, wins and jackpots
  but move no points.
- **German.** With the window's language set to `de` (the pencil, then *Sprache*), every setting, section, page
  and message of the window reads in German. The help and about pages stay English.

### Changed

- **The settings action is UIFramework's generic stub.** `[SMG] - Settings` carries no layout and no copy of the
  engine any more: the game action declares its window (pages, pills, the log, help and about, the `!slots`
  cooldowns) beside its settings table and answers the window itself (the test spin with the very engine that spins
  in chat, the check before saving, the emote pictures' sources). Needs UIFramework 0.9.2 or newer; the stub
  fetches it.

## [16.0.0] - 2026-11-05

The settings window moved into [UIFramework for streamer.bot](https://github.com/aaskjer/UIFramework-Streamer.bot),
one window shared by all of these chat games. The spin plays exactly as before; what changed is how the settings
are shown and stored.

### Changed

- **One DLL, downloaded on first open.** `[SMG] - Settings` is now a small stub. The first time you open the window
  it asks whether to download `UIFramework.dll` from GitHub (about 200 KB, checked against its published SHA-256)
  or to show the folder it belongs in, `UIFramework\lib\<version>\` next to Streamer.bot. Nothing is fetched
  without that click. When a newer UIFramework is published, opening the window offers it once: *Yes* downloads,
  *No* asks again next time and shows a pill in the header, *Cancel* skips that version.
- **The window is built from the game's own settings table.** The game declares every setting once and answers the
  window's request with it, so the window and the game can never disagree about a key, a default or a range again.
- **The test spin comes out of the game's own engine.** *Try a spin* on the Game page plays one round with the very
  code that spins in chat, from the values as they stand in the window, saved or not: the slots as pictures, and the
  exact chat message. The platform whose emotes spin is picked right there, since a Twitch emote only exists on
  Twitch and a Kick emote only on Kick.
- **The emotes are three lists.** Twitch, YouTube and Kick sit one under the other on the Emotes page, each row an
  emote with its picture, its weight and a name, with *Add row* and *Restore defaults*. Kick emotes are typed as
  `[emote:ID:name]`; Twitch pictures come from Twitch, 7TV, BTTV and FFZ as before.
- **Customise mode.** The pencil at the bottom left lets you rename, reorder, hide and move pages and fields by drag
  and drop or from the context menu, and pick the accent colour. It lives in `uiframework.layout.json` next to
  `SMG-Settings.json` and survives every import of the game.
- `SMG-Settings.json` keys are camelCase now (`useBot`, `minBet`, `matchChance`, `emotesTwitch`), the chances and
  the Addicted cut are stored in percent, and the emotes moved from `PlatformEmotes` to `emotesTwitch`,
  `emotesYoutube` and `emotesKick`. An existing file keeps working: the old names are read through aliases, and the
  first save writes the new ones.
- The cooldown messages use `{seconds}` and `{user}` instead of `{0}` and `{1}`; a text that still has the numbers
  keeps working.
- Light/dark and the rainbow mode live in `uiframework.layout.json` and are shared with every other window built on
  UIFramework. An existing `DarkMode` is taken over on the first open.
- Values typed out of range are pulled back into range when the game reads them, not only when the window saves.
- The footer counts what is unsaved; *Reset page* puts the defaults back on the page in front only; closing the
  window with unsaved changes asks first, from Cancel and from the title bar's X alike; a recompile or shutdown in
  Streamer.bot closes it without asking.
- A save that would not do what it looks like - a minimum bet above the maximum, Free mode off without a points
  variable, the jackpot pool on with a bet of 0 to win it, a smallest emote weight above the largest, channel
  points without a reward ID or with a fixed bet of 0 - lists the problem and asks before saving.
- Payout tiers that cannot come up with the chosen number of slots are greyed out, and the fixed bet only while
  channel points bet a fixed amount.
- A fresh install no longer writes `SMG-Settings.json` on the first spin; the game plays on the defaults until the
  window saves.

### Removed

- The window's own WPF code and update check (about 4,500 lines) left the import; the DLL carries them now.

## [15.0.1] - 2026-10-25

See the [release notes](https://github.com/aaskjer/Slot-Machine-Game/releases/tag/v15.0.1).

[16.4.3]: https://github.com/aaskjer/Slot-Machine-Game/releases/tag/v16.4.3
[16.4.2]: https://github.com/aaskjer/Slot-Machine-Game/releases/tag/v16.4.2
[16.4.1]: https://github.com/aaskjer/Slot-Machine-Game/releases/tag/v16.4.1
[16.4.0]: https://github.com/aaskjer/Slot-Machine-Game/releases/tag/v16.4.0
[16.3.0]: https://github.com/aaskjer/Slot-Machine-Game/releases/tag/v16.3.0
[16.2.0]: https://github.com/aaskjer/Slot-Machine-Game/releases/tag/v16.2.0
[16.1.0]: https://github.com/aaskjer/Slot-Machine-Game/releases/tag/v16.2.0
[16.0.0]: https://github.com/aaskjer/Slot-Machine-Game/releases/tag/v16.0.0
[15.0.1]: https://github.com/aaskjer/Slot-Machine-Game/releases/tag/v15.0.1
