# SSH into a Steam Frame

A short guide to reaching your Steam Frame from a PC over SSH, so you can
copy files to it, run commands and read its logs. Written while building
apps for the Frame; it should work for any Frame on SteamOS.

You need the Frame and the PC on the same network.

## 1. Turn on SSH on the Frame (once)

SteamOS has SSH installed but switched off. On the Frame, open
**Desktop Mode** and then **Konsole**, and run:

```sh
sudo passwd $USER                  # set a password if you never did
sudo systemctl enable --now sshd   # start SSH now and at every boot
```

Check it's listening:

```sh
ss -tln | grep :22
```

## 2. Find the Frame on your network

The user on the Frame is **`steamos`** (not `deck` like on the Steam Deck).

The Frame announces itself as **`frame.local`**, so from the PC this
usually just works:

```sh
ping frame.local
```

If it doesn't, find its address on the Frame with `ip -brief addr show`
and use that instead of `frame.local` below.

## 3. Log in once with the password

```sh
ssh steamos@frame.local
```

Type the password you set in step 1. If that works, you're in.

## 4. Use a key so you don't type the password every time

On the PC, make a key just for the Frame and put its public half on the
Frame (you type the password one last time):

**PowerShell**

```powershell
ssh-keygen -t ed25519 -N "" -f $env:USERPROFILE\.ssh\frame
Get-Content $env:USERPROFILE\.ssh\frame.pub | ssh steamos@frame.local "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
```

**Git Bash, Linux or macOS**

```sh
ssh-keygen -t ed25519 -N "" -f ~/.ssh/frame
ssh-copy-id -i ~/.ssh/frame.pub steamos@frame.local
```

Then add this to `~/.ssh/config` on the PC (create the file if it's not
there):

```
Host frame
    HostName frame.local
    User steamos
    IdentityFile ~/.ssh/frame
```

From now on `ssh frame` logs you straight in.

## Handy after that

```sh
scp myfile frame:~/            # copy a file to the Frame
scp frame:~/some.log .         # copy a file back
ssh frame "journalctl --user -n 50"   # read recent logs
```

WinSCP or FileZilla work too: protocol **SFTP**, host `frame.local`, user
`steamos`, and your key file.

## Good to know

- **The system part of SteamOS is read-only.** Keep your own files in
  your home folder (`~`). To change system folders you'd have to run
  `sudo steamos-readonly disable` first and `enable` after, and a SteamOS
  update overwrites them again anyway.
- **`sudo` over SSH** asks for the same password. In scripts you can pass
  it with `echo <password> | sudo -S <command>`, but it's better not to
  keep passwords in scripts.
- **A Frame that's asleep doesn't answer.** If `ssh frame` times out,
  wake the headset and check it's on Wi-Fi.

## When it doesn't work

- **`Connection timed out`**: the Frame is asleep, on another network, or
  SSH isn't on (step 1).
- **`Permission denied (publickey,password)`** with the key: the key isn't
  in `~/.ssh/authorized_keys` on the Frame, or the permissions are too
  loose. On the Frame: `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys`.
- **The password is refused**: `passwd` doesn't show what you type, so a
  typo is easy. Set it again with `sudo passwd $USER` on the Frame.
- **`frame.local` isn't found**: use the Frame's IP address instead
  (step 2).

---

Part of [rsvr-apps](https://github.com/rsvr-apps). Free to copy and
adapt: MIT or Apache-2.0, like the apps.
