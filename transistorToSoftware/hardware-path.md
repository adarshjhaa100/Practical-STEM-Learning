# Transistor → Software — Hardware Path

From a single MOSFET on a breadboard to a web browser running on a computer **you designed**, with your OS, your compiler, your network stack — and every tool in between free, open-source, and industry-grade.

**Hardware assumed:** a laptop, a **Vicharak Shrike Lite** (RP2040 + Renesas ForgeFPGA SLG47910, 1,120 LUTs), and an **ESP32** dev board. Nothing else is mandatory.

**Read [`README.md`](README.md) first** — it defines Machine M, the trinity test, and the artifact continuity map that this path follows.

---

## 0. What you end up with (the destination)

By the end of this journey you will have, in version control, all FOSS except one flagged step:

- A characterized **CMOS cell library** (schematic, SPICE, layout, GDS) made by your own hands
- **M8**, your own 8-bit CPU, running on real FPGA silicon
- **Machine M**: an RV32IM SoC (CPU + UART + timer + GPIO + SPI + framebuffer + keyboard + NIC) that exists as Verilog RTL, as your own C emulator ("the VM"), as a Renode model — and in a small configuration on your Shrike Lite
- A ROM monitor, an assembler, a linker, and a **C compiler you wrote**, retargeted to your ISA
- **Your own Unix-like OS** with processes, a filesystem, and a shell — which also runs on stock QEMU
- A Lisp, a CHIP-8 VM, and finally **a web browser** fetching pages over Wi-Fi through an ESP32 acting as your network card

## 1. Ground rules

1. **One machine.** Everything targets Machine M (spec in `README.md`). No side quests to other architectures.
2. **Sim-first, always.** Develop on Verilator/emulator; deploy to the FPGA last. Never debug hardware you haven't simulated.
3. **The trinity test on every milestone.** Same ELF on Verilator, your emulator, and (where it fits) the FPGA. Disagreement = a bug in the spec = a good day.
4. **The one proprietary step, contained.** The SLG47910 bitstream comes out of Renesas **GoConfigure Software Hub** (free of cost, but proprietary, Windows, needs an account). It gets exactly one job: eat your already-verified portable Verilog. If it ever fights you, drop back to simulation — the journey does not depend on it. (An optional ECP5 board in Phase 2 removes even this exception, with a 100% FOSS flow.)
5. **One repo per layer**: `m-spec`, `m-cells`, `m-rtl`, `m-emu`, `m-asm`, `m-cc`, `m-os`, `m-browser` — all orbiting the Machine M spec document.

### The artifact chain on this path

```text
ngspice/eSim ──► cell library (.lib + Verilog + GDS) ──► Magic PEX ──► ngspice (post-layout, loop closed)
                                                        │
Verilog RTL ──► Verilator (verification) ──┬─► GoConfigure ──► Shrike FPGA (small config)
                                           └─► [optional ECP5: Yosys+nextpnr ──► full machine]
Machine M spec ──► RTL, M32-emu (C), Renode .repl, OS HAL/drivers
Your toolchain ──► ELF ──► runs on every body (trinity test)
Your OS (HAL) ──► Machine M bodies + QEMU stock `virt`
lwIP driver ──► ESP32 modem (UART/SPI) or virtual NIC — same interface
```

---

## 2. Phase 0 — Transistors → gates (4–6 weeks)

**Goal:** touch real electrons before you touch HDL. Understand why NAND is universal, why CMOS, what delay and fanout mean — in silicon *and* on the bench.

**Build, in order:**
1. Breadboard: inverter from a 2N7000 + pull-up → NAND from 2 NMOS → add a BS250 (PMOS) → true CMOS NAND → NOR, XOR (from NANDs) → half/full adder
2. Breadboard: SR latch → D latch → D flip-flop → 4-bit register → 4-bit ripple adder → ring counter
3. For every breadboard gate: a matching **ngspice** deck (schematic drawn in **eSim** or KiCad) — DC transfer curve, transient, propagation delay
4. The industrial deep-cut: lay out your CMOS NAND and DFF **in SKY130** using **Magic**, run DRC, extract with parasitics (PEX), re-simulate in ngspice, and view the GDS in **KLayout**. Compare schematic vs. layout delay.

