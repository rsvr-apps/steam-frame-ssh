# SSH into a Steam Frame

Log into your Steam Frame from your PC. Mainly useful for developing: copy builds over, run them and read their logs without taking the headset off.

The Frame and PC must be on the same Wi-Fi.

## 1. On the Frame (once)

Open **Desktop Mode** → **Konsole** and run:

```sh
sudo passwd $USER
sudo systemctl enable --now sshd
```

The first line sets a password. Remember it.

## 2. On the PC

```sh
ssh steamos@frame.local
```

Enter the password from step 1. You're in.

## 3. Skip the password next time (optional)

On the PC, in PowerShell:

```powershell
ssh-keygen -t ed25519 -N "" -f $env:USERPROFILE\.ssh\frame
Get-Content $env:USERPROFILE\.ssh\frame.pub | ssh steamos@frame.local "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

Now log in with:

```sh
ssh -i ~/.ssh/frame steamos@frame.local
```

## Not working?

- **Timed out:** wake the Frame and check it's on Wi-Fi.
- **`frame.local` not found:** use the Frame's IP instead (on the Frame: `ip -brief addr`).

---

Part of [rsvr-apps](https://github.com/rsvr-apps). MIT or Apache-2.0.
