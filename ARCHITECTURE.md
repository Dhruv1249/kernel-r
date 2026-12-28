# kernel-r Architecture

`kernel-r` is a bare-metal `x86_64` kernel written in Rust, with an assembly boot stub and small freestanding C components (`rbtree.c` and user-space ELF binaries). It boots via GRUB Multiboot2 and runs in QEMU.

## Boot sequence

- GRUB loads `kernel.elf` and the `initramfs.tar` module using Multiboot2 (`iso/boot/grub/grub.cfg`).
- `src/boot.asm` transitions from 32-bit protected mode to 64-bit long mode and transfers control to the Rust entry point (`src/lib.rs`, boot metadata in `src/boot/boot_info.rs`).
- Architecture-specific CPU setup lives under `src/arch/x86_64/`.

## Memory management (`src/mm/`)

- **Paging:** `src/mm/paging.rs` — x86_64 page tables and higher-half kernel mapping.
- **Physical frames:** `src/mm/buddy.rs` — buddy allocator.
- **Small objects:** `src/mm/slab.rs` — slab allocator.
- **Kernel allocator & layout:** `src/mm/allocator.rs` and `src/mm/memory.rs`.
- Compiled for `x86_64-unknown-none` (`target.json`) with SSE/MMX and red zone disabled.

## Interrupts & APIC (`src/interrupts/`)

- Interrupt vectors and handlers: `src/interrupts/interrupt.rs`.
- Local APIC timer/interrupt controller: `src/interrupts/apic.rs`.
- I/O APIC routing: `src/interrupts/io_apic.rs`.

## Processes, scheduling & syscalls (`src/process/`, `src/sync/`)

- Process structures and scheduling: `src/process/process.rs` (backed by a freestanding C red-black tree in `src/rbtree.c`).
- System call interface for Ring 3 execution: `src/process/syscall.rs`.
- Synchronization, queues, and IPC: `src/sync/sync.rs`, `src/sync/queue.rs`, `src/sync/ipc.rs`.

## Filesystem & user-space (`src/fs/`, `src/*.c`)

- **VFS & initramfs:** `src/fs/vfs.rs` and `src/fs/tar.rs` mount the read-only USTAR `initramfs.tar` passed by GRUB.
- **User-space ELF binaries:** `src/sh.c` (interactive shell with `help`, `echo`, `clear`, `ls`, `cat`, `pwd`, `cd`, `exit`, plus running ELFs), `src/dummy.c`, and `src/child.c`.

## Drivers (`src/drivers/`)

- Console output: `src/drivers/vga_buffer.rs`
- Serial I/O: `src/drivers/serial.rs`
- Keyboard input: `src/drivers/keyboard.rs`
- QEMU exit/debug helper: `src/drivers/qemu.rs`

## Build & release

- `./build.sh` assembles `src/boot.asm` (`nasm`), compiles the C objects and user-space ELFs (`clang`), builds the Rust kernel (`cargo` using `rust-toolchain.toml`), links `target/kernel.elf` (`ld.lld`), packs `initramfs.tar`, and builds `kernel.iso` (`grub-mkrescue`).
- `./build.sh --run` boots `kernel.iso` in QEMU with KVM.
- `./build.sh --test` runs kernel tests with serial output and `isa-debug-exit`.
- Pushing a `v*` tag triggers `.github/workflows/release.yml`, which builds and attaches `kernel.iso` and `kernel.elf` to the GitHub Release.

## License

GPL-2.0 — see `LICENSE`.
