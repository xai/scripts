# scripts
Just a collection of various scripts.

## Available scripts
- [add_mail_account](add_mail_account) - Interactively add an mbsync account, create the maildir tree, and update channel groups.
- [archive-reviews](archive-reviews) - Move the current project's `./.reviews` contents into `~/.reviews/<absolute project path>/<YYYY-mm-dd>/`, renaming on name clashes instead of overwriting. `-n` for a dry run, `-d` for another date, `-s` for another source directory; `ARCHIVE_ROOT` changes the archive root.
- [check-ports](check-ports) - Record listening ports with lsof and alert if the set changes (optionally via mail).
- [clip-path](clip-path) - Copy the absolute path of a file to the X clipboard and echo it.
- [create-sentdirs.sh](create-sentdirs.sh) - Emit mkdir commands for monthly Sent folders based on ~/.mbsyncrc paths.
- [decode_mime.pl](decode_mime.pl) - Decode MIME-encoded headers from stdin.
- [diff-r](diff-r) - Compare two directories and git-diff each differing file pair.
- [disable-tracker.sh](disable-tracker.sh) - Mask tracker3 user services and reset their state.
- [dobackup](dobackup) - Create daily ZFS snapshots of home and replicate them to a target pool.
- [dont-sleep](dont-sleep) - Keep the machine awake for a day via systemd-inhibit.
- [extract-gitlab-issues.py](extract-gitlab-issues.py) - Dump GitLab issues (optionally filtered by label) using the API.
- [fill-addressbook](fill-addressbook) - Export khard contacts into mutt's address index with a lock to avoid races.
- [fix-offlineimap-fuckup.sh](fix-offlineimap-fuckup.sh) - Strip OfflineIMAP headers from every message in a maildir.
- [fix-zoom-ics.sh](fix-zoom-ics.sh) - Inject METHOD and VTIMEZONE blocks into Zoom calendar invites.
- [get-latest-common-snap.sh](get-latest-common-snap.sh) - Show latest ZFS snapshots on two datasets plus the send command to sync them.
- [gh-draft](gh-draft) - Create or update GitHub issues/PRs from markdown drafts with YAML frontmatter (labels, assignees, milestone, blocked-by deps; PR base/draft/reviewers; any repo via `repo:`/`-R`). Creating records the number back into the draft so re-runs update instead of duplicating; updates are add-only with a word-diff preview and confirmation, and refuse to touch other people's issues. Since a body is published verbatim and GitHub therefore skips the repository template, a draft missing the local template's sections is flagged before publishing (`--no-template-check` to skip). PR bodies are also checked for closing keywords that won't do what the text says — a keyword after a negation ("does not fix #12" still closes it), `Fixes #12, #13` (closes only #12), keywords on a PR into a non-default branch, and branch commits that close an issue the body only references (`--no-keyword-check` to skip). `gh-draft get <number> [dest]` downloads an issue/PR into a round-trippable draft — to an explicit file, a generated `<title-slug>.md` in a directory, stdout (`-`), or the clipboard (`-c`, body only). `gh-draft freeze` records checksums of a clean, signed checkout and its ignored PR draft, and registers a publication lock that the global pre-push hook enforces: no push of the frozen branch or its unpublished commits, from any worktree or under any ref name, and plain gh-draft refuses the draft. `gh-draft refreeze` accepts an edited draft, or re-signed commits with unchanged content, without unlocking. `gh-draft verify` checks the checksums and reports the protection, and `gh-draft publish` is the one way out: it asks on the terminal and authorizes exactly one push. See [gh-draft-publication-lock.md](gh-draft-publication-lock.md); tests in `tests/test-gh-draft-lock`.
- [gh-issue-get](gh-issue-get) - Fetch a GitHub issue body and copy it to the clipboard.
- [git-contributors](git-contributors) - Collect every contributor from the git history (default: all of HEAD, or any range/options `git log` understands), including `Co-authored-by` trailers, mailmap-canonicalized and deduplicated by email, and print per-contributor statistics as CSV on stdout; `-c` prints a ready-to-paste `Co-authored-by:` block for a squashed commit instead (`-x` leaves yourself out).
- [git-push-all](git-push-all) - Push the current branch to every configured git remote.
- [gpg-reencrypt.sh](gpg-reencrypt.sh) - Re-encrypt GPG files from an old key to a set of new recipients.
- [hamster-export-all](hamster-export-all) - Export the Hamster time-tracking database to a dated text file.
- [keyscan](keyscan) - Find the keys and connections that rest on algorithms in doubt since the December 2026 NSA post-quantum advisory, and grade each one suspect (256-bit curves: P-256, Curve25519), weak (small RSA, DSA, SHA-1 key bindings), low, stopgap (RSA-3072+, P-384) or pq (ML-KEM, ML-DSA hybrids), marking which protect stored or recorded data and which only logins. Looks at GPG keys, `~/.ssh`, the ssh-agent, host keys, the ssh client's and sshd's key exchange, active WireGuard tunnels and WireGuard profiles on disk (preshared key or not), Tailscale and the Syncthing certificate; optionally a smartcard, the recipients of encrypted files, GitHub users' and orgs' keys, remote hosts over ssh, TLS servers and X.509 files. Read-only, never prompts (`--sudo` uses `sudo -n`), and contacts only the hosts and accounts you name. The grading follows the most common reading of an advisory that named no algorithm; the sources are in `--help`. Python 3, no dependencies.
- [latest-file](latest-file) - Find the most recently modified files recursively and print their timestamp and path (supports -n for count).
- [log](log) - Tee stdin to ~/logs/<cwd>/<timestamp>.log, creating directories as needed.
- [lookup_email](lookup_email) - Fuzzy-search mutt's address index for matching contacts.
- [mbox2mdir.py](mbox2mdir.py) - Convert an mbox archive into a maildir (optionally into a separate directory).
- [pinentry-switch](pinentry-switch) - Pick a pinentry program based on $PINENTRY_USER_DATA.
- [pip-update-all](pip-update-all) - Upgrade every user-installed pip package in turn.
- [printics](printics) - Render an ICS file via khal into a readable summary.
- [recode_video.sh](recode_video.sh) - Re-encode large videos with ffmpeg (NVENC or x265) when above thresholds.
- [remindme](remindme) - Schedule a notify-send reminder at a given time using at.
- [scan-apacheerrors.sh](scan-apacheerrors.sh) - Filter Apache error logs for notable entries and optionally mail them.
- [scan-apachelog.sh](scan-apachelog.sh) - Run custom filters over Apache access logs, enrich with host/geo info, and optionally mail them.
- [spamcheck](spamcheck) - Run spamc on messages, archive spam copies, and log the verdict.
- [spamcheck_new_mails.sh](spamcheck_new_mails.sh) - Scan configured INBOX/new folders with spamcheck while avoiding duplicates.
- [start_console](start_console) - Bring up a tmux session using an alternate config with logging panes pre-seeded.
- [start_tmux](start_tmux) - Initialize tmux sessions/windows for code, writing, and host-specific work.
- [stop-docker.sh](stop-docker.sh) - Stop Docker (service + socket) and delete the bridges/routes it leaves behind, so its subnets stop colliding with the Wi-Fi you're on (e.g. public/train networks handing out an overlapping private subnet); libvirt bridges are cross-checked and never touched; optional `--iptables` also clears Docker's iptables chains. Needs sudo (re-execs itself).
- [sync-to-reverse-ssh.sh](sync-to-reverse-ssh.sh) - Send recent ZFS snapshots through a reverse SSH tunnel.
- [theia-ide-dev](theia-ide-dev) - Build and run the Theia IDE "Next" product against a local Theia framework checkout: full/incremental builds (build/rebuild), dependency sync (sync), package, unlink, plus the raw dev harness, with paired theia/theia-ide worktrees auto-created per branch (-v <branch>, default master); Node 24 via nvm.
- [time-since.sh](time-since.sh) - Report elapsed time since a given date in days, weeks, months, or years.
- [timew-import](timew-import) - Import a pipe-delimited log into timewarrior and annotate entries.
- [tmux-startup](tmux-startup) - Build tmux sessions, windows and panes from a JSON layout config (`~/.config/tmux-startup/config.json`), so nothing machine- or client-specific lives in the script: sessions name their windows, panes, layout, working directories and commands, `{hostname}` expands to the host, and extra tmux servers (own socket, own conf) are just another entry. Existing sessions are left alone, `--list` shows what is configured, `--dry-run` prints the tmux commands instead of running them, and `--example` prints a starter config. Machine setup (ssh keys, keyboard quirks, `loginctl enable-linger`) goes in executables under `hooks/pre/` and `hooks/post/` next to the config. Python 3, no dependencies.
- [toclip](toclip) - Execute commands from arguments or the clipboard and copy command plus output back to the clipboard.
- [touch_toggle](touch_toggle) - Toggle the touchpad by enabling or disabling its xinput device.
- [track](track) - Start, backfill and inspect Hamster time-tracking entries: `track <project> [package] [start [end]]`, where the project is an existing Hamster activity (`--new` for one it doesn't know, so a typo can't create one) and the package is a tag from `~/.projects/<project>` or else a description. Times can be `YYYY-MM-DD hh:mm`, `hh:mm` or `-minutes`, and are passed to Hamster fully dated, because Hamster takes a bare `hh:mm` as today's date even after midnight. A time still to come is refused, and `-n` prints the Hamster command instead of running it. Also `stop`, `list`, `current`, `export`, `resume` and `fill-gaps`.
- [turbo-log](turbo-log) - Switch the kernel's turbo-change log lines (`energy_model: updating cpuN`, one per CPU each time turbo goes off or on, e.g. when thermald throttles through intel_pstate) on, off or toggle them, or show the state with the current turbo setting and this boot's line count. For measurements on a box that boots with `em.dyndbg=-p`; lasts until reboot. Needs sudo (re-execs itself).
- [unixdate2iso](unixdate2iso) - Replace Unix timestamps in stdin with YYYYMMDD-HHMM strings.
- [vbox-openport.sh](vbox-openport.sh) - Add a NAT port-forwarding rule to a VirtualBox VM.
- [video-to-gif.sh](video-to-gif.sh) - Convert a video file into a GIF using ffmpeg palette filters.
- [voice-clip](voice-clip) - Push-to-talk dictation for Sway: record while held, transcribe via wyoming-whisper, and copy the text to the clipboard. Records a preferred mic (optional `~/.config/voice-clip/sources`) and sends a togglable language hint (start/stop/toggle/sources/lang).
- [wasserpegel.sh](wasserpegel.sh) - Check the Passau river level and email warnings when thresholds are exceeded.
- [watch-inbox.sh](watch-inbox.sh) - Watch INBOX directories via inotify and display or notify on new mail.
- [wrap.py](wrap.py) - Dedent and wrap text paragraphs to a configurable width.
- [wt](wt) - Manage git worktrees: clone a remote into the bare-repo + worktrees layout, status, list, checkout from remote, lock/unlock, cleanup, run commands, open a tmux pane layout for a worktree (2x2 grid by default, configurable via `~/.config/wt/config.json`), and close a worktree's tmux windows while locking it.
- [wyoming-transcribe](wyoming-transcribe) - Zero-dependency Wyoming-protocol ASR client: stream raw s16le PCM to a wyoming-whisper server and print the transcript (used by voice-clip).

