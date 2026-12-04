# Personal Configs

Cross-platform development configs managed with symlinks, plus a hardened
Linux VM for running coding agents on a Mac.

| Path | Purpose |
| --- | --- |
| `shell/`, `starship/`, `mise/`, `herdr/` | Shell, prompt, tool-version and herdr configs. Linked by [Config links](#config-links). |
| `tmux/`, `omp/` | tmux and omp configs. |
| `services/` | Local Postgres/Redis stack. See [`services/README.md`](services/README.md). |
| `sandbox/omp/lima.yaml` | Lima VM template. See [Coding sandbox](#coding-sandbox-apple-silicon). |

## Config links

Run every command from the repo root. `ln -sfn` **replaces** an existing target
without asking, so back up first.

### macOS / Linux

```sh
repo="$PWD"
mkdir -p ~/.config/mise ~/.config/herdr
# Back up real files (symlinks are safe to replace).
[ -e ~/.zshrc ] && [ ! -L ~/.zshrc ] && mv ~/.zshrc ~/.zshrc.bak
ln -sfn "$repo/shell/.zshrc" ~/.zshrc
ln -sfn "$repo/starship/starship.toml" ~/.config/starship.toml
ln -sfn "$repo/mise/config.toml" ~/.config/mise/config.toml
ln -sfn "$repo/herdr/config.toml" ~/.config/herdr/config.toml
```

### Windows (Git Bash)

```sh
repo="$PWD"
mkdir -p ~/.config/mise
[ -e ~/.bashrc ] && [ ! -L ~/.bashrc ] && mv ~/.bashrc ~/.bashrc.bak
ln -sfn "$repo/shell/windows.bashrc" ~/.bashrc
ln -sfn "$repo/starship/starship.toml" ~/.config/starship.toml
ln -sfn "$repo/mise/config.toml" ~/.config/mise/config.toml
```

Windows symlinks require Developer Mode or elevated permissions. The shell
configs target Bash and zsh.

Open a new shell, then verify. The output must show `->` into this repo:

```sh
ls -l ~/.config/starship.toml
```

## Coding sandbox (Apple Silicon)

A Linux VM on your Mac, made with [Lima](https://lima-vm.io). Coding agents
(omp) run inside it as a low-privilege user named `agent`. The VM has no access
to your Mac's files and a restricted network, so a misbehaving agent cannot
reach your Mac or your LAN.

Requires: Apple Silicon Mac, Homebrew, Lima 2.3 or newer
(`limactl --version`). Run all `limactl` commands from this repo's root.

### Where each command runs

Three places, three prompts. Each code block below starts with a label naming
its place. Never mix them.

| Label | Where | Can do |
| --- | --- | --- |
| `MAC` | Terminal app on your Mac | `limactl` commands |
| `MANAGEMENT` | `limactl shell omp` (user is your Mac username) | `sudo`, OS updates. **Never run agents or project code here.** |
| `AGENT` | `limactl shell … sudo -iu agent` (user is `agent`) | Install tools, clone, run omp. No `sudo`. |

Check where you are with `whoami` (`agent` means AGENT).

### 1. Create the VM (once)

```sh
# MAC
brew install lima
limactl validate sandbox/omp/lima.yaml
limactl start --tty=false --name=omp sandbox/omp/lima.yaml
```

The first start takes several minutes. `--tty=false` makes it
non-interactive. Check that it worked:

```sh
# MAC
limactl list                                   # omp must show Running
limactl shell --preserve-env=false --workdir=/tmp omp sudo -iu agent id
                                               # must print uid=…(agent)
limactl shell --preserve-env=false --workdir=/tmp omp sudo -iu agent \
  curl -sS -m 5 http://10.0.0.1                # must FAIL (private range blocked)
limactl shell --preserve-env=false --workdir=/tmp omp sudo -iu agent \
  curl -sSI -m 10 https://github.com           # must print HTTP/2 200
```

Lima copies the template at creation, so later edits to
`sandbox/omp/lima.yaml` do **not** change the running VM. See
[Rebuild the VM](#rebuild-the-vm). Do not symlink over the generated
`~/.lima/omp/lima.yaml`. Use an instance template, not Lima's global
`default.yaml` or `override.yaml`: global settings can weaken isolation.

### 2. Daily session

```sh
# MAC
limactl start omp
limactl shell --preserve-env=false --workdir=/tmp omp sudo -iu agent
```

You are now in AGENT. To run one command without an interactive shell (for
scripts and agents), add the command after `agent`:

```sh
# MAC
limactl shell --preserve-env=false --workdir=/tmp omp sudo -iu agent omp --version
```

### 3. First-time setup inside the VM

```sh
# AGENT
curl -fsSL https://omp.sh/install -o ~/omp-install.sh
less ~/omp-install.sh                          # inspect, then press q
sh ~/omp-install.sh --binary                   # pin with --ref vVERSION
omp --version
```

`less` needs a terminal. Scripts and agents should use
`cat ~/omp-install.sh` instead.

Git access: outbound SSH is blocked, so use HTTPS. Create a fine-grained
GitHub token limited to the repos you need. On the first `git clone` or
`git push`, enter your GitHub username and the token as the password. Store it
once so Git does not ask again (saved in plain text in `~/.git-credentials`,
readable only by `agent`):

```sh
# AGENT
git config --global credential.helper store
cd ~/work
git clone https://github.com/OWNER/REPO.git
```

Never copy your personal SSH private keys into the VM.

### 4. Work

```sh
# AGENT
cd ~/work/REPO
tmux new-session -A -s coding
omp
```

In omp, run `/login openai-codex-device`, open the URL it prints in your **Mac**
browser, and enter the code. Then run `/model`. Claude subscriptions use Claude
Code; Anthropic API access in omp is billed separately.

- Keep projects in `~/work`. Review with `git diff`; commit and push a branch.
- Detach tmux with **Ctrl+B, D**. Reattach by rerunning the
  `tmux new-session -A -s coding` command. tmux survives terminal
  disconnects, not VM shutdown.

### Preview a guest web server

Start the server inside the VM on `127.0.0.1:3000` (AGENT), then in a second
Mac terminal:

```sh
# MAC
port=3000
ssh_config="$(limactl list --format='{{.SSHConfigFile}}' omp)"
ssh -F "$ssh_config" -o ExitOnForwardFailure=yes \
  -N -L 127.0.0.1:$port:127.0.0.1:$port lima-omp
```

Open `http://127.0.0.1:3000` in your Mac browser. Press Ctrl+C to close the
tunnel. If the command fails with "address already in use", pick another
`port`.

### OS maintenance

Security updates install automatically. Reboots do not. Open the management
shell in a **separate** Mac terminal:

```sh
# MAC
limactl shell --preserve-env=false --workdir=/tmp omp
```

```sh
# MANAGEMENT
sudo apt-get update && sudo apt-get upgrade
sudo apt-get install libpq-dev                 # example system dependency
test -f /var/run/reboot-required && echo "REBOOT NEEDED"
sudo nft list ruleset                          # inspect firewall and reject counters
exit
```

To reboot: `limactl stop omp && limactl start omp` (from MAC). Install
user-local tools as `agent`. Use MANAGEMENT only for reviewed OS operations.

### Stop

Push your work first (`git push` in AGENT). Then:

```sh
# MAC
limactl stop omp
```

### Rebuild the VM

Required after editing `sandbox/omp/lima.yaml` (for example to extend
`non_public_v4`), or to start clean. **This deletes everything in the VM,
including `~/work` and credentials.**

1. Push all work with `git push`. To save uncommitted files, run in
   MANAGEMENT: `sudo tar -czf /tmp/work.tgz -C /home/agent work`, then in MAC:
   `limactl copy omp:/tmp/work.tgz ~/work-backup.tgz`. The archive contains
   credentials; keep it private and delete it after restoring.
2. In MAC:

   ```sh
   # MAC
   limactl stop omp
   limactl delete omp
   limactl start --tty=false --name=omp sandbox/omp/lima.yaml
   ```
3. Repeat [step 3](#3-first-time-setup-inside-the-vm).

### Troubleshooting

| Symptom | Fix |
| --- | --- |
| `limactl: command not found` | `brew install lima` |
| `instance "omp" is stopped` / cannot connect | `limactl start omp` |
| `instance "omp" does not exist` | Run [step 1](#1-create-the-vm-once) |
| `git clone` over SSH hangs or is rejected | Outbound SSH is blocked. Use the `https://` URL. |
| Download or API call fails | Only TCP 80/443, DNS and NTP are allowed. Check reject counters with `sudo nft list ruleset` in MANAGEMENT. |
| `Sorry, user agent is not allowed to execute …` | Expected. `agent` has no sudo. Use MANAGEMENT. |
| Needs a LAN or VPN host | Blocked by design. See Security limits. |

### Rules for agents

- Run only in the `agent` account, inside the project under `~/work`.
- Never use `sudo`, the MANAGEMENT shell, or `limactl` from inside the VM.
- Never edit `/etc/nftables.conf`, `/etc/sudoers.d/`, or firewall rules.
- Network is HTTPS (TCP 80/443) only. Use `https://` Git remotes. Do not try
  SSH remotes, private/LAN addresses, or IPv6.
- Do not store personal SSH private keys or broad-scope tokens in the VM.
- When driving the VM from the Mac, use the non-interactive form in
  [Daily session](#2-daily-session). `limactl shell` without a command and
  `less` need a terminal.

### Security limits

- The VM has no host mounts, SSH-agent forwarding, or automatic application-port
  exposure. Do not add anything that connects the VM to your Mac: file shares,
  forwarded environment variables, or tools that relay your Mac's browser or
  MCP servers into the VM.
- A root-owned firewall blocks private IPv4 ranges and all external IPv6.
  Public TCP 80/443, DNS, NTP, and the virtual DHCP/DNS services are allowed.
  Outbound SSH is blocked.
- If your LAN uses publicly routable IPv4 addresses, add its ranges to the
  `non_public_v4` set in `sandbox/omp/lima.yaml`, then
  [rebuild the VM](#rebuild-the-vm). VPN-only DNS and mandatory proxies may not
  work.
- Public web and DNS access permits data exfiltration. All projects and
  credentials under `agent` share one trust level. Use another VM for untrusted
  repositories.
- A guest-root or kernel compromise defeats the guest firewall. Keep FileVault
  enabled and back up work. VM disks and backups contain credentials.
