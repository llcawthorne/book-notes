# Omarchy Manual

<https://omarchy.org/manual/>

## Coming from Mac or Windows

- Super is the center of everything. Super+K shows keybindings. Super+Space is
  "main" menu. Super+Alt+Space is Apps.
- Super+1/2/3/4 switch workspaces. Super+Shift+1/2/3/4 send windows to
  workspaces. Super+Shift+Alt+1/2/3/4 to send without following.
- Super+C/Super+V work everywhere. Super+Ctrl+V is your paste history.

## Navigation

- Super+L cycles through desktop mode; Super+Alt+L does in reverse.
- When you get to floating, Super+M is minimize nd Super+Alt+F is maximize.
- Super+F is fullscreen. Super+Alt+F is full-width. And Super+Ctrl+F is
  full-screen within a window (good for YouTube).
- Super+G starts a Group and every Window you open while that's active will
  belong to the group. Super+Ctrl+Arrow Left/Right will move between grouped
  windows, and Super+Alt+1/2/3/4 will go directly to grouped windows in order.
  Super+Alt+G will pop a window out of a group. And Super+G again will dissolve
  the group. You can also move windows from outside the group into it with
  Super+Alt+Arrows.
- Super+O will pop out a window to pin it as a floating window that follows you
  to other workspaces. Useful for video.
- Super+S is the scratchpad workspace, and Super+Alt+S moves stuff to the
  scratchpad workspace. It's good for controls or a terminal.
- Super+Grave is the quake terminal. And Super+Shift+Grave sends a window to
  join the quake terminal. Send it away with Super+Shift+Number.

## The Top Bar

- You can right click audio to mute, or scroll on the workspaces to go to
  next/prev workspace. You can right click agents to launch an agent.
- There are some questionably useful shortcuts for the top bar panels.
  Super+Ctrl+1-9 toggles the nth panel in the right section. And
  Super+Ctrl+A/N/B/D/P toggle Audio, Network, Bluetooth, Display, and Power.
  Super+Ctrl+Alt+D/E toggles Calendar and World Clock. After you get up in the
  Panel, arrows move between elements in the panel, enter activates, tab steps
  to the neighboring panel, and esc closes.
- Tailscale lets you Taildrop to a machine by hovering over it and hitting s. c
  copies a machine's IP, n its name, and d its full DNS name. There are also UI
  elements to do this in the panel, if you are vulgar enough to click. From the
  terminal you can just `omarchy tailscale send <machine> [file...]`.
- You can customize your bar with various clicks or by everything
  `~/.config/omarchy/shell.json`. Once you edit it, it is yours. If you want new
  plugins in a new Omarchy build, you either add them manually with
  `omarchy plugin list` then
  `omarchy plugin enable omarchy.meda --section centerEnd` or reset to the new
  defaults with `omarchy bar defaults`.
- `~/.config/omarchy/shell.json` is also where you set `idle.screensaver` and
  `idle.lock`, which default to 150 seconds and 300 respectively.

## Hotkeys

- You can see all keybindings with Super+K, Tmux bindings with Super+Alt+K, and
  Herdr bindings with Super+Ctrl+K.

### How hotkeys are laid out

| Plane              | What lives there          | Examples                    |
| ------------------ | ------------------------- | --------------------------- |
| Super+key          | The system                | Super+Space,Super+W,Super+F |
| Super+Shift+key    | Apps                      | Super+Shift+B/E/F/N         |
| Super+Ctrl+key     | Panels and system menus   | Super+Ctrl+A/N/C            |
| Super+Ctrl+Alt+key | Quick actions and notices | Super+Ctrl+Alt+T/B/C        |

- Adding Alt to a hotkey gives you a variant of the same thing. For example,
  Super+Shift+B is Browser, Super+Shift+Alt+B is Private Browser. Super+Shift+E
  is Email, Super+Shift+Alt+E is New Email. Super+F is Full screen, Super+Alt+F
  is Full width. Super+Ctrl+C is Capture menu, Super+Ctrl+Alt+C is Screenshot
  (first option).
- When adding a hotkey:
  1. Pick the plane from what it does, then pick the key.
  2. Don't move an existing hotkey to make room. Find a free key on the right
     plane.
  3. Only use Alt for a variant of the hotkey without it.
