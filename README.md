# macOS Tahoe 26 Remote Session (Tailscale + VNC)

This is a small, independent GitHub Actions workflow based on the macOS 26 hosted runner. It does **not** call ThyoCloud or download its private bootstrap script.

## What it does

- Requests GitHub's `macos-26` Apple Silicon hosted runner (macOS 26 / Tahoe).
- Enables Apple's built-in Screen Sharing / VNC service.
- Installs Tailscale and joins the tailnet using a repository secret.
- Uploads a short-lived `CONNECT.txt` artifact with the Tailscale IP and VNC password.
- Keeps the job alive for the selected 1–6 hour window.

## Important limitations

- This is a GitHub-hosted CI runner, not a dedicated cloud Mac or a persistent VPS. It is temporary and can be delayed by macOS runner capacity.
- GitHub's standard `macos-26` runner is an M1-class Apple Silicon runner with 3 CPU cores and 7 GB RAM according to GitHub's runner documentation. It is not the 14 GB / 5900 VNC / H.264 ThyoCloud environment shown in the screenshots.
- GitHub Actions is intended for automation and CI. Using hosted runners as an interactive desktop may conflict with GitHub's usage policies or trigger resource-abuse enforcement. Use only if permitted for your account/repository; do not try to evade runner limits or queue controls.
- This workflow provides native macOS Screen Sharing over Tailscale. It does not reproduce ThyoStream's H.264 transport or its control panel.
- It does not install StarDesk. The official StarDesk download page currently advertises macOS v1.0.0, while StarDesk's macOS-host announcement says Mac-host support requires v1.2.0 or later. The official download page does not expose a verifiable direct current DMG link in this project, so the workflow does not guess a package URL. Install a verified compatible StarDesk version manually if you have an official installer; first-run sign-in and macOS privacy permissions may still require interaction.

## Setup

1. Create a GitHub repository and upload the contents of this ZIP (the `.github` folder must be at the repository root).
2. In the repository, open **Settings → Secrets and variables → Actions → New repository secret**.
3. Add a secret named `TAILSCALE_AUTH_KEY` containing a Tailscale auth key. Use an ephemeral, one-off key and restrict it to the intended tailnet/device policy.
4. Open **Actions → macOS Tahoe 26 Remote Session (Tailscale + VNC) → Run workflow**.
5. Choose a duration and run it.
6. When the job reaches **Upload private connection details**, open the run's **Summary → Artifacts** and download `macos-tahoe-connection-...`.
7. On the phone, join the same Tailscale network, open a VNC client, and connect to the Tailscale IP on port `5900` using the VNC password in `CONNECT.txt`.

## Security

- Never paste the Tailscale auth key or VNC password into logs, issues, or chat.
- The artifact contains connection credentials and should be treated as a secret. It expires after one day, but delete it after use.
- Revoke the Tailscale auth key/device after the session if it is no longer needed.
- The workflow does not print passwords to the Actions log.
