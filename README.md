## hi, im Sheheryar 👋

software engineer in the UAE. i build systems-level projects end to end: chips, programming languages, microkernels, robotics, AI and game engines. i like ambitious ideas, building things from scratch, and software u can clone and run

[sheheryar.xyz](https://sheheryar.xyz) · [all my projects](https://sheheryar.xyz/projects) · [email](mailto:hello@sheheryar.xyz)

at the start of every year i write down the projects i want to build that year, then go through the list one at a time and give each one up to two months. thats why the ones below go deep: each gets enough time to be designed, built, tested and documented properly instead of being a weekend prototype.

### ⭐ [Khatam-V](https://github.com/hexa3/khatam-v) · [writeup](https://sheheryar.xyz/khatam-v/) · [▶ play Starfall in ur browser](https://hexa3.github.io/khatam-v/)

<img src="https://raw.githubusercontent.com/hexa3/khatam-v/main/images/web-player.png" width="560" alt="Starfall running in the Khatam-V web player">

a game console on one [Tiny Tapeout](https://tinytapeout.com/) chip (4x2 tiles on GF180). an RV32E + Zmmul [RISC-V](https://riscv.org/) CPU runs C straight from SPI flash, with PSRAM on the same four QSPI wires, and a GPU with no framebuffer works out every 640x480 VGA pixel in one clock: four Islamic eight-pointed-star (khatam) patterns, shape and bitmap sprites, and hardware collision detection. a three-voice sound chip drives one PWM pin. the launch game, Starfall, runs in Verilog simulation, on an FPGA, and now in ur browser.

### ⭐ [Tumble](https://github.com/hexa3/tumble) · [writeup](https://sheheryar.xyz/tumble/)

<img src="https://raw.githubusercontent.com/hexa3/tumble/main/hardware/release/renders/face-iso.png" width="420" alt="Render of the Tumble LED face board">

the sequel to [tinydie](https://github.com/hexa3/tinydie): a die whose pips act like real little discs. tilt it and they roll, shake it and they bounce off the walls, then they settle on a random face with a haptic thud. three stacked 50x50 mm boards: an 11x11 LED face on an IS31FL3733B, an STM32G041 core with an accelerometer, haptics and an avalanche-noise entropy source, and a USB-C battery base. d4 through d100. the randomness is checkable over USB serial: SP 800-90B health tests feed a BLAKE2s pool into ChaCha20.

### [Cartpole18](https://github.com/hexa3/cartpole18) · [live demo](https://cartpole18.netlify.app)

<img src="https://raw.githubusercontent.com/hexa3/cartpole18/main/docs/live-demo.png" width="560" alt="The 18-link pendulum balanced upright on its cart in the browser">

an 18-link inverted pendulum balanced on a cart by one linear motor, in Rust, running in the browser with WebAssembly. a 1 kHz LQR controller designed in double-double (~32 digit) precision keeps the whole chain upright and recovers from pushes on any link.

### [Redoubt OS](https://github.com/hexa3/redoubt-os) · [writeup](https://sheheryar.xyz/redoubt-os/)

a capability-safe Rust microkernel for locked-down appliances: ring-3 services, a verified program store, signed A/B updates that roll back on their own, encrypted storage, supervision, and a working shell in QEMU.

### more

| | |
|---|---|
| **chips and hardware** | [tinydie](https://github.com/hexa3/tinydie) · [ttgf-sram-template](https://github.com/hexa3/ttgf-sram-template) · [Night Sky for TRMNL](https://github.com/hexa3/trmnl-night-sky) |
| **languages and systems** | [Torque](https://github.com/hexa3/torque) · [minamilist](https://github.com/hexa3/minamilist) · [chipper](https://github.com/hexa3/chipper) · [Memex](https://github.com/hexa3/memex) |
| **robotics and simulation** | [Helios](https://github.com/hexa3/helios) · [Drag Sim](https://github.com/hexa3/drag_sim) · [Smart Trash Sorter](https://github.com/hexa3/smart-trash-sorter) |
| **games** | [ChessForge](https://github.com/hexa3/chessforge) · [Block Craftz](https://github.com/hexa3/block_craftz) · [One More Game](https://github.com/hexa3/one-more-game) · [The Mannequin in the Dead Mall](https://github.com/hexa3/the-mannequin-in-the-dead-mall) · [Crouton](https://github.com/hexa3/crouton) · [ChimeApple67](https://github.com/hexa3/chimeapple67) |
| **apps** | [Starwise](https://github.com/hexa3/starwise) · [Focus Buddy](https://github.com/hexa3/focus-buddy) · [Bell Schedule](https://github.com/hexa3/bell-schedule) · [CodeForces](https://github.com/hexa3/CodeForces-1) |

i keep coming back to clear languages, capability boundaries, deterministic behaviour, transparent algorithms, local-first software, and tools that make hard ideas easier to understand.
