# Android Hacking Container

## Tools

- apktool
- dex2jar
- jadx (CLI decompiler; headless-friendly)
- mobsf (via official image)

## Quick Start

Create a shared workspace and use the browser-based desktop (noVNC) for both GUI and CLI tools.

```
mkdir -p android/workspace
docker compose build android-desktop-vnc
docker compose up -d android-desktop-vnc
```

Open http://localhost:6080 in your browser, log in with the VNC password (default `changeme`), then open a terminal inside the desktop session.

Inside the desktop terminal you can run:

- `apktool d /work/app.apk -o /work/app_smali` to decode resources/smali
- `dex2jar /work/classes.dex` to produce `/work/classes-dex2jar.jar`
- `jadx -d /work/app_jadx /work/app.apk` to decompile to Java sources
- `jadx-gui /work/app.apk` to use the GUI decompiler

The host folder `android/workspace` is mounted at `/work` inside the container.

## Browser noVNC Desktop (recommended for GUI)

Launch a lightweight Linux desktop in your browser and run `jadx-gui` without XQuartz.

1) Build and start the desktop

```
docker compose build android-desktop-vnc
docker compose up -d android-desktop-vnc
```

2) Open the desktop in a browser

- Go to: http://localhost:6080
- Enter the VNC password (default is `changeme` — change it in `docker-compose.yml`).

3) Run jadx-gui inside the desktop

- Open the terminal in the desktop session and run:
  - `jadx-gui /work/app.apk`
- Shared folder: your host `android/workspace` is mounted at `/work`.

4) Editor inside the desktop (Geany)

- Launch from the desktop shortcut "Geany (non-root)" or from a terminal:
  - `geany-safe /work`
- Use File → Open Folder… and select `/work` to edit your mounted workspace.

Ports
- 6080: noVNC web UI
- 5901: optional direct VNC client (maps to container 5900)

Security notes
- Set a strong `VNC_PASSWORD` before exposing ports to non-local networks.
- Keep the service bound to localhost unless you explicitly need remote access.

## Notes

- `jdgui` is a GUI app and not practical in a headless container. `jadx` provides both CLI and GUI; the image includes CLI for terminal use.
- Java 17 (JRE) is installed for tool compatibility.
