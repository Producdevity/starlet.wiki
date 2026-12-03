# Starlet

GameCube and Wii compatibility layer for Linux ARM handhelds. For building it and using it
in a port, see the [README](https://github.com/Producdevity/starlet#readme).

- [GX model](GX-model): the GX command core, its hardware behaviour and sources
- [GLES renderer](GLES-renderer): context and threads, EFB copies, snapshots, write-backs, direct submission
- [OS and GX FIFO](OS-and-GX-FIFO): guest threads, interrupts, FIFO, draw sync, VI and EFB peeks
- [SDK services](SDK-services): AI, AX, DVD, PAD, ARAM, NAND, THP and the compat headers
- [Host services](Host-services): SDL audio, controllers and quit
- [Discs and memory cards](Discs-and-memory-cards): disc images, first-launch setup and memory cards
- [Aurora integration](Aurora-integration): Starlet as the renderer of an Aurora GLES port
- [DSP microcode](DSP-microcode): host models of the audio DSP microcode at the mailbox
- [DSP replay](DSP-replay): recording DSP traffic and checking a model against Dolphin's DSP LLE
- [Replay traces](Replay-traces): recorded GX traces, the replay suite and its references