## Random snippets I looked up sometime and will probably need again

### Sway voice dictation (voice-clip)

Push-to-talk speech-to-text into the clipboard, backed by a
rhasspy/wyoming-whisper container.

Add to `~/.config/sway/config`, then `swaymsg reload`:

```
bindsym           $mod+v       exec /path/to/scripts/voice-clip start
bindsym --release $mod+v       exec /path/to/scripts/voice-clip stop
bindsym           $mod+Shift+v exec /path/to/scripts/voice-clip lang next
```

Hold **Mod+V**, speak, release — the transcript lands on the clipboard
(paste with the usual Ctrl/Shift+V). `voice-clip toggle` is also available
if you prefer a single press-to-start / press-to-stop binding.

**Microphone:** records the PipeWire default source unless an optional
`~/.config/voice-clip/sources` lists preferred mics — one case-insensitive
name/description substring per line, priority order; the first available
source wins (else the default, so a bare laptop still works). `voice-clip
sources` lists candidates and shows the pick; `$VOICE_CLIP_SOURCE` overrides.

**Language:** the transcribe request carries a language hint (some backends,
e.g. Parakeet, route per language — `en` to an English model, else a
multilingual one). `voice-clip` keeps a current language; `$mod+Shift+v`
(`voice-clip lang next`) cycles it, shown in the recording toast. The cycle
list defaults to `en de`; extend via `$VOICE_CLIP_LANGUAGES` (`"en de fr"`)
or `~/.config/voice-clip/languages` (one code per line).

