# Quick Start

[العربية](AR-Quick-Start) · Previous: [Installation](EN-Installation) · Next: [Settings and tools](EN-Settings)

Five steps from opening the app to playing your game.

> The screenshots use a test RPCS3 folder with one game (inFAMOUS). Your list will show your own games.

## Step 1: Connect RPCS3

1. Close RPCS3 first. R3Config can't change anything while RPCS3 is open.
2. Click **Browse** at the bottom and pick `rpcs3.exe`.
3. Click **Analyze RPCS3 data**.

![Browse and Analyze buttons at the bottom](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-01-first-run.png)

## Step 2: Pick your game

Your games appear on the left. Click one. You can also search by name or serial.

![Game selected](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-02-game-settings.png)

## Step 3: Pick the settings you want

In **Game settings**, tick the settings you want, then click **Apply settings** and confirm.

![Settings ticked and the Apply settings button](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-02b-settings-selected.png)

- Nothing is ticked for you. You decide.
- See a yellow box? Click **Select database settings** so you don't lose the settings RPCS3 already uses for this game.
- R3Config makes a backup before every change.

## Step 4: Turn on patches (optional)

Open **Patches**, tick the patch you want, then click **Enable** and confirm.

![A patch ticked and the Enable button](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-03b-patches-selected.png)

**Canary patches** and **Artemis Patch** work the same way.

## Step 5: Play, then come back

1. Click **Play Game** on the game's card. It starts the selected game directly, without the RPCS3 window, with your changes applied. After you apply settings, patches or cheats, R3Config also offers to start the game right away.
   You can still start it from RPCS3 yourself instead. If you turned on patches, use **Boot Game** there, not a Save State.
2. When you're done, close RPCS3.
3. Back in R3Config, click **Analyze RPCS3 data** again.

This step reads what happened during your session, such as the game's hash and any crash, so patches and info stay up to date. You'll see it under **Runtime & compatibility**:

![Runtime & compatibility after a session](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-06-runtime.png)

## Want to undo?

Open **Advanced tools → Recovery**, pick a backup, and click **Restore selected backup**.

![Recovery](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-08-adv-recovery.png)

---

Next: **[Settings and tools →](EN-Settings)**
