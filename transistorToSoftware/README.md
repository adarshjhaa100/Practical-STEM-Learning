# Transistor → Software

Two roadmaps that take you from a single CMOS transistor to a **web browser running on a computer you designed yourself** — with every tool in between being free, open-source, and genuinely used in industry.

| Path | File | Flavor |
|---|---|---|
| **Hardware path** | [`hardware-path.md`](hardware-path.md) | Real electrons: breadboarded MOSFET gates, your CPU on an FPGA board, an ESP32 as your network card, optional real silicon from an open-source fab shuttle |
| **Software-only path** | [`software-path.md`](software-path.md) | 100% simulation: your laptop is the fab, the test bench, and the machine itself; zero parts to buy, zero proprietary tools |

Both paths share the same spine. Do one and the other is a *port*, not a rewrite.

---

## 1. The one-machine philosophy

You design **one machine** — call it **Machine M** — and everything you ever write (bootloader, assembler, compiler, OS, shell, browser) targets only Machine M, forever. The machine exists in several interchangeable *bodies*:

```text
                  ┌──────────────────────────────────────────────┐
                  │         MACHINE M  (your spec, v1.x)         │
                  │   RV32IM core + memory map + devices         │
                  └─────────────────────┬────────────────────────┘
                                        │  same spec, same ELF binaries
         ┌──────────────────────────────┼──────────────────────────────┐
         ▼                              ▼                              ▼
   BODY 1: RTL                    BODY 2: YOUR VM               BODY 3: REFERENCE
   Your Verilog in                Your own full-system          Renode model of M;
   Verilator, cycle-accurate,     emulator written in C —       QEMU (stock `virt`
   SDL2 framebuffer/keyboard.     fast, snapshot-capable,       machine) as an OS
   On the hardware path, a        your daily driver.             portability target.
   small config also runs on
   real FPGA silicon.
```

**The trinity test (the discipline that holds the whole project together):** every ELF binary you build must run *identically* on every body it fits on. The moment two bodies disagree, you have found a bug — usually in your spec, not your code.

### Machine M specification v1.0 (canonical — both paths use this)

One page, kept in version control, treated as law. Every layer below consumes it.

```text
Base ISA:      RV32IM, little-endian (M+U privilege modes arrive in v1.1)

0x0000_0000    ROM      64 KiB   boot code + ROM monitor (peek/poke/load/go)
0x1000_0000    RAM      4 MiB+   bodies may offer more; drivers must probe
0x2000_0000    UART     4 regs   RX, TX, status (bit0=tx busy, bit1=rx ready), baud
0x2001_0000    TIMER    mtime lo/hi, mtimecmp lo/hi, 100 Hz tick
0x2002_0000    GPIO     16 pins  value + direction
0x2003_0000    SPI      SD card + (hardware path) ESP32 link
0x2004_0000    VRAM     640x400, byte-per-pixel palette, top-left origin
0x2005_0000    KBD      scancode FIFO, 16 deep
0x2006_0000    NIC      ring buffer (reserved in v1.0, implemented in v1.1;
                        hardware path = ESP32 modem, software path = libslirp/TAP)
```

---

## 2. The artifact continuity map

The point of this project: **nothing you build is throwaway.** Each artifact flows into the next stage's tools. This is the real industrial chain, stated honestly:

| Artifact | Produced in / by | Consumed downstream by |
|---|---|---|
| SPICE decks + DC/transient sweeps of your gates | Phase 0 — eSim/KiCad driving **ngspice** | Cell characterization numbers → your cell library |
| **Cell library** (`.lib` Liberty timing + Verilog models + GDS) | Phase 0 — ngspice + **Magic** layouts, inspected in **KLayout** | **Yosys** techmapping, **OpenSTA** timing, **LibreLane** place-and-route → GDSII |
| Extracted post-layout netlists (PEX) | Phase 0 — Magic extraction | **ngspice** post-layout simulation — the loop closes |
| **Machine M spec** (this page) | You | Your Verilog RTL, your emulator, Renode `.repl` model, OS HAL + drivers, assembler/compiler target, browser platform layer |
| **One RTL codebase** | Phases 1–2 — verified by **Verilator + cocotb + riscv-tests** | Three backends, unchanged: **Verilator** (simulation), **Yosys+nextpnr** (bitstream, hardware path), **Yosys+LibreLane** (GDSII virtual tapeout, software path) |
| ELF binaries | Phase 2 on — your assembler → your compiler → RISC-V GNU toolchain | Every body — enforced by the trinity test |
| **One OS with a thin HAL** | Phase 5 — xv6-riscv port, then your own | Runs on Machine M bodies **and on QEMU's stock `virt` machine** — the HAL is how "my OS runs on QEMU too" becomes true |
| lwIP NIC driver | Phase 7 | Same driver interface for the ESP32 modem (hardware path) or the virtual NIC via libslirp/TAP (software path) |
| CHIP-8 VM, Lisp, editor, browser | Phases 3–7 — compiled by *your* compiler | Any machine your OS runs on |

