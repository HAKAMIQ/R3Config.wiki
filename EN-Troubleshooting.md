# Troubleshooting

[العربية](AR-Troubleshooting) · Previous: [Settings and tools](EN-Settings)

## Windows says "Windows protected your PC"

That's because the app isn't code-signed. Check the file first ([Installation, step 2](EN-Installation)). If it matches, click **More info**, then **Run anyway**.

## "R3Config is already running"

It's already open. Find the open window, or close it and start again.

## The Analyze button is grey

You haven't picked RPCS3 yet. Click **Browse** and select `rpcs3.exe` itself, not just the folder.

![Browse and Analyze](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-01-first-run.png)

## My games don't show up

- Make sure your games show up inside RPCS3 first.
- Close RPCS3 and click **Analyze RPCS3 data** again.
- Want to see every game R3Config knows? Untick **Only show games found in RPCS3**.

## "Changes are unavailable while RPCS3 is running"

Close RPCS3 completely, then try again.

## A Canary patch says "Hash needed"

R3Config doesn't know your game's fingerprint yet. Click **Launch game to verify**, or play the game once, close RPCS3, and analyze again.

![Hash needed and Launch game to verify](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-04-canary.png)

## A patch says "Hash mismatch" or "Available for another version"

That patch was made for a different copy or version of the game, so R3Config won't turn it on.

## Patches don't seem to work

Start the game with **Boot Game**, not straight from a Save State. Then load your save from inside the game.

## I want my old settings back

Open **Advanced tools → Recovery**, pick the backup from before the change, and click **Restore selected backup**. Close RPCS3 first.

![Recovery](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-08-adv-recovery.png)

## Data updates says the RPCS3 Wiki is "Blocked"

That's normal for now. The RPCS3 Wiki blocks automatic requests, so Wiki notes don't update yet. The other sources still work.

## Play Game says RPCS3 is already running

Close RPCS3 and press it again. R3Config never starts a second RPCS3, and it changes nothing while one is open. If a window is stuck, end `rpcs3.exe` in Task Manager.

## Play Game is grey

Pick a game first, and make sure `rpcs3.exe` is chosen in the main window. The button belongs to the selected game, so nothing selected means nothing to start.

## Still stuck?

1. Open **Advanced tools → Diagnostics** and click **Copy log**.
2. [Open an issue](https://github.com/HAKAMIQ/R3Config/issues) and paste the log. Tell us the game, what you did, and what happened.

![Copy log in Diagnostics](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-09-adv-diagnostics.png)

Known limits of this version: [`KL.md`](https://github.com/HAKAMIQ/R3Config/blob/main/KL.md).
