# Settings and tools

[العربية](AR-Settings) · Previous: [Quick Start](EN-Quick-Start) · Next: [Troubleshooting](EN-Troubleshooting)

A quick look at each tab and what it's for.

## Top bar

- **Advanced tools**: backups, diagnostics, updates, and the patch editor.
- **AR / EN**: switch the language.
- The switch next to it: light or dark mode.

## The game's card

The card for the game you picked, above the tabs.

- **Play Game** starts the selected game directly, without the RPCS3 window, with your changes applied.
- After you apply settings, patches or cheats, R3Config also asks whether to start the game now.
- RPCS3 has to be closed first. If it is open you get *"RPCS3 is already running. Close it before launching a game from R3Config."*
- Enabled patches and cheats take effect when the game loads, and R3Config keeps its own changes locked until RPCS3 is closed again.

## Game settings

The settings recommended for your game. Tick what you want, then click **Apply settings**.

![Game settings](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-02-game-settings.png)

- The line at the top tells you where RPCS3 gets this game's settings right now.
- Notes from the RPCS3 Wiki are under the list. **Show details and English original** shows the full text.
- **Restore Defaults** removes the Wiki settings R3Config added for this game.

## Patches

Official RPCS3 patches for your game. Tick, then click **Enable**.

![Patches](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-03b-patches-selected.png)

- **Disable** turns a patch off again.
- **Update official patches** opens RPCS3 so you can update its patch list.

## Canary patches

Experimental community patches. They only work if they match your exact copy of the game.

![Canary patches](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-04-canary.png)

See **Hash needed**? Click **Launch game to verify**. R3Config starts the game, waits one minute, closes RPCS3, and saves your game's fingerprint. Then the patches can be enabled.

## Artemis Patch

Cheat codes for your game.

![Artemis Patch](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-05-artemis.png)

- Some codes say **Requires:**, so they need another code turned on too.
- **Code options** has **Select all**, **Clear selection**, and **NCL cheats**.

## Runtime & compatibility

Info from your last RPCS3 session: build, GPU, system, and any problems in the log.

![Runtime & compatibility](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-06-runtime.png)

RPCS3 keeps a log for the last session only, so check this right after you play.

## Advanced tools

### H-Canary editor

Make your own patches. Click **Create New Patch** and follow the steps.

![H-Canary editor](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-07-adv-hcanary.png)

### Recovery

All your backups. You can restore one, delete one, or delete the old ones (the newest 10 are kept).

![Recovery](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-08-adv-recovery.png)

### Diagnostics

Paths and the session log. **Copy log** copies it, so you can paste it when you ask for help.

![Diagnostics](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-09-adv-diagnostics.png)

### Data updates

Keeps the recommendations up to date from official RPCS3 sources. It's on by default and checks once a day. Untick it if you don't want that, and use **Check now** whenever you like.

![Data updates](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-10-adv-data-updates.png)

It only downloads public RPCS3 data. It doesn't send your game list, and it doesn't change your settings by itself.

<details>
<summary>For the curious: which files does R3Config touch?</summary>

Paths are inside your RPCS3 folder.

| File | What happens |
| --- | --- |
| `patches\patch.yml` | Read only, never changed |
| `config\patch_config.yml` | Patches are turned on and off here |
| `config\custom_configs\config_<SERIAL>.yml` | The game's own settings |
| `patches\imported_patch.yml` | Canary and H-Canary patches |
| `patches\<TITLE_ID>_patch.yml` | Artemis codes for one game |
| `config\R3Bkp\` | Backups |

Game files are never changed.

</details>

---

Next: **[Troubleshooting →](EN-Troubleshooting)**