**Tools:** ngspice · eSim · KiCad · Magic · KLayout · Falstad CircuitJS1 (browser intuition) · breadboard + ~20× 2N7000, ~10× BS250, LEDs, resistors, buttons

**Reading:** *Nand2Tetris* Part 1 (free videos) · *CODE* by Charles Petzold · All About Circuits free textbook

**Exit criteria:** breadboarded 4-bit adder works; ngspice plots you can explain (VTC, delay, shoot-through); a DRC-clean SKY130 NAND and DFF of your own layout whose PEX simulation matches your schematic truth.

---

## 3. Phase 1 — HDL and your first CPUs (2–3 months)

**Goal:** fluency in Verilog and the professional open-source verification stack; two CPUs designed by you.

**Build:**
1. **Nand2Tetris projects 1–5** in their open-source simulator — your first ALU, registers, and a toy CPU. Fast, guaranteed wins.
2. Rebuild the same ideas in real **Verilog**: full adder → ALU → register file → **M8, your microcoded 8-bit CPU** (~400–700 LUTs — fits the Shrike with room to spare). Write a tiny Python assembler for it.
3. Verify M8 with **cocotb** testbenches in **Verilator**, waveforms in **GTKWave**/**Surfer**.
4. **Deploy M8 to the Shrike Lite** (the GoConfigure step): RP2040 (running FOSS **Pico SDK** firmware) feeds a program over the FPGA↔MCU bridge; the FPGA blinks LEDs and echoes UART.
5. **RV32I single-cycle core** in Verilog (later a 3-stage pipeline), validated against the official **riscv-tests** suite in Verilator. Read **SERV** (the bit-serial RISC-V CPU, a few hundred LUTs) and **PicoRV32** sources like literature.

**Reading:** Bruno Levy's *learn-fpga* (free book — builds a RISC-V SoC step by step) · *RISC-V From Scratch* blog · ZipCPU blog · LowRISC Verilog style guide

**Exit criteria:** M8 runs a real program on your Shrike, program fed by your own loader on the RP2040; RV32I passes riscv-tests in simulation.

---

## 4. Phase 2 — Machine M, the computer (2–3 months)

**Goal:** write the spec that rules everything after, build the full SoC, and meet your computer for the first time.

**Build:**
1. Freeze **Machine M Specification v1.0** (memory map in `README.md`).
2. SoC in Verilog: a simple bus (Wishbone-class or your own), UART, timer, GPIO, SPI master, **framebuffer**, keyboard port. C++ device models on the Verilator side: framebuffer in an **SDL2** window, keyboard from SDL2 events, UART on stdio.
3. **ROM monitor** firmware: peek/poke/dump/load/go over the serial port — your first bare-metal program, hand-assembled initially, then assembled by your Phase 4 tooling.
4. Build the **RISC-V GNU toolchain** from source; from now on `riscv32-unknown-elf-gcc` produces your binaries.
5. **Small config on real silicon:** SERV-class bit-serial RV32I + UART in the SLG47910, with the **RP2040 as southbridge** — it holds RAM in its 264 KB SRAM, serves it over the bridge, and bridges USB-serial. Architecturally identical to the early micros with off-chip RAM.

**Optional (removes the last proprietary step):** an ECP5 board — e.g. Muse Lab i9 (Lattice LFE5U-45F, 44K LUTs, 8 MB SDRAM, ~₹4,900 in India) — gives a **100% FOSS flow**: Yosys + nextpnr-ecp5 + openFPGALoader. The *full* Machine M runs on it unchanged, because your RTL was always portable.

**Exit criteria:** you type into a terminal and the monitor prompt answering comes from *your* CPU on *your* board; the same monitor ELF runs in Verilator. First trinity test passes.

---

## 5. Phase 3 — The VM (6–8 weeks)

**Goal:** your own full-system emulator — fast, scriptable, and the body you'll use daily.

**Build:**
1. Warm-up: a **CHIP-8 interpreter** in C. Two weekends, classic first VM.
2. **M32-emu**: a full-system emulator of Machine M in C — RV32IM interpreter, CSRs, ELF loader, MMIO devices, UART→stdio, framebuffer→SDL2, and a **GDB remote stub** so `riscv32-unknown-elf-gdb` single-steps *your* machine.
3. Model Machine M in **Renode** (`.repl` platform file) as the independent third body.
4. Port CHIP-8 **onto Machine M** — your first "program that hosts a VM on your designed computer."

**Study:** TinyEMU (Fabrice Bellard) and rv32emu sources; keep **QEMU** installed as a reference.

**Exit criteria:** one ELF binary runs byte-identically on Verilator, M32-emu, Renode, and (small config) the Shrike; gdb attaches to all of them. The trinity is complete.

---

## 6. Phase 4 — Assembler and C compiler (2–3 months)

**Goal:** own the toolchain.

**Build:**
1. **asm-M**, your RV32IM assembler in Python, and **ld-M**, a simple linker.
2. **tiny-cc**: your own C compiler targeting RV32, based on **chibicc** (Rui Ueyama's famously readable small compiler) or *Writing a C Compiler* (Nora Sandler) — emitting assembly through your own assembler.
3. A small libc (syscall stubs, `malloc`, string, stdio-over-UART), with **picolibc** as the production-grade reference.
4. **The sacred milestone — self-hosting:** your compiler running *on Machine M* (via M32-emu), compiling itself.

**Exit criteria:** `make` produces `hello.elf` that greets you from every body; your compiler passes a real C test suite.

---

## 7. Phase 5 — The OS (4–6 months)

**Goal:** a Unix-like OS for Machine M — which also runs on stock QEMU.

**Build:**
1. Extend your core: M-mode + U-mode, CSRs, trap handling. (Pragmatic fork: temporarily instantiate **Ibex** (Western Digital, shipped in commercial silicon) or **VexRiscv** — both FOSS — so OS progress never blocks on RTL bugs; swap your core back when ready.)
2. **Port xv6-riscv** (MIT's teaching OS) to Machine M's memory map. Guaranteed success, and you read every line.
3. **Write your own OS** with a thin **HAL**: boot → UART printf → page allocator → U-mode processes → traps/syscalls → a small filesystem on SPI flash/SD → `fork/exec/wait` → shell. The HAL is what lets the same kernel support **Machine M and QEMU's stock `virt` machine** — exactly how real OSes are portable.
4. *Stretch:* a custom **QEMU machine model** of Machine M (a new board in QEMU's `hw/riscv/`) so QEMU runs your OS as Machine M itself, upstream-style.

**Reading:** OSTEP (free) · xv6 commentary (free PDF) · RISC-V privileged spec · osdev wiki

**Exit criteria:** multi-process OS + shell + filesystem on the emulator and Verilator; the QEMU `virt` port boots to shell; a stripped build reaching the shell on the Shrike (SERV-class cores are slow — even getting there is a legendary demo).

---

## 8. Phase 6 — Programs and self-hosting (2–3 months)

**Build:** `sh`, `ls`, `cat`, `echo`; a line editor; a **tiny Lisp** (*Build Your Own Lisp*, free online) or BASIC; Snake on the framebuffer; and the poetry moment — **your CHIP-8 VM ported to run as a user program on your OS**. A VM, inside an OS, on a CPU you designed, running in an emulator you wrote.

**Exit criteria:** boot Machine M → log in → edit and run a Lisp function entirely *on* your machine.

---

## 9. Phase 7 — Networking and the browser (3–5 months)

**Goal:** the finale. The ESP32 becomes your network card.

**Build:**
1. **ESP32 as Wi-Fi modem** (its job on this path): flash **ESP-IDF** (Apache-2.0, Espressif's production SDK) firmware exposing an AT-style command interface on Machine M's UART/SPI: "connect, GET this URL, stream me the bytes." It also hosts the demo web server. (During development a socket↔serial bridge script stands in for it; swap the real ESP32 in at the end.)
2. Networking depth, two levels:
   - **Level 1 (do first):** TCP/HTTP stays on the ESP32; Machine M parses the byte stream.
   - **Level 2 (industrial):** port **lwIP** (the TCP/IP stack in millions of embedded devices) to your OS, driving the same UART/SPI link via SLIP/PPP.
3. **The browser**, following *Web Browser Engineering* (browser.engineering — free book, open code): URL parsing → HTTP client → HTML parser → DOM → layout engine → text rendering on your framebuffer with a bitmap font → keyboard navigation and links.
4. Stretch: a CSS subset, PNG images (**libpng**), JavaScript via **QuickJS** (MIT, production-grade embeddable engine) — real JS, in your browser, on your machine.

**The final demo:** boot Machine M → your OS → your shell → `browser http://esp32.local/hello.html` → the ESP32 serves the page over Wi-Fi → your machine fetches, parses, lays out, and paints it → you press Tab and follow a link. From a MOSFET to a browser.

---

## 10. Optional — real silicon (the crown jewel)

Get your Phase 0 cells or a small block of your CPU **fabricated** on actual silicon through **TinyTapeout** (~$100–300 per slot), whose shuttles run the same open-source flow you already know: Verilog → Yosys → **LibreLane** → SkyWater SKY130 (via ChipFoundry shuttles), GlobalFoundries 180 nm (wafer.space), or IHP 130 nm. Your GDSII from Phase 0's Magic/KLayout work is exactly what they take. (IHP shuttles currently loan chips rather than sell them — read current terms.)

---

## 11. Shopping list (India, ~₹1,500 core)

| Item | ₹ |
|---|---:|
| Breadboard kit + jumper wires | 200 |
| ~20× 2N7000 (NMOS), ~10× BS250 (PMOS) | 150 |
| Resistor kit, LEDs, tactile buttons, a few 74HC00 for comparison | 350 |
| MicroSD breakout (SPI mass storage) | 100 |
| Optional: ILI9341 SPI TFT (real display via the RP2040 southbridge) | 400 |
| Optional, Phase 2+: Muse Lab i9 ECP5 board (100% FOSS full machine) | ~4,900 |

Assumed already owned: Shrike Lite, ESP32, laptop, USB-C data cables.

## 12. Timeline and cadence

At 8–12 h/week the phases above sum to ~18–27 months; add integration and rework between phases and plan for **~30**. Every phase ends in a demo — protect demo days; they are morale infrastructure.

| Phase | Months |
|---|---:|
| 0 — transistors → gates | 1–1.5 |
| 1 — HDL + M8 + RV32I | 2–3 |
| 2 — Machine M SoC | 2–3 |
| 3 — the VM | 1.5–2 |
| 4 — assembler + compiler | 2–3 |
| 5 — the OS | 4–6 |
| 6 — programs | 2–3 |
| 7 — networking + browser | 3–5 |

## 13. Anti-stuck rules

- **Sim-first** (always), **trinity test** (every milestone), **timebox GoConfigure** (one job only).
- When stuck >2 days: shrink the failing test to one instruction/packet/pixel, or snapshot and bisect on the emulator.
- Communities: r/FPGA, r/RISCV, osdev.org forums, Renode/TinyTapeout Discord, Vicharak's own Discord and `shrike_projects` repo (built for exactly this journey).
