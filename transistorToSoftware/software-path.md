# Transistor → Software — Software-Only Path

From a simulated CMOS transistor to a web browser running on a computer **you designed** — with your OS, your compiler, your network stack. No physical parts, no FPGA boards, no soldering: your laptop is the fab, the test bench, and the machine itself. **100% of the software in this path is free and open-source, with zero exceptions** — there is no proprietary last-mile step here, because there is no vendor FPGA to program.

**Read [`README.md`](README.md) first** — it defines Machine M, the trinity test, and the artifact continuity map that this path follows. The hardware variant of this same journey is in [`hardware-path.md`](hardware-path.md).

---

## 0. What you end up with (the destination)

All of it in version control, all FOSS:

- A characterized **CMOS cell library** — schematic, SPICE, your own **SKY130 layouts**, GDS
- A **virtual tapeout**: your CPU taken through Yosys → LibreLane to a DRC-clean **GDSII** file — the exact flow that produces real chips — viewed in KLayout as it would be etched in 130 nm metal
- **Machine M**: an RV32IM SoC (CPU + UART + timer + GPIO + SPI + framebuffer + keyboard + NIC) existing as Verilog RTL in Verilator, as your own C emulator ("the VM"), and as a Renode model — with no FPGA's LUT ceiling, so the *full* machine runs everywhere
- A ROM monitor, an assembler, a linker, and a **C compiler you wrote**
- **Your own Unix-like OS** with processes, filesystem, shell — which also runs on stock QEMU
- A Lisp, a CHIP-8 VM, and finally **a web browser** fetching pages through a virtual network card

## 1. Ground rules

1. **One machine.** Everything targets Machine M (spec in `README.md`).
2. **Always two bodies running.** The moment Verilator and your emulator disagree, you've found a bug in your spec — that's the whole game.
3. **Snapshot ruthlessly.** Deterministic replay and whole-machine snapshots are your superpower here; hardware builders dream of this debugging. Use it.
4. **One repo per layer**: `m-spec`, `m-cells`, `m-rtl`, `m-emu`, `m-asm`, `m-cc`, `m-os`, `m-browser`.

### The artifact chain on this path

```text
ngspice/eSim ──► cell library (.lib + Verilog + GDS) ──► Magic PEX ──► ngspice (post-layout, loop closed)
                                                        │
Verilog RTL ──► Verilator (verification) ──► Yosys + LibreLane ──► GDSII virtual tapeout (KLayout)
Machine M spec ──► RTL, M32-emu (C), Renode .repl, OS HAL/drivers
Your toolchain ──► ELF ──► runs on every body (trinity test)
Your OS (HAL) ──► Machine M bodies + QEMU stock `virt`
lwIP driver ──► virtual NIC (libslirp / TAP / socket bridge) — same interface the hardware path uses for its ESP32
```

No breadboards, no GoConfigure, no LUT ceiling — but every artifact is identical in kind to the hardware path's, which is why you can switch between the paths at any phase and lose nothing.

---

## 2. Phase 0 — Transistors → gates, silicon-accurate (4–5 weeks)

**Goal:** the transistor stage without the breadboard — and paradoxically *more* physically accurate, because SPICE models real 130 nm silicon rather than a 2N7000 on a solderless board.

**Build, in order:**
1. Hand-write SPICE decks (schematic entry via **eSim** or KiCad, which drive **ngspice** underneath): NMOS inverter with resistor load → DC sweep, plot the voltage-transfer curve in gnuplot/matplotlib → CMOS NAND/NOR/XOR from **SKY130 PDK** transistor models → transient analysis, measure propagation delay, see shoot-through current.
2. Transmission gate, SR latch, D flip-flop — simulate feedback loops properly.
3. **Lay out your own silicon** (no fab needed): draw a CMOS NAND and a DFF **in SKY130** using **Magic**, run DRC, extract with parasitics (PEX), re-simulate in ngspice, and open the GDS in **KLayout**. Compare schematic-vs-layout delays.
4. Open SKY130's real standard cells in KLayout; find the actual transistors; match them against your own layouts.