Needs `parec` (PipeWire/Pulse), `wl-copy`, and `python3`; `notify-send`
plus a notification daemon (mako/dunst) is optional for the toasts.
Override the server with env vars: `WHISPER_HOST` (default `localhost`),
`WHISPER_PORT` (default `10300`), `WHISPER_LANGUAGE` (initial default
language, before the first toggle).

### firewalld

#### List zones / manage interfaces

List active zones: `firewall-cmd --get-active-zones`  
Remove an interface from a zone: `firewall-cmd --zone=zone-name --remove-interface=dev-name`  
Add an interface to a zone: `firewall-cmd --zone=zone-name --add-interface=dev-name`  
If the interface is controlled by NetworkManager, use `nm-connection-editor` to set the zone permanently.

#### Enable and disable ports

List open services/ports/others: `firewall-cmd --list-all`  
Allow a port in a zone: `firewall-cmd --zone=zone-name --add-port=port-number/port-type`  
Removing a port is done analogously with --remove-port.

#### Making changes permanent
By default, the above changes are temporarily.  
To make changes permanent, run `firewall-cmd --runtime-to-permanent`  

### Spawn a simple webserver to share files
`python3 -m http.server 8080`

### ssh
#### jumps
Dynamic jump: `ssh -J user1@host1:port1 user2@host2:port2`  
Over multiple machines: `ssh -J user1@host1:port1,user2@host2:port2 user3@host3`  
Use the `ProxyJump` directive in ~/.ssh/config to specify a jump host for a machine that is not directly reachable.

