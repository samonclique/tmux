# tmux
A comprehensive guide/cheatsheet for learning tmux
# Complete tmux Cheatsheet & Learning Guide

## Table of Contents
1. [What is tmux?](#what-is-tmux)
2. [Installation](#installation)
3. [Core Concepts](#core-concepts)
4. [Basic Commands](#basic-commands)
5. [Sessions Management](#sessions-management)
6. [Windows Management](#windows-management)
7. [Panes Management](#panes-management)
8. [Navigation](#navigation)
9. [Copy Mode](#copy-mode)
10. [Configuration](#configuration)
11. [Advanced Features](#advanced-features)
12. [Useful Tips & Tricks](#useful-tips--tricks)
13. [Common Workflows](#common-workflows)

## What is tmux?

**tmux** (terminal multiplexer) is a terminal session manager that allows you to:
- Run multiple terminal sessions within a single window
- Detach and reattach to sessions (survive SSH disconnections)
- Split terminals into multiple panes
- Share sessions between multiple users
- Persist sessions across system reboots (with plugins)

## Installation

### Ubuntu/Debian
```bash
sudo apt update
sudo apt install tmux
```

### CentOS/RHEL/Fedora
```bash
# CentOS/RHEL
sudo yum install tmux
# Fedora
sudo dnf install tmux
```

### macOS
```bash
brew install tmux
```

### From Source
```bash
git clone https://github.com/tmux/tmux.git
cd tmux
./configure && make && sudo make install
```

## Core Concepts

### Hierarchy
```
Server
└── Session(s)
    └── Window(s)
        └── Pane(s)
```

- **Server**: The main tmux process
- **Session**: A collection of windows, can be detached/attached
- **Window**: Like a tab, contains one or more panes
- **Pane**: Individual terminal within a window

### Prefix Key
Default prefix key: `Ctrl-b` (written as `C-b`)
All tmux commands start with the prefix key followed by another key.

## Basic Commands

### Starting tmux
```bash
tmux                    # Start new session
tmux new               # Start new session
tmux new -s mysession  # Start new session with name
tmux a                 # Attach to last session
tmux attach            # Attach to last session
tmux attach -t mysession  # Attach to named session
tmux ls                # List sessions
tmux list-sessions     # List sessions
tmux kill-session -t mysession  # Kill named session
```

### Essential Key Bindings
| Key | Action |
|-----|--------|
| `C-b ?` | Show help (list all key bindings) |
| `C-b d` | Detach from session |
| `C-b :` | Enter command mode |
| `C-b [` | Enter copy mode |
| `C-b ]` | Paste buffer |

## Sessions Management

### Key Bindings
| Key | Action |
|-----|--------|
| `C-b s` | List and switch sessions |
| `C-b $` | Rename current session |
| `C-b d` | Detach current session |
| `C-b D` | Choose and detach session |

### Command Line
```bash
tmux new -s work              # Create session named 'work'
tmux new -s work -d           # Create detached session
tmux attach -t work           # Attach to session 'work'
tmux switch -t work           # Switch to session 'work'
tmux rename-session -t old new  # Rename session
tmux kill-session -t work     # Kill session 'work'
tmux list-sessions            # List all sessions
```

### Advanced Session Commands
```bash
# Create session with specific window
tmux new -s work -n editor

# Create session and run command
tmux new -s logs -d 'tail -f /var/log/syslog'

# Create multiple windows in one command
tmux new -s dev \; new-window -n editor \; new-window -n server
```

## Windows Management

### Key Bindings
| Key | Action |
|-----|--------|
| `C-b c` | Create new window |
| `C-b ,` | Rename current window |
| `C-b &` | Kill current window |
| `C-b n` | Next window |
| `C-b p` | Previous window |
| `C-b l` | Last window |
| `C-b w` | List and choose window |
| `C-b 0-9` | Switch to window by number |
| `C-b f` | Find window by name |

### Command Mode
```
:new-window -n newname        # Create window with name
:select-window -t :0          # Select window 0
:rename-window newname        # Rename window
:move-window -t 5             # Move window to position 5
:swap-window -s 2 -t 1        # Swap window 2 with 1
:kill-window -t :1            # Kill window 1
```

## Panes Management

### Key Bindings - Splitting
| Key | Action |
|-----|--------|
| `C-b %` | Split horizontally (left/right) |
| `C-b "` | Split vertically (top/bottom) |
| `C-b x` | Kill current pane |
| `C-b q` | Show pane numbers |
| `C-b q 0-9` | Switch to pane by number |

### Key Bindings - Navigation
| Key | Action |
|-----|--------|
| `C-b arrow` | Switch to pane in direction |
| `C-b o` | Switch to next pane |
| `C-b ;` | Switch to last pane |
| `C-b {` | Move pane left |
| `C-b }` | Move pane right |

### Key Bindings - Resizing
| Key | Action |
|-----|--------|
| `C-b C-arrow` | Resize pane in steps of 1 |
| `C-b M-arrow` | Resize pane in steps of 5 |
| `C-b z` | Toggle pane zoom |

### Key Bindings - Layout
| Key | Action |
|-----|--------|
| `C-b space` | Cycle through layouts |
| `C-b M-1` | Even horizontal layout |
| `C-b M-2` | Even vertical layout |
| `C-b M-3` | Main horizontal layout |
| `C-b M-4` | Main vertical layout |
| `C-b M-5` | Tiled layout |

### Advanced Pane Commands
```
:split-window -h              # Split horizontally
:split-window -v              # Split vertically
:split-window -h -p 30        # Split with 30% width
:resize-pane -D 5             # Resize down 5 lines
:resize-pane -U 5             # Resize up 5 lines
:resize-pane -L 5             # Resize left 5 columns
:resize-pane -R 5             # Resize right 5 columns
:swap-pane -U                 # Swap with previous pane
:swap-pane -D                 # Swap with next pane
:break-pane                   # Break pane into new window
:join-pane -t :1              # Join pane to window 1
```

## Navigation

### Quick Reference
| Key | Action |
|-----|--------|
| `C-b s` | Choose session |
| `C-b w` | Choose window |
| `C-b q` | Show pane numbers |
| `C-b f` | Find window |
| `C-b .` | Move window |
| `C-b '` | Go to window by index |

## Copy Mode

Copy mode allows you to navigate and copy text in tmux.

### Entering Copy Mode
| Key | Action |
|-----|--------|
| `C-b [` | Enter copy mode |
| `C-b PgUp` | Enter copy mode and scroll up |

### Copy Mode Navigation (vi mode)
| Key | Action |
|-----|--------|
| `h,j,k,l` | Move cursor |
| `w,b` | Move word forward/backward |
| `0,$` | Move to start/end of line |
| `g,G` | Move to start/end of buffer |
| `/` | Search forward |
| `?` | Search backward |
| `n,N` | Next/previous search result |

### Copy Mode Selection (vi mode)
| Key | Action |
|-----|--------|
| `space` | Start selection |
| `enter` | Copy selection and exit |
| `v` | Start selection (visual mode) |
| `V` | Select entire line |
| `y` | Copy selection |
| `q` | Exit copy mode |

### Paste
| Key | Action |
|-----|--------|
| `C-b ]` | Paste most recent buffer |
| `C-b =` | Choose buffer to paste |

## Configuration

### Configuration File
Default location: `~/.tmux.conf`

### Basic Configuration Example
```bash
# ~/.tmux.conf

# Change prefix key to C-a
unbind C-b
set-option -g prefix C-a
bind-key C-a send-prefix

# Enable mouse mode
set -g mouse on

# Start windows and panes at 1
set -g base-index 1
setw -g pane-base-index 1

# Automatically renumber windows
set -g renumber-windows on

# Increase scrollback buffer
set -g history-limit 10000

# Enable vi mode
setw -g mode-keys vi

# Faster key repetition
set -s escape-time 0

# Status bar configuration
set -g status-position bottom
set -g status-bg colour234
set -g status-fg colour137
set -g status-left ''
set -g status-right '#[fg=colour233,bg=colour241,bold] %d/%m #[fg=colour233,bg=colour245,bold] %H:%M:%S '
set -g status-right-length 50
set -g status-left-length 20

# Window status
setw -g window-status-current-format ' #I#[fg=colour250]:#[fg=colour255]#W#[fg=colour50]#F '
setw -g window-status-format ' #I#[fg=colour237]:#[fg=colour250]#W#[fg=colour244]#F '

# Pane borders
set -g pane-border-style fg=colour238
set -g pane-active-border-style fg=colour51

# Message text
set-option -g message-style bg=colour235,fg=colour166

# Copy mode colors
setw -g mode-style bg=colour6,fg=colour0
```

### Useful Configuration Options
```bash
# Split panes using | and -
bind | split-window -h
bind - split-window -v

# Switch panes using Alt-arrow without prefix
bind -n M-Left select-pane -L
bind -n M-Right select-pane -R
bind -n M-Up select-pane -U
bind -n M-Down select-pane -D

# Reload config file
bind r source-file ~/.tmux.conf \; display-message "Config reloaded!"

# Don't rename windows automatically
set-option -g allow-rename off

# Enable activity alerts
setw -g monitor-activity on
set -g visual-activity on
```

### Reload Configuration
```bash
# From command line
tmux source-file ~/.tmux.conf

# From within tmux (if you have the binding)
C-b r
```

## Advanced Features

### Command Mode
Press `C-b :` to enter command mode.

### Useful Commands
```
:list-keys                    # List all key bindings
:list-commands               # List all commands
:info                        # Show session info
:clock-mode                  # Show clock
:choose-tree                 # Show sessions/windows tree
:display-panes               # Show pane info
```

### Scripting tmux
```bash
#!/bin/bash
# Create a development environment

SESSION_NAME="dev"

# Create new session
tmux new-session -d -s $SESSION_NAME

# Create windows
tmux new-window -t $SESSION_NAME:1 -n 'editor'
tmux new-window -t $SESSION_NAME:2 -n 'server'
tmux new-window -t $SESSION_NAME:3 -n 'logs'

# Setup editor window
tmux send-keys -t $SESSION_NAME:1 'cd ~/project && vim' Enter

# Setup server window
tmux send-keys -t $SESSION_NAME:2 'cd ~/project && npm start' Enter

# Setup logs window with split
tmux send-keys -t $SESSION_NAME:3 'cd ~/project' Enter
tmux split-window -t $SESSION_NAME:3 -v
tmux send-keys -t $SESSION_NAME:3.1 'tail -f logs/app.log' Enter

# Select first window
tmux select-window -t $SESSION_NAME:1

# Attach to session
tmux attach-session -t $SESSION_NAME
```

### Synchronize Panes
```
# Enable synchronization (commands sent to all panes)
:setw synchronize-panes on

# Disable synchronization
:setw synchronize-panes off

# Toggle synchronization
bind e setw synchronize-panes
```

## Useful Tips & Tricks

### 1. Session Persistence
```bash
# Save session layout (requires tmux-resurrect plugin)
# Install: git clone https://github.com/tmux-plugins/tmux-resurrect ~/.tmux/plugins/tmux-resurrect
# Add to .tmux.conf: run-shell ~/.tmux/plugins/tmux-resurrect/resurrect.tmux
C-b C-s  # Save
C-b C-r  # Restore
```

### 2. Mouse Support
```bash
# Enable mouse (in .tmux.conf)
set -g mouse on

# Scroll with mouse wheel
# Click to select panes
# Drag pane borders to resize
```

### 3. Copy to System Clipboard
```bash
# macOS (add to .tmux.conf)
bind -T copy-mode-vi y send-keys -X copy-pipe-and-cancel "pbcopy"
bind -T copy-mode-vi Enter send-keys -X copy-pipe-and-cancel "pbcopy"

# Linux (add to .tmux.conf)
bind -T copy-mode-vi y send-keys -X copy-pipe-and-cancel "xclip -selection clipboard"
bind -T copy-mode-vi Enter send-keys -X copy-pipe-and-cancel "xclip -selection clipboard"
```

### 4. Quick Pane Navigation
```bash
# Add to .tmux.conf for vim-like pane switching
bind h select-pane -L
bind j select-pane -D
bind k select-pane -U
bind l select-pane -R
```

### 5. Status Bar Customization
```bash
# Weather in status bar (requires curl)
set -g status-right '#(curl -s "wttr.in/YourCity?format=3") | #[fg=colour233,bg=colour245,bold] %H:%M '

# Git branch in status bar
set -g status-right '#(cd #{pane_current_path}; git rev-parse --abbrev-ref HEAD) | %H:%M '
```

## Common Workflows

### Development Workflow
1. Create session: `tmux new -s project`
2. Split for editor and terminal: `C-b "` 
3. Create new window for server: `C-b c`
4. Create window for logs: `C-b c`
5. Navigate between contexts as needed

### Remote Server Management
1. SSH to server
2. Start tmux session: `tmux new -s maintenance`
3. Run long-running tasks
4. Detach: `C-b d`
5. Logout of SSH
6. Later: SSH back and `tmux attach -t maintenance`

### Pair Programming
```bash
# First user creates shared session
tmux new -s pair

# Second user attaches to same session
tmux attach -t pair
```

### Quick Commands Reference
```bash
# Most used commands
tmux ls                      # List sessions
tmux new -s name             # New named session
tmux attach -t name          # Attach to session
tmux kill-session -t name    # Kill session

# Inside tmux
C-b d                        # Detach
C-b c                        # New window
C-b "                        # Split horizontal
C-b %                        # Split vertical
C-b arrow                    # Navigate panes
C-b z                        # Zoom pane
C-b x                        # Kill pane
```

### Troubleshooting

#### Common Issues
1. **Prefix key not working**: Check if another program is using `C-b`
2. **Colors look wrong**: Add `set -g default-terminal "screen-256color"` to config
3. **Mouse not working**: Ensure `set -g mouse on` is in config and tmux version supports it
4. **Config not loading**: Check file location (`~/.tmux.conf`) and syntax

#### Debug Commands
```bash
tmux info                    # Show session information
tmux list-keys              # Show current key bindings
tmux show-options -g        # Show global options
tmux show-options -w        # Show window options
```

### Plugins

Popular tmux plugin manager: [TPM](https://github.com/tmux-plugins/tpm)

```bash
# Install TPM
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# Add to .tmux.conf
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'tmux-plugins/tmux-resurrect'
set -g @plugin 'tmux-plugins/tmux-continuum'

# Initialize plugin manager (add to bottom of .tmux.conf)
run '~/.tmux/plugins/tpm/tpm'
```

### Learning Path
1. **Beginner**: Learn basic session/window/pane management
2. **Intermediate**: Customize config, learn copy mode, scripting
3. **Advanced**: Plugins, complex layouts, automation scripts

Remember: `C-b ?` shows all key bindings - your best friend when learning!
