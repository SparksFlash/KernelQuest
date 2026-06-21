# KernelQuest

> **Interactive OS Learning & Simulation System**

KernelQuest is a terminal-based educational tool that simulates core Operating System concepts — right inside your terminal. It boots like a real OS, drops you into an interactive shell, and lets you explore scheduling, memory, file systems, deadlock, synchronization, and more — all with real algorithm implementations and live visualizations.

---

## Features

| Module | Description | Algorithms / Topics |
|---|---|---|
| `sched` | Process Scheduling | FCFS, SJF, SRTF, Round Robin, Priority, MLFQ |
| `mem` | Memory Management | Paging, FIFO, LRU, Optimal, Clock, Buddy System |
| `fs` | Virtual File System | Inodes, FAT, Permissions, Tree view |
| `disk` | Disk Scheduling | FCFS, SSTF, SCAN, C-SCAN, LOOK, C-LOOK |
| `deadlock` | Deadlock Detection | Banker's Algorithm, RAG, Recovery |
| `sync` | Synchronization | Dining Philosophers, Producer-Consumer, Reader-Writer, Semaphore |
| `dashboard` | Live System Dashboard | Real-time 4-panel system monitor |
| `learn` | Linux Learning Center | Lessons, practice challenges, quiz, cheatsheet |

---

## Getting Started

### Prerequisites

- Python 3.10+
- pip

### Installation

```bash
git clone https://github.com/YOUR_USERNAME/KernelQuest.git
cd KernelQuest
pip install rich prompt_toolkit
python main.py
```

---

## Usage

KernelQuest boots with an animated kernel-style startup sequence, then opens an interactive shell with tab-completion and command history.

```
KernelQuest [/]> help
KernelQuest [/]> sched add P1 --burst=5 --arrival=0
KernelQuest [/]> sched add P2 --burst=3 --arrival=1
KernelQuest [/]> sched run --algo=sjf
KernelQuest [/]> sched compare

KernelQuest [/]> mem init --frames=4
KernelQuest [/]> mem pagefault --algo=lru --ref=1,2,3,4,1,2,5
KernelQuest [/]> mem compare

KernelQuest [/]> deadlock init --processes=P0,P1,P2 --resources=R0,R1,R2
KernelQuest [/]> deadlock check

KernelQuest [/]> sync dining --philosophers=5 --steps=10 --animate

KernelQuest [/]> dashboard
```

Type `help <module>` for detailed usage of any module.

---

## Project Structure

```
KernelQuest/
├── main.py              # Entry point
├── shell.py             # Interactive shell & command dispatcher
├── modules/
│   ├── scheduler.py     # Process scheduling algorithms
│   ├── memory.py        # Memory management & page replacement
│   ├── filesystem.py    # Virtual file system (inode + FAT)
│   ├── disk.py          # Disk scheduling algorithms
│   ├── deadlock.py      # Deadlock detection & Banker's algorithm
│   ├── sync.py          # Synchronization problem simulations
│   ├── dashboard.py     # Live system dashboard
│   └── learn.py         # Linux learning center
└── ui/
    ├── boot.py          # Animated boot sequence
    ├── theme.py         # Terminal color theme
    └── widgets.py       # Shared UI components
```

---

## Built With

- [Rich](https://github.com/Textualize/rich) — Terminal UI rendering
- [prompt_toolkit](https://github.com/prompt-toolkit/python-prompt-toolkit) — Interactive shell with autocomplete

---

## License

MIT