- I customized the AI keys so Super+Shift+A opens Gemini, Super+Shift+Alt+A open
  Claude, Super+Shift+Ctrl+A opens ChatGPT.
- There are all sorts of useful app shortcuts, along with some I'd never use.
  Super+Shift+/ is 1Password. Super+Shift+T is btop, Super+Shift+N is Neovim.
  Super+Shift+C is Calendar (HEY). These are all Super+Shift. So E is Email
  (HEY). O is Obsidian. W is Writing (Omawrite). X is X and Alt+X is X compose.
  Plus Y is YouTube.

## Omarchy CLI

- The `omarchy` command lets you do almost anything you could do from the menu,
  and each subsection accepts the `--help` option to tell you what's available.

## Terminal

- tmux has loads of keystrokes. Try to remember Ctrl+Space s will bring up a
  session list, and Ctrl+Space ? will list keybindings. There are three presets
  you might want to try. `tdl [agent]` starts a three-way split IDE-like
  interface with editor beside agent and terminal below both (think of it as
  being in Antigravity IDE, but with real Neovim). `tdl` followed by two agents
  stacks two agent windows. For example, `tdl a qwen` will start antigravity and
  qwen. `tds` is a four-way square with the editor top left, a live diff watch
  top right (requires a git repo), a terminal bottom left, and opencode bottom
  right. You can also run `tdlm [agent]` to start the `tds` view for every
  subdirectory in the current directory and navigate using Alt+1/2/3/4/5. And
  `tsl [panes] [command]` like `tsl 4 c` will give you a four-way grid of
  opencode agents. Honestly, if you want to run four agents, you might be
  wanting to hit Ctrl+Super+Return for herdr.

## Neovim

- My favorite part! A new Neovim config!!! It's like Christmas in Novemberary.
  Just hit Space and wait a minute and you get lots of options. Here's a few fun
  ones from the manual:
  - Space Space - Fuzzy-find any file in the current project.
  - Space s g - Search all files using grep with a preview.
  - Space e - Toggle the file tree on/off.
  - Ctrl + W W - Hope from the file tree to the editor and back.
  - Shift + H - Move left between the open tabs (vim calls them buffers).
  - Shift + L - Move right between the open buffers.
  - Space b d - Close a buffer.
  - Space b o - Close all other buffers but the current.
  - Space g g - Launch LazyGit in a floating pane from the current directory.
  - Space u w - Toggle soft wrap.
