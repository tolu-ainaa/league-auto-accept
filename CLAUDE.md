# CLAUDE.md

League Auto Accept: a small Windows desktop app (pure Java 21 + Swing, no dependencies, no build tool) that auto-accepts the League of Legends "Match Found" ready check through the client's local LCU REST API. MIT-licensed public repo; releases are distributed as an Inno Setup installer on GitHub Releases.

## Build / run / package

All scripts are Windows `.bat` files and `cd` to the repo root themselves. Each looks for the JDK on `PATH` first, then falls back to `C:\Program Files\Eclipse Adoptium\jdk-*`.

- `build.bat`: `javac` compiles `src\autoaccept\*.java` into `out\`
- `run.bat`: launches `autoaccept.App` from `out\` with `javaw` (no console, so stdout is invisible; use `java -cp out autoaccept.App` to debug)
- `package.bat`: build, then jar into `build\LeagueAutoAccept.jar`, then `jpackage` app image into `dist\League Auto Accept\`, then Inno Setup (`%LOCALAPPDATA%\Programs\Inno Setup 6\ISCC.exe`) into `dist\LeagueAutoAccept-Setup-<ver>.exe`

`out/`, `build/`, `dist/` and `.claude/` are gitignored. There are no tests or linters. To verify a change, run `build.bat` and then the app; testing the actual accept needs a running League client.

## Source layout

- `src/autoaccept/LcuClient.java`: LCU API access.
  - `discover()` reads `--app-port` and `--remoting-auth-token` from the `LeagueClientUx.exe` command line by shelling out to PowerShell `Get-CimInstance`, because Java's `ProcessHandle` can't read other processes' args on Windows. If that fails it falls back to `C:\Riot Games\League of Legends\lockfile` (`name:pid:port:password:protocol`). It returns `null` when the client isn't available.
  - It uses basic auth `riot:<token>` and a trust-all `SSLContext`. Hostname verification is turned off JVM-wide with the `jdk.internal.httpclient.disableHostnameVerification` system property, set in a static initializer, because the cert is self-signed.
  - `get()` returns the body on 200, otherwise `null`. `post()` returns `true` on any 2xx. Neither ever throws.
- `src/autoaccept/App.java`: the whole UI plus the polling logic.
  - A single daemon `lcu-poller` thread runs `tick()` every second. `tick()` discovers the client and polls `GET /lol-gameflow/v1/gameflow-phase`. On `ReadyCheck` it checks `/lol-matchmaking/v1/ready-check` for `"playerResponse":"None"` and then calls `POST /lol-matchmaking/v1/ready-check/accept`. A `null` phase drops `lcu`, so the next tick rediscovers the client.
  - `tick()` runs off the EDT. All UI updates go through `setStatus()`, which wraps them in `SwingUtilities.invokeLater`. Keep it that way.
  - `setAutoAccept()` is the single source of truth for the on/off state and keeps the window toggle and the tray checkbox in sync.
  - The window is undecorated. The custom title bar handles dragging. The close button (✕) hides the window to the tray and only exits if the tray isn't supported. Exit lives in the tray menu.
  - Custom-painted components: `HextechPanel` (frame), `HexBadge` (pulsing status crystal, animated by a Swing `Timer`), and `HextechToggle`. Colors come from the Hextech palette constants at the top of `App` (`GOLD`, `TEAL`, etc.). Reuse those rather than adding new literals.
  - The window and tray icon are drawn in code (`buildIcon()`). `assets/icon.ico` is used only for the jpackage exe and the installer.

## Conventions and gotchas

- Use only the JDK. `package.bat` gives jpackage a fixed `--add-modules` list (`java.base, java.desktop, java.net.http, jdk.charsets, jdk.crypto.ec, jdk.crypto.mscapi`). If you use an API from another module, add that module to the list, or the installed app will fail even though `run.bat` works.
- JSON is handled with plain string matching (no JSON library). Keep it simple unless parsing really needs to grow.
- **Version bump:** the version is hardcoded in several places. Update all of them together:
  - `package.bat`: `--app-version` and the final `echo`
  - `installer.iss`: `AppVersion` and `OutputBaseFilename`
- The Ko-fi support URL is `App.SUPPORT_URL` (`https://ko-fi.com/tolu_aina`). It is used in the window footer and the tray menu, and it is also linked in `README.md`.
- `docs/screenshot.png` is used by the README. Retake it if the UI changes visibly.
- The installer is per-user (`PrivilegesRequired=lowest`) and not code-signed. The README's SmartScreen note covers this.
- The LCU API is unofficial. Keep the Riot disclaimer in the README.
