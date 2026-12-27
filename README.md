### Hi, I'm Dineshkumar V

Embedded software engineer, M.Tech Embedded Systems (SRM IST, final semester), based in **Bengaluru**. I write real-time C for RTOS, bare-metal and embedded Linux targets.

**Projects**
- [**QNX zero-copy pub-sub middleware**](https://github.com/dineshkumar-vijayakumar/qnx-zero-copy-pubsub): message passing, pulses and shared memory on QNX 8.0. On a Raspberry Pi 4, the 1 MB hand-off fell from 994 µs (MsgSend) to 7.9 µs, with 0 drops in 285 benchmark runs.
- [**STM32 system health platform**](https://github.com/dineshkumar-vijayakumar/stm32-system-health-platform): fixed-slot logger, heartbeat watchdog and UDS-inspired diagnostics in bare-metal C. 43 host unit tests run in CI with ASan and UBSan; fault recovery checked on a Nucleo-F446RE with an oscilloscope.
- [**Real-time camera pipeline on Linux**](https://github.com/dineshkumar-vijayakumar/rt-camera-stream-pipeline): capture, shared-memory ring, perception and logger as separate processes. Measures per-frame latency and lost frames, and compares SCHED_FIFO with the default scheduler (WSL2 runs so far).

**Other work (code not public)**
- **Cardiac MRI segmentation for an edge FPGA (Zynq-7020), M.Tech project, ongoing:** model compressed in PyTorch (pruning, distillation, INT8) and an INT8 matrix-multiply accelerator in Vitis HLS.
- **Wireless EV charging test bench, CEM lab, SRM:** STM32 drives the coil on an XY stage; a Raspberry Pi 4 runs the bench supply over SCPI from Python.

**Tools:** C, Embedded C, Python, C++ (Vitis HLS) · QNX SDP 8.0 and Momentics · STM32CubeIDE · Linux (POSIX IPC, V4L2) · Vivado and Vitis HLS · PyTorch · Git  
**Hardware:** STM32 Nucleo-F446RE · Raspberry Pi 4 · Zynq-7020 (PYNQ-Z2) · oscilloscope

**Open to an embedded or firmware internship. Available to join immediately.**
[LinkedIn](https://www.linkedin.com/in/dineshkumar-vijayakumar) · dv1158@srmist.edu.in