### Three honesty notes (read these)

1. **ngspice does not "feed" Verilator directly.** The shared artifacts between the transistor world and the RTL world are the **cell library** (ngspice characterizes it; Yosys/OpenSTA/LibreLane consume it) and the **machine spec**. Verilator simulates the same design at the behavioral level. Keep the SPICE truth and the Verilog model of a cell agreeing — that discipline *is* the continuity.
2. **"My OS runs on QEMU"** is achieved the way real operating systems achieve portability (think Linux): a small platform/HAL layer in your OS supports two machines — Machine M (your design) and QEMU's stock RISC-V `virt` machine. The advanced alternative — patching QEMU with a custom machine model of Machine M, upstream-style — is listed as a stretch goal in both paths.
3. **The hardware path has exactly one non-open step.** The Shrike Lite's ForgeFPGA bitstream is generated by Renesas GoConfigure (free of cost, but proprietary, Windows, account required). Everything before that step is FOSS; your RTL stays portable Verilog so this step is a translation, never a design constraint. A later optional ECP5 board removes even this exception.

---

## 3. The shared toolchain (all FOSS, all industry-grade)

| Domain | Tools | Why it counts as industrial |
|---|---|---|
| Transistor-level | **ngspice**, **eSim**, KiCad, Falstad CircuitJS1 | ngspice descends from Berkeley SPICE, the original industrial circuit simulator; it is the simulation engine inside eSim (IIT Bombay) and KiCad, and the sign-off simulator for the SKY130 open PDK |
| Silicon layout | **SKY130 PDK**, **Magic**, **KLayout**, Netgen | SKY130 is a real production 130 nm PDK, open-sourced; Magic is the classic Berkeley VLSI layout tool and the DRC/PEX engine for SKY130; KLayout is the industry-standard GDS viewer |
| RTL simulation | **Verilator**, Icarus Verilog, **cocotb**, GTKWave/Surfer | Verilator is the open RTL simulator used across the silicon industry; cocotb is a Python testbench framework with real commercial adoption |
| Synthesis & P&R | **Yosys**, **nextpnr**, openFPGALoader | The complete open flow for iCE40/ECP5 FPGAs; the same Yosys front-end feeds LibreLane for ASICs |
| ASIC flow & timing | **LibreLane** (formerly OpenLane 2), **OpenSTA** | LibreLane is the production RTL→GDSII flow used for actual ChipFoundry tapeouts; OpenSTA is the open static-timing-analysis engine in that flow |
| Emulation | **QEMU**, **Renode**, TinyEMU/rv32emu (study) | QEMU is the reference open full-system emulator; Renode is Antmicro's industrial embedded-systems emulator |
| Toolchain | **RISC-V GNU toolchain** (gcc/binutils/gdb), **picolibc**, chibicc, Python | The real GNU compiler stack; picolibc is a production embedded libc; chibicc is a famously readable small C compiler to retarget |
| OS | **xv6-riscv**, OSTEP, **lwIP** | xv6 is MIT's teaching Unix; lwIP is the TCP/IP stack shipped in millions of embedded devices |
| Browser | **browser.engineering** book+code, **libpng**, **QuickJS**, SDL2 | A free browser-engineering textbook with open code; QuickJS is a production-grade embeddable JS engine; SDL2 is the standard open media layer |

---

## 4. How to choose, and what it costs

| | Hardware path | Software-only path |
|---|---|---|
| Time (8–12 h/week) | ~30 months | ~22–26 months |
| Money | ~₹1,500 core parts (Shrike Lite + ESP32 assumed present); ~₹6,500 with the optional ECP5 board | ₹0 |
| You get | The feel of real electrons; "it runs on silicon I touched" | Determinism, snapshots, no 1,120-LUT ceiling, 100% FOSS with zero exceptions |
| You miss | Determinism, cheap time-travel debugging | The smell of solder |

**Rule of thumb:** if you've never made an LED blink, take the hardware path. If you've already done electronics basics (see [`../Electronics-PEI.md`](../Electronics-PEI.md)) and want the computer-science depth, take the software path. The artifact continuity map guarantees nothing is wasted if you switch.