- In the file tree (Space e or just Ctrl+w w if it's already open), hit a to
  create a new file or A to create a directory. Press ? for more commands.
- To use neovim with your settings in sudo, run `sudoedit filename`.

## AI

- Run `omarchy default agent <name>` to switch your default agent or use Agent >
  Harness.
- There are shortcuts for agents. `a` is your default. `c`, `cx`, and `cy` are
  OpenCode, Claude Code, and Codex. If for some reason you like typing long
  commands, you can run `omarchy agent prompt "My prompt here"` instead.
- You can put instructions for all agents in `~/.agents/AGENTS.md` and skills
  for all agents under `~/.agents/skills/`.

## Development Tools

- The `mup` alias updates `mise` managed tools. `mise ls --current` will list
  tools managed by `mise`. `mise` manages development tool versions.

## Shell Tools

- `fzf`` is available as`ff`for fuzzy find.`Ctrl+R`will fuzzy find in your command history.`Space
  Space` in Neovim also uses it.
- `rg pattern path` will search a path for a pattern with `ripgrep`.
- `eza` is aliased to `ls` and `lt` (two-level deep tree), as well as `lsa` and
  `lta` which show hidden files.
- `fd` is easier to use `find`. `fd file.txt` will find file. `fd file.txt /`
  will find file from root. `fd file.txt / -H` will also search hidden
  directories.
- `tldr` is short, example-filled man pages.
- `ty-dlp url` downloads YouTube (and other) videos from a URL.
- `try` lets you manage programming experiments with date-stamped directories.
  The experiments live in `~/Work/tries` and you can access them via `try`.
  Uses:
  1. Quick experiments: try rust-macro creates
     ~/Work/tries/2026-11-18-rust-macro and cds you straight into it.
  2. Checking out a repo without keeping it: try <https://github.com/>... clones
     it into ~/Work/tries/ and cds into it.
  3. Jumping back later: Running try with no arguments opens a fuzzy picker
     sorted by recency so you can jump back into yesterday's experiment—or clean
     up old ones.

## Shell Functions

- `compress [file/dir]` and `decompress [file.tar.`
- Remember `tdl [ai]`, `tds`, `tdlm [ai]`, and `tsl` are tmux layouts. Well
  there's also `hdl`, `hds`, `hdlm`, and `hsl` for herder.
- `ga [branch]` creates a new worktree and branch next to the current repository
  and jumps into it. `gd` removes the current worktree and its branch.
- `rsw [source] [destination]` creates an rsync watcher, `lsw` lists watchers,
  and `dsw` stops all active watchers.
- `fip` forwards one or more ports from a remote host to localhost vis SSH.
  Usage: `fip <host> <port1> [<port2>] ...`. `dip` disconnects one or more
  forwarded ports. `lip` lists all active SSH port forwards.

## TUIs

- `lazygit` is a command or available from `Space g g` in Neovim. Move between
  panes using `Tab`. In the Files pane, stage files with `Space` and create a
  commit using `c`. See all commands with `?`.
- `btop` is hotkeyed as `Super+Shift+T` to float. Tile it with `Super+T`.
- `herdr` is `Super+Ctrl+Return` and mirrows the tmux config. `Super+Ctrl+K`
  lists keybindings.
- `fastfetch` displays system info and is in the Omarchy menu (`Super+Space`)
  under System > About.
- `cliamp` is a retro music player tied to `Super+Shift+Alt+M` or in the App
  menu.
- Add more TUIs with Install > TUI in the Omarchy menu. Give your TUI a name, a
  launch command, a window style, and an icon, and it will be in the App menu.

## GUIs

- Files (Nautilus) is `Super+Shift+F` and can be launched with
  `Super+Shift+Alt+F` in the directory your terminal is sitting in. `Ctrl+L`
  lets you type a path. And `Space` on any file is a preview.
- Run `disktree --disk` or open Disktree from apps to analyze space.
- Obsidian is `Super+Shift+O`. Omawrite also edits Markdown at `Super+Shift+W`.
- `pinta` is a simple image editor in the Apps menu. `Aether` extracts colors
  from a background image to generate a them.
- Localsend is a cross-platform app for sharing clipboard and files, launchable
  by `Super+Ctrl+S` or under Trigger > Share. You can also use it from terminal
  with `omarchy share clipboard`, `omarchy share file [path]`, or
  `omarchy share folder [path]`. Leave the path off a get a picker. You can also
  right-click from Nautilus to send.
- `hype` is in Apps and a cool way to make a Markdown slideshow.
- `Super+Shift+Q` launches `omacalc`. `omaview` is a picture viewer and media
  player listed under Media Viewer in Apps (F for Fullscreen, N and P or arrows
  to move). `omacut` trims video.

## Browser

- `Super+Shift+Return` opens your default browser.
- Go to Setup > Defaults > Browser or run `omarchy default browser firefox` to
  set default browser. With no argument it shows the default.
- In Chromium, `Alt+Shift+L` copies current URL. `Alt+Shift+D` downloads video.

## Commercial apps/services

- 1Password is `Super+Shift+/`. Spotify is `Super+Shift+M`.

## Web Apps

- Install your own Web App from Install > Web App in the Omarchy menu
  (Super+Space). You'll need app name, app URL, and icon URL if it can't
  retrieve it via favicon. There are some great PNG icons in at
  [Dashboard Icons](https://dashboardicons.com/).
- YouTube is `Super+Shift+Y` and X is `Super+Shift+X` or `Super+Shift+Alt+X` to
  go straight to a new post.
- Several Google Apps are in the app launcher, but you need to make your own
  Gmail and steal the keybindings from Hey.

## Games

- For Games, there is Steam, Battle.Net, Heroic (Epic Games/GOG/Amazon),
  Retroarch (for ROMs), Lutris (for EA and Ubisoft), plus Moonlight (to play
  from a PC), Xbox Cloud, and GeForce NOW. The first three are installed in Apps
  and the rest are available from Install > Gaming.

## Other packages

- `omarchy pkg add [package]` and `omarchy pkg drop [package]` plus
  `Super+Space` Install > Package and `Super+Space` Install > AUR.

## Updates

- `Super+Space` Updates > Omarchy for updates. A new release is indicated by an
  icon to the right of your clock. Change channels with Update > Channel from
  the Omarchy Menu. edge tracks the latest Arch packages. stable is about a
  month behind. `omarchy-channel-set` works from Terminal.
- Updates > Firmware applies firmware updates.

## Dotfiles

- If you edit settings from Setup > Keyboard > Keybindings, Setup > Input, or
  Setup > Config > [file]; anything that needs a restart is handled.
- Some key files include:
  - `~/.config/hypr/hyprland.lua` (main Hyprland config),
  - `~/.config/hypr/bindings.lua` (your keybindings and overrides),
  - `~/.config/hypr/monitors.lua` (monitor settings not in monitor panel),
  - `~/.config/hypr/input.lua` (keyboard layout, mouse, and trackpad settings),
  - `~/.config/hypr/looknfeel.lua` (gaps, borders, animations, rest of look),
  - `~/.config/hypr/autostart.lua` (extra processes started with session),
  - `~/.config/omarchy/shell.json` (Omarchy shell settings),
  - `~/.config/foot/foot.ini` (terminal settings),
  - `~/.Xcompose` (quick-access emoji and name/email autocomplete).
- Run `omarchy-restart-xcompose` after modifying `.Xcompose`.
- Add autostart apps to `~/.config/hypr/autostart.lua` like
  `o.launch_on_start("my-service")`.
- Hooks live in `~/config/omarchy/hooks/<event>.d/`. Remove `sample` from the
  filename to use samples. You can also install a script from elsewhere with
  `omarchy hook install post-boot ~/my-hook.sh` (post-book can vary).
- Edit the menu with `~/.config/omarchy/extensions/omarchy-menu.jsonc`.
- It is afe to add aliases, functions, and exports to `~/.bashrc`.
- Desktop session exports belong in `~/.config/uwsm/env.d/` or the `env` file.
- Use `o.rebind("SUPER + SHIFT + O", "Joplin", "joplin-desktop")` in
  `~/.config/hypr/bindings.lua` to replace Obsidian with Joplin.
- Update > Config or `omarchy reinstall configs` resets configuration.

## Shell Plugins

- Put your plugins in `~/.config/omarchy/plugins`. List plugins with
  `omarchy plugin list`. Setup > Plugin also has Enable, Disable, Add, Clone,
  and Remove options with pickers. `omarchy plugin enable <plugin` and `disable`
  also work.
- `omarchy plugin add https://github.com/acme/omarchy-weatherr.git --enable`
  will install a plugin from a Git repo. `omarch plugin update` will update all
  plugins from git repos by doing a fast-forward.
- Run `omarchy plugin clone omarchy.clock` if you want to modify a built-in, or
  use Setup > Plugins > Clone Plugin. `omarchy plugin remove llcawthorne.clock`
  removes the clone and switches you back to built-in. All edits reload on save.

## Backgrounds

- Add new wallpapers to `~/.config/omarchy/backgrounds/[theme]`. The easiest way
  to do this is Install > Style > Background in the Omarchy menu.

## Branding

- Appearance > Branding > Screensaver to change screensaver. Type text in Edit
  Text, or Set Froom Image with a png or svg, or Restore Default.
- You can also change the boot menu and the About screen. Use Appearance >
  Branding > About for About. There are `omarchy plymouth` commands for Boot.
- `omarchy ascii "My text here" > ~/.config/omarchy/branding/screensaver.txt` is
  an easy way to have your screensaver say "My text here". Same for `about.txt`.

## Troubleshooting

- `Ctrl+Alt+F2` switches you to a terminal.

## FAQ

- Setup printer in Apps > Print Settings.

## Security

- Update > Password has the option to update the password for Drive Encryption
  as well User. The two are separate but set the same by default.
- You can enable Passwordless Sudo for 15 minutes, 1 hours, 1 day, or
  permanently from Setup > Security > Passwordless Sudo or by running
  `omarchy-sudo-passwordless 30` where 30 is a number of minutes up to 1440.
