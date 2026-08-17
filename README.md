# TLauncher on Fedora 44 with Java 17

Guide: run TLauncher on Fedora 44 using Eclipse Temurin Java 17, **without** touching system default Java 25.

## Download TLauncher

1. Go to [https://tlauncher.org/](https://tlauncher.org/)
2. Click **Download** → select **Linux** → click **Show all versions** → click **Direct JAR**

JAR lands in `~/Downloads`.

## TL;DR

```bash
# 1. Add Temurin repo
sudo dnf install adoptium-temurin-java-repository
sudo dnf config-manager setopt adoptium-temurin-java-repository.enabled=1
sudo dnf clean all && sudo dnf makecache

# 2. Install Java 17
sudo dnf install temurin-17-jdk

# 3. Verify
/usr/lib/jvm/java-17-temurin-jdk/bin/java -version

# 4. Run TLauncher
rm -rf ~/.tlauncher/starter
/usr/lib/jvm/java-17-temurin-jdk/bin/java -jar ~/Downloads/TLauncher.v18/TLauncher.jar
```

## Why Java 17 explicitly?

Fedora 44 ships Java 25 as default. TLauncher needs Java 17. This guide installs Java 17 **alongside**, and launches TLauncher via the full Java 17 binary path — system Java stays untouched.

```text
Fedora 44
│
├── Java 25          (system default — untouched)
└── Temurin Java 17  (used only by TLauncher)
```

You do **not** need to uninstall Java 25, downgrade Fedora, change default Java, or touch `/opt`.

## Full guide

Step-by-step walkthrough with troubleshooting:

- [`guide.md`](./guide.md) — extraction, installation, launch, troubleshooting
- [`player-guide.md`](./player-guide.md) — real-world setup: version matrix (vanilla/Forge/Fabric), mod stack, shader status, mod configs, gotchas

## Troubleshooting quick reference

| Problem | Fix |
|---|---|
| `No match for argument: java-17-openjdk` | Use Temurin repo method (this guide) |
| `No match for argument: temurin-17-jdk` | Enable repo: `sudo dnf config-manager setopt adoptium-temurin-java-repository.enabled=1`, then `dnf clean all && dnf makecache` |
| `/opt/jdk-17/bin/java: No such file or directory` | Use `/usr/lib/jvm/java-17-temurin-jdk/bin/java` instead |
| `find` misbehaves (resolves to `fd`) | Not needed; use `ls /usr/lib/jvm/` |
| Crash: `[0x1000C]Wayland: The platform does not provide the window position` | Launch with `env -u WAYLAND_DISPLAY java ...` (see [guide.md](./guide.md#game-crashes-glfw-error-before-init-0x1000cwayland-the-platform-does-not-provide-the-window-position)) |
| A/S/D don't move (W works, chat works) | Debug keybind conflict — Controls → Debug section → set conflicting binds to Unknown, or Reset Key Binds (see [guide.md](./guide.md#movement-keys-asd-do-nothing-but-w-works-and-chat-typing-works)) |

## Optional: alias

```bash
echo "alias tlauncher='/usr/lib/jvm/java-17-temurin-jdk/bin/java -jar ~/Downloads/TLauncher.v18/TLauncher.jar'" >> ~/.bashrc
source ~/.bashrc
tlauncher
```

## Optional: start menu shortcut

Full instructions in [`guide.md`](./guide.md#11-optional-add-tlauncher-to-the-application-menu-start-menu) — creates `~/.local/share/applications/tlauncher.desktop` + icon, so TLauncher shows up in the app launcher with one click.

## Environment tested

- Fedora 44
- TLauncher extracted manually to `~/Downloads/TLauncher.v18/`
- Temurin JDK 17 (`java-17-temurin-jdk`)