**Tools:** ngspice · eSim (IIT Bombay's FOSS EDA) · KiCad · SKY130 PDK · Magic · KLayout · Falstad CircuitJS1 · optional historical flex: **IRSIM**, Berkeley's classic switch-level simulator

**Reading:** *Nand2Tetris* Part 1 (free videos) · *CODE* by Charles Petzold · All About Circuits

**Exit criteria:** ngspice plots you can explain (VTC, delay, shoot-through); a DRC-clean, PEX-simulating SKY130 NAND and DFF **of your own layout**.

---

## 3. Phase 1 — Nand2Tetris warm-up, then real HDL (6–8 weeks)

**Build:**
1. **Nand2Tetris projects 1–5** in their open-source simulator — the canonical pure-software NAND→CPU journey: ALU, registers, a toy CPU. Fast, guaranteed wins.
2. Translate the skill to the industrial flow: rebuild the ideas in real **Verilog**, tested with **cocotb** testbenches in **Verilator**, waveforms in **GTKWave**/**Surfer**.
3. **M8**, your microcoded 8-bit CPU — no LUT ceiling now, but keep it small; it's a teaching artifact and your first trinity member.
4. **RV32I single-cycle core** in Verilog, validated against the official **riscv-tests** suite in Verilator. Read **SERV** and **PicoRV32** sources like literature.

**Reading:** Bruno Levy's *learn-fpga* (free book) · *RISC-V From Scratch* blog · ZipCPU blog · LowRISC Verilog style guide

**Exit criteria:** RV32I passes riscv-tests; you can read a waveform dump the way you'd read a novel.

---

## 4. Phase 2 — Machine M, unchained (2 months)

**Goal:** the full SoC — bigger than any small FPGA could hold, because the only ceiling left is your laptop.

**Build:**
1. Freeze **Machine M Specification v1.0** (memory map in `README.md`), with the **NIC reserved** — planning ahead for Phase 7.
2. SoC in Verilog: bus, UART, timer, GPIO, SPI, **640×400 framebuffer**, keyboard port. C++ device models on the Verilator side: framebuffer in an **SDL2** window, keyboard via SDL2 events, UART on stdio.
3. **ROM monitor** firmware: peek/poke/dump/load/go over the serial port (stdio).
4. Build the **RISC-V GNU toolchain** from source (`riscv32-unknown-elf-gcc` from now on produces your binaries).
5. **The virtual tapeout capstone:** take M8 or your RV32I core through **Yosys → LibreLane** (the ChipFoundry production flow) to a DRC-clean **GDSII**; run **OpenSTA** on it for timing; open it in **KLayout** and look at your CPU as it would be etched in 130 nm metal. This is the software-world equivalent of the FPGA flash moment — and it's the exact flow real open-silicon tapeouts use.

**Exit criteria:** you type into a terminal and the monitor prompt answering comes from *your* CPU in simulation; you have a DRC-clean GDS of your own processor.

---

## 5. Phase 3 — The VM (6–8 weeks)

**Goal:** your own full-system emulator — the body you'll use daily, and your "VM" in the truest sense.

**Build:**
1. Warm-up: a **CHIP-8 interpreter** in C.
2. **M32-emu**: a full-system emulator of Machine M in C — RV32IM interpreter, CSRs, ELF loader, MMIO devices, UART→stdio, framebuffer→SDL2, and a **GDB remote stub**.
3. Model Machine M in **Renode** (`.repl` platform file) as the independent third body; keep **QEMU** installed as a reference.
4. Port CHIP-8 **onto Machine M**.

**Stretch goal only full-software can offer:** a **JIT** — translate RV32IM blocks to host x86/ARM. That's how QEMU works, and writing a tiny one is a masterclass.

**Study:** TinyEMU (Fabrice Bellard), rv32emu.

**Exit criteria:** one ELF runs byte-identically on Verilator, M32-emu, and Renode; gdb single-steps it everywhere.

---

## 6. Phase 4 — Assembler and C compiler (2–3 months)

Identical in substance to the hardware path — this phase never cared about hardware.

1. **asm-M** (RV32IM assembler in Python) and **ld-M** (simple linker).
2. **tiny-cc**: your own C compiler targeting RV32 — based on **chibicc** or *Writing a C Compiler* — emitting through your own assembler.
3. Small libc (syscall stubs, `malloc`, string, stdio-over-UART), **picolibc** as reference.
4. **Self-hosting:** your compiler running *on* Machine M (in M32-emu), compiling itself.

**Exit criteria:** `make` → `hello.elf` greets you from every body; your compiler passes a real C test suite.

---

## 7. Phase 5 — The OS (2–4 months)

Same arc as the hardware path, with two upgrades the sim-only world gives you:

1. Extend the core: M-mode + U-mode, CSRs, traps. (Or temporarily instantiate FOSS cores — **Ibex**, **VexRiscv** — so OS progress never blocks on RTL bugs.)
2. **Port xv6-riscv** to Machine M's memory map; read every line.
3. **Write your own OS** with a thin **HAL**: boot → UART printf → page allocator → U-mode processes → syscalls → filesystem on SPI flash → `fork/exec/wait` → shell. The HAL is what lets the same kernel run on **Machine M *and* QEMU's stock `virt` machine**.
4. **Time-travel debugging:** snapshot the entire machine state before every syscall; replay crashes deterministically.
5. *Stretch:* a custom QEMU machine model of Machine M, upstream-style (`hw/riscv/`).

**Upgrades vs. the hardware path:** generous RAM and framebuffer (no 1,120-LUT ceiling), and the **virtual NIC is part of the machine from v1.1** — no bolt-on hardware later.

**Reading:** OSTEP (free) · xv6 commentary (free PDF) · RISC-V privileged spec · osdev wiki

**Exit criteria:** multi-process OS + shell + filesystem on Verilator and M32-emu; QEMU `virt` port boots to shell.

---

## 8. Phase 6 — Programs and self-hosting (2–3 months)

`sh`, `ls`, `cat`, `echo`; a line editor; a **tiny Lisp** (*Build Your Own Lisp*, free) or BASIC; Snake on the framebuffer; and the poetry moment — **your CHIP-8 VM running as a user program on your OS**. A VM, inside an OS, on a CPU you designed, in an emulator you wrote.

**Exit criteria:** boot Machine M → log in → write and run a Lisp function entirely on your machine.

---

## 9. Phase 7 — Networking and the browser, no hardware required (2–4 months)

The hardware path's ESP32 is replaced by a **virtual network card** — a cleaner design, and the same driver interface, which is why your OS and lwIP port build unchanged on either path.

**Build:**
1. **Emulator side:** implement the Machine M NIC. Start simple (frames over a UDP socket to a Python helper), then upgrade to **libslirp** (QEMU's user-mode networking library) or a **TAP interface** so Machine M gets real internet access through your laptop.
2. **OS side:** port **lwIP** (the TCP/IP stack in millions of embedded devices) to your OS, driving the virtual NIC.
3. **The browser**, via *Web Browser Engineering* (browser.engineering — free book, open code): URL parsing → HTTP client → HTML parser → DOM → layout → text rendering on your framebuffer → keyboard navigation, links. Stretch: CSS subset, PNG (**libpng**), JavaScript (**QuickJS** — real JS, on your machine).

**The final boss, three difficulty levels:**
- 🥉 Browser fetches a page from a Python `http.server` on your laptop
- 🥈 Browser fetches a **real page from the real internet** through the virtual NIC
- 🥇 **Two instances of Machine M, networked together** — one runs a tiny HTTP server, the other runs your browser. Your machine talking to your machine, over a network that also only exists in software you wrote.

---

## 10. Timeline and cadence

At 8–12 h/week the phases above sum to ~14–22 months; add integration between phases and plan for **~22–26** (still faster than the hardware path — no bring-up time, no waiting for parts).

| Phase | Months |
|---|---:|
| 0 — transistors → gates | 1–1.5 |
| 1 — Nand2Tetris + HDL | 1.5–2 |
| 2 — Machine M + virtual tapeout | 2 |
| 3 — the VM | 1.5–2 |
| 4 — assembler + compiler | 2–3 |
| 5 — the OS | 2–4 |
| 6 — programs | 2–3 |
| 7 — networking + browser | 2–4 |

## 11. Anti-stuck rules

- **Always two bodies running; disagree = spec bug.**
- Snapshot before every risky change; bisect machine states, not just code.
- When stuck >2 days: shrink the failing test to one instruction/packet/pixel.
- Communities: r/FPGA, r/RISCV, osdev.org forums, Renode and TinyTapeout Discord, FOSSEE/eSim mailing lists.
- Craving real hardware at any point? Switch to [`hardware-path.md`](hardware-path.md) at the same phase — the artifact continuity map guarantees you lose nothing.
