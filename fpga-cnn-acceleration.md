# Running a CNN on FPGA: What Nobody Tells You

> **TL;DR** — Getting 97% accuracy in Python is the easy part. The real work begins when you try to move that model onto hardware that has no OS, no floating point unit, and less memory than your phone's lock screen uses.

---

## Why FPGA?

GPUs are fast. Cloud inference is convenient. So why bother with an FPGA for edge AI?

Three reasons:

1. **Deterministic latency** — an FPGA processes every frame in exactly the same number of clock cycles. No garbage collection pauses, no OS scheduling jitter.
2. **Power efficiency** — the PolarFire SoC I worked with consumes ~4W during active inference. A comparable GPU setup draws 250W+.
3. **Real-time guarantees** — for a face tracking system that controls physical hardware downstream, "usually fast enough" is not acceptable.

---

## The Pipeline

My implementation on the Microchip PolarFire SoC Video Kit processes frames in this order:

```
Camera input (MIPI CSI-2)
    ↓
Frame buffer (DDR4)
    ↓
Preprocessing core (grayscale conversion, resizing) [FPGA fabric]
    ↓
Detection core (Viola-Jones cascade) [FPGA fabric]
    ↓
Bounding box output → servo controller
    ↓
Video overlay → HDMI output
```

Everything in the FPGA fabric runs at 125 MHz. The target was 30 FPS at 1080p. We hit 28 FPS.

---

## What Nobody Tells You: The Five Hard Lessons

### 1. Floating Point is Your Enemy

Neural networks are trained with 32-bit floats. FPGAs have no native floating point support (unless you use DSP blocks, which are scarce). Every weight and activation needs to be **quantized to fixed-point**.

The magic formula:
```
fixed_point = round(float_value * 2^fractional_bits)
```

I used Q1.15 format (1 sign bit, 0 integer bits, 15 fractional bits) for weights. This gave a good balance between range and precision for the cascade classifier weights.

**The trap:** If your fractional bit width is too small, you get catastrophic precision loss. Too large, and your accumulators overflow. Profile your weight distribution before picking a format.

### 2. Memory Bandwidth Will Surprise You

The PolarFire SoC has both on-chip SRAM and external DDR4. Reading a full 1080p frame from DDR4 every 33ms sounds easy until you realize:

- DDR4 has burst overhead
- Multiple processing cores compete for the memory bus
- Cache misses on the soft-core CPU are expensive

Solution: **double buffering**. While the FPGA fabric processes frame N, the DMA is filling a second buffer with frame N+1. This hides the transfer latency completely.

### 3. Clock Domain Crossings are Silent Killers

My design had three clock domains:
- 125 MHz: FPGA processing fabric
- 148.5 MHz: HDMI pixel clock
- 100 MHz: DDR4 interface

Data crossing between domains without proper synchronization causes **metastability** — your logic may sample a signal mid-transition and produce an unpredictable result. In simulation this often doesn't appear. In hardware it shows up as random glitches that appear during demos.

Fix: Always use dual-flip-flop synchronizers or FIFOs for clock domain crossings. Never assume simulation covers this.

### 4. Simulation is Optimistic

This deserves its own section. Your ModelSim/GHDL simulation will pass. Your design will still fail on hardware.

Simulation does not model:
- Real IO timing with actual rise/fall times
- Power supply noise coupling into sensitive lines
- Temperature-dependent timing variations
- PCB trace impedance mismatches

Get your design on hardware early. If you spend 6 weeks simulating before programming the device, you are setting yourself up for a painful final week.

### 5. Timing Closure Takes Longer Than You Think

The Libero SoC place-and-route tool needs to meet timing constraints across hundreds of paths simultaneously. My final design had ~2,400 timing paths. The initial run failed on 47 of them.

Strategies that actually helped:
- Pipelining critical paths with additional register stages
- Moving high-fanout signals to dedicated clock networks
- Restructuring combinational logic to reduce path depth

This took three full days of iteration. Budget time for it.

---

## The Result

Real-time face tracking at 28 FPS, 1080p, on a ~4W device. Latency from pixel capture to bounding box output: 11ms.

Not perfect. But deterministic, power-efficient, and genuinely real-time in the engineering sense of the word.

---

## What I Would Do Differently

- **Start with a simpler algorithm**: Viola-Jones worked, but a hardware-optimized Tiny YOLO would be more accurate with similar complexity
- **Use High Level Synthesis from day one**: SmartHLS can synthesize C++ directly to RTL. I wrote Verilog manually and paid the price in iteration time
- **Instrument more signals**: Add more debug outputs early. Debugging a silent FPGA is brutal

---

## Resources That Actually Helped

- Microchip's PolarFire SoC Video Kit Getting Started Guide (dense, but accurate)
- "FPGA-based Implementation of Signal Processing Systems" by Woods et al. (for the theory)
- The SmartHLS CNN tutorial (once I gave up on hand-written Verilog)

---

*This work was part of my contribution to the FPGA book chapter submitted to Scrivener Publishing (Wiley). If you're implementing something similar, feel free to reach out — I'm happy to share the project files.*
