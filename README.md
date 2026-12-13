# Old Wolf: GTA VI on PC with an old GPU (RX 580)

**Old Wolf** is a free Windows launcher that runs your own copy of the Xbox Series version of GTA VI on a PC, tuned for older graphics cards like the **AMD Radeon RX 580 8 GB**. You click **Play**, it starts the game with the right settings.

It is built on **Simo's fork of [VIctory](https://github.com/Marvisak/VIctory)**, the Xbox Series runtime by Marvisak and contributors.

> [!WARNING]
> **Experimental.** Expect low fps (about 10-18), slow first minutes, missing textures and possible GPU freezes. **Save your work before you play.**

> [!IMPORTANT]
> **No game files are included and none ever will be.** You need your own legally owned copy of the game files.

---

## This fork: RX 5700 XT + Ryzen 5 3600 tuning

This fork of [bymsec/victory-rx580](https://github.com/bymsec/victory-rx580) is tuned and tested on an **RX 5700 XT 8 GB, Ryzen 5 3600 (6 cores / 12 threads), 32 GB RAM**, run as:

```
pwsh -NoProfile -ExecutionPolicy Bypass -File rx580\run_rx580.ps1 -GameDir "<game folder>" -Sound -Output 1280x720
```

### What changed and what it measured

| Commit | Change | Effect on the test PC |
|---|---|---|
| `e4e9717` | The game's memory in 2 MiB sections (`SECTION_MB=2`, from [upstream PR #3177](https://github.com/Marvisak/VIctory/pull/3177)) | The game's page-mapping calls fell from 351-436 to 69-72 ms a second (unmap 113-133 -> 17 us), the worst second from 2.2 to 0.4 s, and time under 10 fps in cutscenes from 25 to 15 s. In play, cutscene models (the alligator in the boat mission) were seen arriving in time. |
| `94570c0` | Room for 1 GiB of title buffers on the card (`CARD_BUFFERS_MB=1024`, was 512 on 8 GB cards) | The CPU snapshot of buffers shaders write fell from 115 MB to 15 MB a frame and frame preparing from 60 to 34 ms. Idle in the prison cell: **12.8 -> 16.0 real fps**. Normal play now 16-25 real fps (48-60 shown with frame generation). |
| `3c281f8` | Frame generation pauses below 7 real fps (`IGPU_FG_MIN_FPS=7`; the mod menu's `fg_min_fps` overrides) | Below ~7 real fps the made frames came out speckled (hands and pistol in the robbery flashback). Paused there they are clean. |
| `7dc37f7` | Frame generation detects camera cuts at 8% mean luma change (was 22%) | Cuts between alike-lit cutscene shots were blended into one torn picture. Now the real frame is repeated on a cut. |
| `505cc91` | Early depth on | No torn blocks on heads in front of windows |
| `e79cc1d` | Load-time draws are never dropped while their pipeline is still being made | Faces no longer load without skin in about half of all launches |
| `8812be7`, `2be6b30` | The indoor "brown veil" pass is skipped from boot | No brown haze indoors |
| `365d891` | RX 5700 XT settings: fog/cloud skip fix, whole faces, same-card 3x frame generation | |
| `1a94953` | Hang guard logs every unfinished command list with its queue | A GPU hang names the queue and list it stopped in |

Settings tried and **kept as they were**, because they measured worse or the same: `MAP_THREADS` auto/8 (1 is best), `THIN_THREADS` 6 (4 is best), `TEXTURE_STAGE_MS=20`, `WAIT_RESIDENT=0` (worse, and it can lose the device), `ASIDE_THREADS=2`, `UPLOAD_RESIDENT=1`, `CARD_ROOM_FOR_BUFFERS=1` (within noise).

### Known limits

- **Cutscene cuts still dip, now for about 15 s in 5 min of play below 10 real fps (was 25 s).** Measured before the 2 MiB sections: about 21% of a stalled frame was translating the game's command lists, about 19% the game's `XMemMapPhysicalPages` calls queuing on one lock (Windows serialises `MapViewOfFile3` / `UnmapViewOfFile2` against every protection change in the process; the sections cut that 5-6x), 8% the texture pass, and only about 13% the game's own code.
- **What is left in a cutscene stall is the game's own work (traced after the 2 MiB sections):** the title's threads wait on each other (188 s of 271 s of waits in 40 stalled frames) far more than on the emulator (about 4 s on submission, under 1 s on streaming and mapping), and the list-translation threads sit idle about half the time waiting for the title. The console gives the game 7-8 cores; a 6-core Ryzen 5 3600 shares its cores with the emulator. Tried with no gain: `STREAM_LOW=1`, `DSTORAGE_WORKERS=6`, `TITLE_HIGHEST=0`. ReVIctory's `THIN_SPLIT` was not ported: it splits one large list, and this game sends about 200 small lists a frame.
- Moving edges show a slight frame-generation smear at 16-20 real fps.
- Resolution does not change fps here (1080p ran as fast as 720p): the CPU is the limit.

### Diagnostics

Build the diagnostics flavour next to the normal one, and copy the Agility SDK beside it:

```
cargo build --release -p victory --features diagnostics --target-dir target-diag
xcopy /e /i target\release\D3D12 target-diag\release\D3D12
```

Run it through the normal script with `-Exe target-diag\release\victory.exe`. **`run_rx580.ps1` clears every `VICTORY_*` variable it does not set itself**, so pass switches with `-Set KEY=VALUE,KEY=VALUE` (no commas inside a value).

| What | How |
|---|---|
| **Timeline of a few frames** (every thread's spans, waits and who woke them, card timestamps) | `-Set "TIMELINE=C:\path\cut.json,TIMELINE_AT=150,TIMELINE_FRAMES=40"`: from the first present 150 s after start, 40 frames. Writes a Chrome trace (open in Perfetto or `chrome://tracing`) and `cut.txt`, a summary of what each frame's present waited on. |
| **Screenshots of presented frames** | `-Set "CAPTURE=C:\path\frames"`. A file named `now` dropped into that folder captures the 3rd and 4th frames after it is seen. `DUMP_TARGETS` also reads back 1D and 3D targets. |
| **GPU hangs** | On by default in every build. After a hang, search the log for `hang guard: lists not finished, by queue`. |
| **Per-frame costs** | The normal log already prints, every 5 s: fps and ms per frame with preparing / GPU / copying-back split, `shader writes looked for on the CPU per frame` (snapshot MB), `host copies in the card's memory`, `new memory waited for` and `new card memory waited for until it is mapped`. |

---

## 1. What you need

| | |
|---|---|
| **Game files** | Your own copy of the Xbox Series game folder. It must contain `game_scarlett_master.exe`. |
| **Windows** | Windows 10 or 11, 64-bit |
| **RAM** | **32 GB.** The game uses 20-23 GB. 16 GB is not enough. |
| **Page file** | **On, on an SSD.** The game commits about 32 GB, so RAM + page file should be at least 40 GB: leave it on *System managed*, or with 16-24 GB RAM set a fixed page file of 24 GB or more. Too small a page file closes the game with an out-of-memory error. The launcher checks it. |
| **Graphics card** | Tested on AMD Radeon RX 580 8 GB only. Other DirectX 12 cards may work, nothing promised. Keep your GPU driver up to date. |
| **Disk space** | About 2 GB free on the C: drive (shader cache + saves) |
| **.NET 8 Desktop Runtime** | Free from Microsoft, see step 2 |

---

## 2. Install, step by step

**Step 1: Download Old Wolf**

Go to **[Releases](https://github.com/bymsec/victory-rx580/releases)**, take the newest version at the top and download `OldWolf-rx580-simo.zip` (under *Assets*).

**Step 2: Install .NET 8 Desktop Runtime** (once)

Open [dotnet.microsoft.com/download/dotnet/8.0](https://dotnet.microsoft.com/download/dotnet/8.0). In the **.NET Desktop Runtime** row, click **x64** under *Windows*, then run the installer. Skip this if you already have it: Old Wolf tells you if it is missing.

**Step 3: Unzip**

Right-click the zip, choose **Extract All...**, pick a normal folder like `C:\Games\OldWolf`.
Do **not** run it from inside the zip, and do not put it in `Program Files`.

**Step 4: Start `OldWolf.exe`**

Double-click `OldWolf.exe` in the folder you extracted.
- If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. The launcher is not signed, that is why.
- Do **not** use *Run as administrator*.

**Step 5: Pick your game folder**

Click **Select** (in the Advanced view: **Browse**) and choose the folder that has `game_scarlett_master.exe` in it. You should see **"Game files verified"**. The button then says **Change**, in case you want to pick another folder later.

**Step 6: Click Prepare** (only the first time)

This translates the game's shaders for your PC. It takes a while (step 1 alone was about 6.5 minutes on our PC) and runs at low priority. Wait until both steps are done.

**Step 7: Click Play**

The game window opens. The first start takes longer than later ones.

> [!NOTE]
> **The first 10-20 minutes are slow** (around 3 fps, hair or objects can be missing). The game is still building graphics pipelines. It gets better and stays better on the next starts.

---

## 3. In the game: the mod menu

The mod menu opens with the game. With it you turn effects on/off **while playing** to trade looks for fps.

Works with or without a number pad:

| No number pad | Number pad | Does |
|---|---|---|
| **0** (top row) or **F8** | **Numpad 0** (or **Insert**) | Show / hide the menu |
| **Arrow up / down** | **Numpad 8 / 2** | Move up / down |
| **Arrow left / right** | **Numpad 4 / 6** | Change the value |
| **Enter** | **Numpad 5** | Select |
| **Tab** (next) or **Page Up / Page Down** | **Numpad 7 / 9** | Previous / next page |

**Mouse** (when the game is not holding the mouse; F1 or middle click frees it): click a tab to change the page, click ON/OFF to switch it, left click a value to raise it and right click to lower it, or scroll over a row. Clicks on the menu do not reach the game.

While the menu is open these keys go to the menu, not the game (close it to use the arrows and Enter in the game again).

Do not see it? Click once into the game window and make sure no other mod menu is open. The menu can be switched to Turkish on the Tools page.

---

## 4. Launcher settings

**Basic** view (default): set **Quality** to **Balanced** (default) or **Performance** (smaller window, more fps) and press Play. Fine for most people.

**Advanced** view (button at the top) has more options. These apply when the game starts, not while it runs:

| Setting | What it does |
|---|---|
| **Sun shadows** | On by default. Off can give a bit more fps outdoors, but the game looks flat. |
| **Output resolution** | Window size: 1280x720 (default), 1664x936, 1920x1080 |
| **Upscaler: Title 2/3 (Default)** | The game's own upscaler at 2/3 size. Fastest, use this. |
| **Upscaler: Title Native (1.0x)** | Full size, sharper, slower |
| **Upscaler: FSR Quality (0.67x)** | AMD FSR. Always runs at 1920x1080 (the only size the game's FSR accepts). Much slower on an RX 580. |
| **Memory watchdog** | On by default: closes the game before your RAM runs out, so Windows does not freeze. You can turn it off (a warning asks first), but then the whole PC can freeze and need a hard reset. Only for 32 GB+ RAM with nothing important open. Prepare always keeps it on. |

---

## 5. Problems and fixes

| Problem | Fix |
|---|---|
| "Windows protected your PC" | **More info** -> **Run anyway** |
| Asks for .NET / does not open | Install the **.NET 8 Desktop Runtime x64** (step 2) |
| Game files not verified | In step 5 pick the folder that **directly** contains that file, not its parent |
| Very low fps at the start, missing hair | Normal for the first 10-20 minutes, see the note in step 7 |
| Game closes by itself after a while | Old Wolf's memory guard closed it to stop Windows from freezing (above 27 GB used or under 1.5 GB free RAM). Close the browser and other big programs. If you have lots of RAM you can turn the watchdog off in the Advanced view, at your own risk. |
| Black screen / picture freezes / screen flickers and the game dies | GPU hang (the driver resets). Restart the game. If it happens again and again, reboot the PC. |
| Freezes in the prison scene of **New Game** | Known problem on RX 580. Save often; loading an existing save skips that scene. |
| Crash while loading with FSR | Switch the upscaler back to **Title 2/3 (Default)** |
| Mod menu does not appear | Num Lock on, click into the game window, close any other mod menu |

**Still stuck?** Click **Logs** in the launcher, take the newest `run.log`, and open an [issue](https://github.com/bymsec/victory-rx580/issues) with your GPU, RAM and what happened. This is a hobby project: no promises on fixes.

---

## 6. Where your files are / uninstall

Nothing is written into your game folder.

| What | Where |
|---|---|
| Saves | `%LOCALAPPDATA%\OldWolf\data-simo` |
| Shader cache | `%LOCALAPPDATA%\OldWolf\cache-simo` |
| Launcher settings and logs | `%LOCALAPPDATA%\OldWolf` |
| Mod menu settings | `%LOCALAPPDATA%\victory-rx580` |

To open these, press **Win + R**, type `%LOCALAPPDATA%` and press Enter.
**Uninstall:** delete the Old Wolf folder, then `%LOCALAPPDATA%\OldWolf` (this deletes your saves too) and `%LOCALAPPDATA%\victory-rx580`.

---

## Credits

- **Simo**: the runtime is Simo's fork of VIctory; the main work is Simo's
- **[VIctory](https://github.com/Marvisak/VIctory)**: Xbox Series runtime by Marvisak and contributors
- **[Biskwit/VIctory-reloaded](https://github.com/Biskwit/VIctory-reloaded)**: submit-thread speedups
- **[ToLIManl/VIctory-Hydra](https://github.com/ToLIManl/VIctory-Hydra)**: quality patch ideas and addresses
- Skip lists partly from Dathinel/victory-4gb and vix0e0e/VIctory-LITE
- RX 580 settings, mod menu and the Old Wolf launcher: bymsec

## Linux

Old Wolf is Windows only. For Linux (Proton) there is a community guide: **[LINUX_GUIDE.md](LINUX_GUIDE.md)** (not tested by us).

## For developers

Technical notes, measurements and all `VICTORY_*` switches: **[rx580/NOTES.md](rx580/NOTES.md)**. Build with `cargo build --release -p victory`, run with `rx580/run_rx580.ps1`.

## License

**GPL-3.0-or-later**, see [LICENSE](LICENSE). The source of every released `victory.exe` is in this repository (each release names its commit).
