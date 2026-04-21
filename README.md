# Atari Breakout — 16-bit x86 Assembly (DOS)

A fully playable Breakout clone written in **real-mode 16-bit x86 Assembly (NASM)**, running in DOS via DOSBox. Built with direct video memory writes, PC speaker sound, and mouse input — no libraries, no OS abstractions.

---

## Features

- ASCII art title screen with "ATARI BREAKOUT" rendered in block characters
- Two levels with increasing difficulty
- Mouse/trackpad control for the paddle (via INT 33h)
- PC speaker sound effects — brick hit, paddle bounce, life lost
- Dropping items in Level 2 — catch `$` (green) for +20 pts, avoid `#` (red) or lose a life
- 3 lives per game session
- Score tracking across levels
- Direct VGA text mode rendering (0xB800 segment, 80x25)

---

## Controls

| Input | Action |
|---|---|
| Move Mouse/Trackpad Left-Right | Move paddle |
| `1` (Main Menu) | Start Game |
| `2` (Main Menu) | View Instructions |
| `3` (Main Menu) | Exit |
| `ESC` | Return to menu / Exit game |

### Paddle Bounce Zones

The paddle is divided into 5 zones. Where the ball hits determines the angle:

```
[Sharp Left][Left][Straight][Right][Sharp Right]
```

---

## Scoring

| Action | Points |
|---|---|
| Break a brick | +10 pts |
| Catch `$` drop (Level 2) | +20 pts |
| Catch `#` drop (Level 2) | -1 life |

---

## Levels

**Level 1 — Classic Mode**
- 4 rows of bricks (48 total)
- No drops
- Clear all bricks to advance

**Level 2 — Chaos Mode**
- 5 rows of bricks (60 total)
- Bricks drop `$` (good) and `#` (bad) items on destruction
- Score carries over from Level 1
- Clear all bricks to win

---

## Project Structure

```
AttariBreakOutAsm/
├── BreakOut.asm       # Full source — 16-bit x86 NASM assembly
└── BreakOut.com       # Compiled DOS COM binary (run this)
```

---

## How to Build

### Prerequisites

- [NASM](https://www.nasm.us/) — Netwide Assembler
- [DOSBox](https://www.dosbox.com/) — DOS emulator

### Assemble

```bash
nasm -f bin BreakOut.asm -o BreakOut.com
```

The `-f bin` flag produces a flat binary COM file — no linker needed.

---

## Running on Linux

### 1. Install DOSBox

```bash
# Arch Linux
sudo pacman -S dosbox

# Ubuntu/Debian
sudo apt install dosbox

# Fedora
sudo dnf install dosbox
```

### 2. Launch DOSBox and mount the project directory

```bash
dosbox
```

Inside DOSBox:

```
mount c /home/YOUR_USERNAME/PROJECTS/AttariBreakOutAsm
c:
BreakOut.com
```

Or pass it directly from terminal:

```bash
dosbox -c "mount c ~/PROJECTS/AttariBreakOutAsm" -c "c:" -c "BreakOut.com"
```

---

## Running on Windows

### 1. Install DOSBox

Download from [https://www.dosbox.com/download.php](https://www.dosbox.com/download.php) and install.

### 2. Mount and run

Open DOSBox, then:

```
mount c C:\Users\YOUR_USERNAME\PROJECTS\AttariBreakOutAsm
c:
BreakOut.com
```

Or add to `dosbox.conf` under `[autoexec]`:

```ini
[autoexec]
mount c C:\path\to\AttariBreakOutAsm
c:
BreakOut.com
```

---

## Running on macOS

### 1. Install DOSBox via Homebrew

```bash
brew install dosbox
```

### 2. Mount and run

```bash
dosbox
```

Inside DOSBox:

```
mount c ~/PROJECTS/AttariBreakOutAsm
c:
BreakOut.com
```

---

## Technical Notes

- **Architecture:** Real-mode 16-bit x86, COM format (`ORG 0x100`)
- **Video:** Direct writes to VGA text buffer at segment `0xB800`
- **Sound:** PC speaker via ports `0x42`, `0x43`, `0x61`
- **Mouse:** INT 33h (DOS mouse services)
- **Keyboard:** INT 16h (BIOS keyboard services)
- **Exit:** DOS INT 21h (`AX=0x4C00`)
