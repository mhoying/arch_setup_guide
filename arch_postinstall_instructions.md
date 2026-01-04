# Arch Linux Post-Install: The "Slick" CLI Setup

**Goal:** Transform the basic TTY into a high-performance, visually rich command line environment using Zsh and modern Rust-based tools.

---

## Phase 1: The Shell Framework (Oh My Zsh)

### 1. Install Oh My Zsh

**Why:** It provides a framework for managing Zsh configuration, plugins, and themes without manually editing complex scripts.
**How:** We curl a shell script from the repository and execute it immediately.

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

```

### 2. Install Powerlevel10k Theme

**Why:** The default themes are slow and lack information. P10k is asynchronous (doesn't lag while typing) and highly customizable.
**How:** We download the source code specifically to the folder where Oh My Zsh looks for custom themes.

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k

```

### 3. Install Zsh Plugins

**Why:**

* **Autosuggestions:** Predicts what you want to type based on history (Grey ghost text).
* **Syntax Highlighting:** Colors commands green (valid) or red (invalid) before you press Enter.

```bash
# Autosuggestions
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

# Syntax Highlighting
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting

```

---

## Phase 2: The "Modern" Toolset

We replace legacy Unix tools (1970s) with modern, faster alternatives (mostly written in Rust).

### 1. Install the Tools

```bash
sudo pacman -S eza bat fd ripgrep zoxide fzf btop tldr neovim

```

### 2. The Tool Breakdown

| Legacy Tool | Replacement | Why it's better |
| --- | --- | --- |
| **`ls`** | **`eza`** | Color-coded, shows file icons, git status, and symlinks clearly. |
| **`cat`** | **`bat`** | syntax highlighting for code, line numbers, and git integration. |
| **`cd`** | **`zoxide`** | "Smart" navigation. Remembers frequency/recency. `z data` jumps to `/mnt/data`. |
| **`grep`** | **`rg`** | **Ripgrep**. Multithreaded, insanely fast, ignores `.git` and `node_modules` by default. |
| **`Ctrl+R`** | **`fzf`** | **Fuzzy Finder**. Interactive search for history and files. |
| **`top`** | **`btop`** | Beautiful graphical dashboard for CPU/RAM/Net usage. |
| **`man`** | **`tldr`** | Community-driven help pages. Gives examples (`tldr tar`) instead of manuals. |
| **`vim`** | **`nvim`** | **Neovim**. Faster, better defaults, modern plugin architecture. |

---

## Phase 3: Configuration (`.zshrc`)

We configure Zsh to tie everything together.
**Edit command:** `vim ~/.zshrc`

### 1. Instant Prompt (Add to very top)

**Why:** Caches the prompt so the terminal opens instantly, even if plugins are loading in the background.

```bash
if [[ -r "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh" ]]; then
  source "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh"
fi

```

### 2. Path & Editor

**Why:** Ensures system finds binaries in `~/.local/bin` and always uses Vim.

```bash
export PATH=$HOME/bin:$HOME/.local/bin:/usr/local/bin:$PATH
export EDITOR='vim'  # Or 'nvim'

```

### 3. Theme & Plugins

**Why:** Activates the P10k theme and the plugins we downloaded + standard OMZ helpers.

```bash
ZSH_THEME="powerlevel10k/powerlevel10k"

# z = smart jump, sudo = double esc, archlinux = pacman shortcuts
plugins=(git z sudo archlinux history systemd zsh-autosuggestions zsh-syntax-highlighting)

```

### 4. Modern Tool Aliases (Add to bottom)

**Why:** Maps the old muscle memory (`ls`, `cat`) to the new tools automatically.

```bash
# Replacement Aliases
alias cat='bat --style=plain'
alias ls='eza --icons --git --group-directories-first'
alias ll='eza --icons --git --header --long --group-directories-first'
alias la='eza --icons --git --header --long --all --group-directories-first'
alias grep='rg'
alias vim='nvim'

# Zoxide (Smart CD) Initialization
eval "$(zoxide init zsh)"

# FZF (Fuzzy Finder) Configuration
# Connects FZF to Ripgrep so searching files ignores junk (.git)
export FZF_DEFAULT_COMMAND='rg --files --hidden --follow --glob "!.git/*"'
export FZF_CTRL_T_COMMAND="$FZF_DEFAULT_COMMAND"

# Load FZF Keybindings (Ctrl+T for files, Ctrl+R for history)
source /usr/share/fzf/key-bindings.zsh
source /usr/share/fzf/completion.zsh

# TLDR (Help)
alias help='tldr'

```

### 5. P10k Config Loader (Keep at bottom)

**Why:** Loads the visual configuration for the prompt.

```bash
[[ ! -f ~/.p10k.zsh ]] || source ~/.p10k.zsh

```

---

## Phase 4: Finalize

### 1. Apply Changes

Reloads the configuration in the current session.

```bash
source ~/.zshrc

```

### 2. Configure Theme

If this is the first run, the wizard starts automatically. If not:

```bash
p10k configure

```

*(Follow the on-screen prompts to set icon style, clock format, and colors).*

---

## Next Steps (Not yet performed)

1. **Install AUR Helper (`yay`):** Necessary for installing 3rd party packages (Spotify, VS Code, Hyprland).
2. **Install Desktop Environment:** (Hyprland was mentioned in configs).
3. **Restore Commented Configs:** Once Hyprland and Node are installed, uncomment the `NVM` and `save_windows.sh` lines in `.zshrc`.
