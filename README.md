# kernel-r

A bare-metal `x86_64` kernel written in Rust (with a small amount of x86_64 assembly and C), booted via GRUB Multiboot2 and run in QEMU.

![kernel-r Ring 3 shell running in QEMU](./docs/screenshot.png)

## What works

- **Boot:** GRUB Multiboot2 hands off in 32-bit protected mode; `src/boot.asm` transitions to 64-bit long mode before jumping into Rust (`target.json` uses `x86_64-unknown-none` with SSE/MMX and red zone disabled).
- **Memory:** Higher-half paging (`src/mm/paging.rs`), physical buddy allocator (`src/mm/buddy.rs`), and slab allocator (`src/mm/slab.rs`).
- **Interrupts & timers:** Local APIC and I/O APIC setup (`src/interrupts/`).
- **Processes & syscalls:** Process management and Ring 3 execution with C user-space ELF binaries (`dummy.elf`, `child.elf`, `sh.elf`), plus a freestanding C red-black tree (`src/rbtree.c`) and sync/IPC primitives (`src/sync/`).
- **Filesystem:** Read-only USTAR tar initramfs mounted via VFS (`src/fs/`).
- **Drivers & shell:** VGA text buffer, serial, keyboard, and a basic interactive shell (`src/sh.c`) with `help`, `echo`, `clear`, `ls`, `cat`, `pwd`, `cd`, `exit`, and running ELF binaries from initramfs.

Educational / experimental kernel — not production-ready.

## Requirements

- Rust via `rustup` (pinned in `rust-toolchain.toml`: `nightly-2026-04-08` with `rust-src` and `rustfmt`)
- `nasm`, `clang`, `ld.lld`, `tar`, `grub-mkrescue` (and `xorriso` on Arch/Debian)
- `qemu-system-x86_64` (for running / testing)

## Build & Run

```bash
git clone https://github.com/Dhruv1249/kernel-r.git
cd kernel-r

# Build kernel.elf, initramfs.tar, and bootable kernel.iso
./build.sh

# Build and boot in QEMU (KVM)
./build.sh --run

# Run kernel tests in QEMU (serial output + isa-debug-exit)
./build.sh --test
```

## Layout

- `src/boot.asm`, `src/boot/` — Multiboot2 entry & boot info
- `src/arch/` — architecture-specific setup (`x86_64`)
- `src/mm/` — buddy allocator, slab allocator, paging
- `src/interrupts/` — interrupts, Local APIC, I/O APIC
- `src/process/` — processes, scheduler, syscalls
- `src/sync/` — locks, queues, IPC
- `src/fs/` — VFS and tar initramfs
- `src/drivers/` — VGA, serial, keyboard, QEMU helpers
- `src/rbtree.c`, `src/sh.c`, `src/dummy.c`, `src/child.c` — C red-black tree & user-space ELF binaries
- `ARCHITECTURE.md` — architecture notes

## License

[GPL-2.0](./LICENSE)
