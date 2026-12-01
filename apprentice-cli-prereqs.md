# CLI Demo: Prerequisites

Setup checklist for the AWS/KubeSSH demo.

See also: [macOS laptop setup guide](https://docs.hub.amazon.dev/dev-setup/laptop-macos/)

---

### 1. Amazon permissions groups (already done)

Ellie (`elmakah`) needs these POSIX groups to install Amazon tools. Checked 27-Nov and she already has all of them:

- `source-code-misc` - Amazon Homebrew tap and internal git repos
- `toolbox-users-misc` - Builder Toolbox
- `software` - general Amazon software access
- `apolloop-misc` - deployment tools

Verify: https://permissions.amazon.com/user.mhtml?lookup_user=elmakah

### 2. Xcode Command Line Tools

Needed for git and other build tools. Check if installed:

```bash
xcode-select -p
```

If not found:

```bash
xcode-select --install
```

Follow the prompts. This can take a few minutes.

### 3. Homebrew

Mac package manager. Check if installed:

```bash
which brew
```

If not found, download the `.pkg` installer from https://github.com/Homebrew/brew/releases and run it. After install, check the terminal output for "Next steps" about adding `brew` to your PATH. On Apple Silicon Macs (M1/M2/M3) you may need:

```bash
echo 'export PATH=/opt/homebrew/bin:$PATH' >> ~/.zshrc
source ~/.zshrc
```

Then add Amazon's internal Homebrew tap (needed for some internal tools):

```bash
brew tap amazon/homebrew-amazon ssh://git.amazon.com/pkg/HomebrewAmazon
```

### 4. Midway credentials (mwinit)

Midway is Amazon's identity service. You need a fresh certificate for SSH access and KubeSSH.

Check if `mwinit` is installed:

```bash
which mwinit
```

If not found, it gets installed as part of the Mac setup process. Follow the [macOS laptop setup guide](https://docs.hub.amazon.dev/dev-setup/laptop-macos/) and run `axe init builder-tools` which installs `mwinit` and other Amazon tools. If AxE doesn't work, ask the team for the standalone binary (it lives at `/usr/local/bin/mwinit`).

Then run it. The `-o` flag selects OTP (one-time password) authentication, which you'll need if you don't have a U2F security key plugged in:

```bash
mwinit -o
```

Follow the prompts. The certificate lasts about 20 hours. A cookie is also written to `~/.midway/cookie` which some tools (like Chorus) use for authentication. If in doubt, just run it again.

### 5. Builder Toolbox

Amazon's internal package manager (for `ada`, `cr`, etc.). Check if installed:

```bash
toolbox --version
```

If not found, follow the [Builder Toolbox install guide](https://docs.hub.amazon.dev/builder-toolbox/user-guide/getting-started.html). You need `mwinit` working first (step 4).

### 6. GitHub account

Ellie's GitHub account is https://github.com/elliemak08. She already has access to the `veeqo` org (confirmed from Slack standup).

The demo uses Midway auth (Amazon alias `elmakah`) for console access, not GitHub auth. She's already in `vq-devops-team` which is on the `VEEQO-PREPROD-CONSOLE` hostclass, so no GitHub team changes needed.

### 7. SSH key

You need an SSH key pair. Check if you already have one:

```bash
ls ~/.ssh/id_rsa ~/.ssh/id_ecdsa ~/.ssh/id_ed25519 2>/dev/null
```

If none of those exist, generate an RSA key:

```bash
ssh-keygen -t rsa
```

Accept the defaults (press Enter through the prompts). RSA is the safest choice because `mwinit` signs `~/.ssh/id_rsa.pub` by default. Other key types work but you'd need to pass `-k` to `mwinit` every time.

Then add your public key to GitHub (needed for console host and KubeSSH access):

1. Copy the public key (the `.pub` file):
   ```bash
   cat ~/.ssh/id_rsa.pub
   ```
   (or `id_rsa.pub` / `id_ecdsa.pub` depending on what you generated)
2. Go to https://github.com/settings/keys
3. Click "New SSH key", paste it in, and save

Test it works:

```bash
ssh -T git@github.com
```

You should see "Hi YourUsername! You've successfully authenticated". If it says "permission denied", the key isn't set up correctly.

### 8. ada (AWS credential tool)

`ada` is Amazon's credential tool. Check if it's installed:

```bash
ada --version
```

If not found, install via Toolbox:

```bash
toolbox install ada
```


### 9. kubectl

Check if installed:

```bash
kubectl version --client
```

If not found, install via Homebrew:

```bash
brew install kubectl
```

### 10. AWS CLI

Check if it's installed:

```bash
aws --version
```

If not found, install via Homebrew:

```bash
brew install awscli
```

### 11. VPN

Connect to the VPN before starting the demo. The jump servers and EKS clusters are only reachable from the Amazon network.

### 12. RelayBar (optional, nice to have)

RelayBar is a GUI tool that manages SOCKS tunnels for you. It shows green dots when tunnels are active and handles reconnects automatically. It's not required for this demo (the manual tunnel commands below do the same thing) but it saves you having to manage background SSH processes day-to-day.

Ask Adis or the team for the install instructions. Once installed, configure two tunnels:

| Tunnel | Jump server | Local port |
|---|---|---|
| Preprod | `jump.preprod.veeqo.org` | `8003` |
| Staging | `jump.stage.veeqo.org` | `8004` |

If RelayBar is running and showing green for preprod, skip the manual `ssh -D` tunnel step in the demo doc.

---
