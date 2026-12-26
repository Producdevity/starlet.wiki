# Starlet

GameCube and Wii compatibility layer for Linux ARM handhelds. The
[README](https://github.com/Producdevity/starlet#readme) explains how to build it and use it in a port.

- [GX model](GX-model): GX commands, hardware behavior and its sources
- [GLES renderer](GLES-renderer): threads, EFB copies, write-backs, snapshots, drawing, the shader cache
- [OS and GX FIFO](OS-and-GX-FIFO): guest threads, interrupts, game memory, crash reports, FIFO, draw sync, VI, EFB peeks
- [SDK services](SDK-services): AI, AX diagnostics, DVD, PAD, ARAM, NAND, THP and the compat headers
- [Host services](Host-services): SDL audio, controllers and quit
- [Discs and memory cards](Discs-and-memory-cards): disc images, first-launch setup and memory cards
- [Aurora integration](Aurora-integration): Starlet as the renderer of an Aurora port
- [DSP microcode](DSP-microcode): models of the audio DSP's microcode
- [DSP replay](DSP-replay): checking a DSP model against Dolphin's DSP LLE
- [Replay traces](Replay-traces): checking the decoder and renderer with recorded frames
