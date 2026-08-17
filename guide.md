# Running TLauncher on Fedora 44 with Java 17

This guide explains how to manually extract a TLauncher `.jar` file in `~/Downloads`, install Eclipse Temurin Java 17 alongside the system Java, and run TLauncher with Java 17.

> **Important:** This guide does not remove or downgrade the Java version already installed on Fedora. Java 25 can remain the system default; Java 17 is used only for TLauncher.

## 0. Download TLauncher

Download the TLauncher JAR from the official site first:

1. Go to [https://tlauncher.org/](https://tlauncher.org/)
2. Click **Download**
3. Select the **Linux** option
4. Click **Show all versions**
5. Click **Direct JAR** for the version you want

This downloads a `TLauncher.jar` file (typically to `~/Downloads`).

## 1. Extract the TLauncher JAR manually

Open Terminal and go to Downloads:

```bash
cd ~/Downloads
```

Check the downloaded file:

```bash
ls
```

For this guide, assume the file is:

```text
TLauncher.jar
```

Create a directory for the extracted launcher:

```bash
mkdir -p TLauncher.v18
```

Extract the JAR:

```bash
cd TLauncher.v18
jar xf ../TLauncher.jar
```

Go back to Downloads:

```bash
cd ~/Downloads
```

The directory should now look approximately like:

```text
~/Downloads/
├── TLauncher.jar
└── TLauncher.v18/
    ├── META-INF/
    └── ...
```

> If your JAR has a different filename, replace `TLauncher.jar` in the commands above with the actual filename.

## 2. Check the installed Java version

Run:

```bash
java -version
```

On Fedora 44, you may see Java 25, for example:

```text
openjdk version "25.x.x"
```

Do not remove it. We will install Java 17 separately.

## 3. Install the Eclipse Temurin repository

Install the Fedora Temurin repository package:

```bash
sudo dnf install adoptium-temurin-java-repository
```

Confirm the installation when prompted.

## 4. Enable the Temurin repository

Check its status:

```bash
dnf repolist --all | grep -i temurin
```

If it says:

```text
adoptium-temurin-java-repository    Adoptium    disabled
```

enable it:

```bash
sudo dnf config-manager setopt adoptium-temurin-java-repository.enabled=1
```

Verify:

```bash
dnf repolist --enabled | grep -i temurin
```

The repository should now appear as enabled.

## 5. Refresh DNF metadata

Run:

```bash
sudo dnf clean all
sudo dnf makecache
```

Wait until the metadata cache has been created successfully.

## 6. Find Java 17

Search for the available Temurin 17 packages:

```bash
dnf list --available 'temurin-17*'
```

You should see packages similar to:

```text
temurin-17-jdk.x86_64
temurin-17-jre.x86_64
temurin-17-jre-headless.x86_64
```

## 7. Install Temurin JDK 17

Install the JDK:

```bash
sudo dnf install temurin-17-jdk
```

Confirm the installation when prompted.

## 8. Verify the Java 17 installation

List the JVM directories:

```bash
ls /usr/lib/jvm/
```

On the tested Fedora 44 setup, Java 17 was installed under:

```text
/usr/lib/jvm/java-17-temurin-jdk
```

Verify it directly:

```bash
/usr/lib/jvm/java-17-temurin-jdk/bin/java -version
```

The output should show Java 17.

For example:

```text
openjdk version "17.0.20"
Eclipse Temurin
```

The exact patch version may be different because package versions can change.

## 9. Run TLauncher with Java 17

First, enter the extracted TLauncher directory:

```bash
cd ~/Downloads/TLauncher.v18
```

Remove the TLauncher starter cache if a previous launch failed:

```bash
rm -rf ~/.tlauncher/starter
```

Then launch TLauncher using Java 17:

```bash
/usr/lib/jvm/java-17-temurin-jdk/bin/java -jar ~/Downloads/TLauncher.v18/TLauncher.jar
```

This explicitly tells TLauncher to use Java 17.

### Why not simply use `java -jar`?

If the system default is Java 25, this:

```bash
java -jar ~/Downloads/TLauncher.v18/TLauncher.jar
```

will use Java 25.

Instead, use the full Java 17 path:

```bash
/usr/lib/jvm/java-17-temurin-jdk/bin/java -jar ~/Downloads/TLauncher.v18/TLauncher.jar
```

This allows Java 25 to remain the system default while TLauncher uses Java 17.

## 10. Optional: Create a convenient launcher command

If you do not want to type the full Java path every time, add an alias.

Open your Bash configuration:

```bash
nano ~/.bashrc
```

Add:

```bash
alias tlauncher='/usr/lib/jvm/java-17-temurin-jdk/bin/java -jar ~/Downloads/TLauncher.v18/TLauncher.jar'
```

Save the file, then reload Bash:

```bash
source ~/.bashrc
```

Now you can launch TLauncher with:

```bash
tlauncher
```

## 11. Optional: Add TLauncher to the application menu (start menu)

Create a `.desktop` file so TLauncher appears in the start menu / app launcher with an icon.

First, copy the TLauncher icon from the JAR to the system icons folder:

```bash
mkdir -p ~/.local/share/icons
unzip -o -j ~/Downloads/TLauncher.v18/TLauncher.jar "tlauncher.png" -d ~/.local/share/icons
cp ~/.local/share/icons/tlauncher.png ~/.local/share/icons/tlauncher.png
```

> If the extract step prints a different filename (e.g. `newTlauncher.png`), copy that one instead:
> `cp ~/.local/share/icons/newTlauncher.png ~/.local/share/icons/tlauncher.png`

Create the desktop entry:

```bash
mkdir -p ~/.local/share/applications
```

```bash
cat > ~/.local/share/applications/tlauncher.desktop << 'EOF'
[Desktop Entry]
Type=Application
Name=TLauncher
Comment=Minecraft launcher (Java 17)
Exec=env -u WAYLAND_DISPLAY /usr/lib/jvm/java-17-temurin-jdk/bin/java -jar /home/USER/Downloads/TLauncher.v18/TLauncher.jar
Terminal=false
Categories=Game;ActionGame;
StartupNotify=true
StartupWMClass=TLauncher
EOF
```

> Replace `USER` in the `Exec=` line with your username (e.g. `naelrudd`).

Make it executable and refresh the menu cache:

```bash
chmod +x ~/.local/share/applications/tlauncher.desktop
kbuildsycoca6 --update   # KDE Plasma
# or:  update-desktop-database ~/.local/share/applications   # GNOME
```

Now press `Super` (Windows key) and type **TLauncher** — it should appear in the start menu. Right-click it to pin to the taskbar.

## Troubleshooting

### `No match for argument: java-17-openjdk`

If this happens:

```text
No match for argument: java-17-openjdk
```

use the Temurin repository method in this guide instead.

### `No match for argument: temurin-17-jdk`

Check whether the repository is enabled:

```bash
dnf repolist --all | grep -i temurin
```

If it is disabled:

```bash
sudo dnf config-manager setopt adoptium-temurin-java-repository.enabled=1
```

Then refresh:

```bash
sudo dnf clean all
sudo dnf makecache
```

Try again:

```bash
dnf list --available 'temurin-17*'
```

### `/opt/jdk-17/bin/java: No such file or directory`

Do not use `/opt/jdk-17` unless you manually installed Java there.

For the installation described in this guide, use:

```bash
/usr/lib/jvm/java-17-temurin-jdk/bin/java
```

### `find` behaves unexpectedly

On some systems, `find` may resolve to another utility such as `fd`.

You do not need `find` for this installation. Simply use:

```bash
ls /usr/lib/jvm/
```

and verify Java 17 with:

```bash
/usr/lib/jvm/java-17-temurin-jdk/bin/java -version
```

### Game crashes: `GLFW error before init: [0x1000C]Wayland: The platform does not provide the window position`

The game fails to initialize its window on Wayland. Fix: launch TLauncher (and the game) through X11/XWayland by clearing `WAYLAND_DISPLAY`:

```bash
env -u WAYLAND_DISPLAY /usr/lib/jvm/java-17-temurin-jdk/bin/java -jar ~/Downloads/TLauncher.v18/TLauncher.jar
```

Or, if you run TLauncher from the start menu (see section 11), use this `Exec=` line instead:

```text
Exec=env -u WAYLAND_DISPLAY /usr/lib/jvm/java-17-temurin-jdk/bin/java -jar /home/USER/Downloads/TLauncher.v18/TLauncher.jar
```

### Game uses the wrong Java version

Check the crash report / game log — if it says `Java Version: 25.0.1, Microsoft`, the game was launched with Java 25, not 17. TLauncher has its own Java settings per version: open TLauncher → **Settings** → **Java** and point it to `/usr/lib/jvm/java-17-temurin-jdk/bin/java` (or let it use the Java 17 you installed in section 7).

### Movement keys (A/S/D) do nothing, but W works and chat typing works

Some builds (e.g. Forge 26.2) bind debug keys (F3+A, F3+D, F3+S, ...) to the same keys as movement. When that happens, movement A/S/D get blocked even though the keys reach the game (typing in chat still works, W still moves).

Fix:

1. In game: `Esc` → **Options** → **Controls**
2. Look in the **Debug** section for keybinds using A/D/S (they appear as conflicts)
3. Either set those debug binds to **Unknown**, or press **Reset Key Binds** at the bottom of the screen
4. Done — test A/D/S movement again

Keys still work in chat but not for movement → debug-key conflict is the usual cause.

### A/S/D keys do nothing for movement on Forge builds (vanilla works)

Known TLauncher bug on this setup: **vanilla 26.2 → A/D/S movement works, Forge 26.2 (patched TLauncher build) → A/D/S dead** for movement. W still works, chat typing still works, keybinds and debug keybinds are all clean — the bug is in the patched Forge build itself.

Confirmed by testing:
- Movement keybind capture shows `A` correctly
- Rebinding Left to `J` works
- Mods disabled → still broken (not a mod issue)
- Debug keybind conflicts cleared → still broken (not a conflict issue)
- Vanilla 26.2 → works

Workarounds:

1. **Rebind movement to working keys** (Forge with mods): Controls → Left → `J`, Right → `K`, Back → `I` (these are unbound in vanilla).
2. **Play vanilla 26.2** instead (no Forge, no mods).
3. **Try Java 17** in TLauncher → Settings → Java → `/usr/lib/jvm/java-17-temurin-jdk/bin/java` (some builds behave differently under Java 17 vs the bundled Java 25).

## Final setup

The resulting setup should look like this:

```text
Fedora 44
│
├── Java 25
│   └── System default
│
└── Eclipse Temurin Java 17
    └── TLauncher
```

You do **not** need to:

- uninstall Java 25
- downgrade Fedora
- change the system Java default
- install Java 17 into `/opt`
- replace the system JVM

TLauncher is simply launched with the Java 17 executable directly.

## Quick install summary

For an already-downloaded and manually extracted TLauncher, the essential commands are:

```bash
sudo dnf install adoptium-temurin-java-repository
```

```bash
sudo dnf config-manager setopt adoptium-temurin-java-repository.enabled=1
```

```bash
sudo dnf clean all
sudo dnf makecache
```

```bash
sudo dnf install temurin-17-jdk
```

```bash
/usr/lib/jvm/java-17-temurin-jdk/bin/java -version
```

Then:

```bash
rm -rf ~/.tlauncher/starter
/usr/lib/jvm/java-17-temurin-jdk/bin/java -jar ~/Downloads/TLauncher.v18/TLauncher.jar
```