### git
#### Removing an entire commit
`git rebase -p --onto SHA^ SHA`

#### Handle encrypted files
```
git config diff.gpg.textconv "gpg2 --decrypt -q"
echo "*.gpg filter=gpg diff=gpg" >> .gitattributes
echo "*.asc filter=gpg diff=gpg" >> .gitattributes
```

### vim
#### Copy full path of current file to paste buffer
`:let @" = expand("%:p")`

#### Scroll in vims terminal window
Enter normal mode in the terminal window: `Ctrl-w N`  
Now use usual vim commands for moving around, coying, pasting.  
Exit normal mode as usual with 'i' or 'a'

### tmux
#### Send command to all panes in current window
* `Ctrl-b :setw synchronize-panes`
* Run commands ...
* `Ctrl-b :setw synchronize-panes`

### mutt

#### Send calendar invitation that is recognized by thunderbird or outlook
* Copy ics content into mail body
* Before sending, use `ctrl+t` to change content-type to `text/calendar` and add `method=REQUEST`

#### Handle html-only mails
In mailcap file (see `muttrc:` `set mailcap_path = /path/to/mailcap`):
```
text/html; w3m -I %{charset} -T text/html; copiousoutput;
```

In `muttrc` or on demand:
```
auto_view text/html
```

If you put in in `muttrc`, also add
```
alternative_order text/plain text/enriched text/html
```

### udev

#### Disable internal webcam

Easy, thanks to Rob Hoelz! See his blog post for details on this: https://hoelz.ro/blog/using-udev-to-disable-my-infrared-camera-on-linux.

Add `/etc/udev/rules.d/99-disable-internal-webcam.rules` with content:

```
ACTION!="add|change", GOTO="camera_end"
ATTRS{idVendor}=="xxxx",ATTRS{idProduct}=="yyyy",ATTR{bConfigurationValue}="0"
LABEL="camera_end"
```

### Gnome shell

Restart an unresponsive and broken gnome-shell session:
```
killall -HUP gnome-shell
```

According to stackoverflow, 
```
busctl --user call org.gnome.Shell /org/gnome/Shell org.gnome.Shell Eval s 'Meta.restart("Restarting…")'
```
should be equivalent to Alt+F2 `restart`, but did not help in my case and just timeouted.

### dpkg
#### Installation/removal scripts (e.g., preinst, postrm, ...) failed
When dpkg handles a package, the scripts are temporarily stored in e.g., `/var/lib/dpkg/info/mypkg.postrm`.
As a quick workaround, you can inspect them, change them, or simply remove them before re-executing the action.
