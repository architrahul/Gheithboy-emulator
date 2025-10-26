# 🎮 GheithBoy Emulator

A **pixel-accurate Game Boy emulator** written in **C++** using **SDL2** for graphics and input.  
Developed as a final project for a Computer Architecture course by **Archit Patil**, **Jai Nagaraj**, **Ella Whitney**, and **Rishi** (Apr 2025).

---

## Features

- **CPU Emulation:** Implements the SM83 CPU core with full instruction set.
- **PPU (Picture Processing Unit):** Handles background, window, and sprite rendering.
- **Accurate Timing:** Supports hardware timers and interrupt handling.
- **Input Handling:** Maps keyboard input to Game Boy controls.
- **Graphics & Audio:** Uses SDL2 for display and input (audio in progress).
- **ROM Support:** Can run multiple no-MBC Game Boy ROMs included in the repository.
- **Performance:** Streamlined event loop and optimized PPU to achieve **60 FPS** emulation.

---

## Technical Overview

- **Language:** C++  
- **Graphics & Input:** SDL2  
- **Architecture:** Semi-asynchronous main loop for parallel CPU–PPU timing.  
- **Memory:** Emulates memory-mapped I/O and VRAM for sprite/background rendering.  
- **Performance:** Designed for accuracy and stability across ROMs.

---

## Setup

### Install Dependencies
#### macOS (Homebrew)
```bash
brew install sdl2
