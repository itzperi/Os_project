# eXpOS Memory Management & Paging Demo

Demonstrates virtual memory isolation on the eXpOS (eXperimental Operating System) running on the XSM simulator. Two user processes both use virtual address 3072, but the OS page table keeps them isolated — Process 1 writes 100, Process 2 writes 200, neither corrupts the other.

---

## Prerequisites

- **Ubuntu Linux** (native, WSL 2, or VM)
- All commands below must be run inside an Ubuntu terminal, **not** Windows PowerShell

---

## STEP 1 — Install Dependencies

```bash
sudo apt-get update
sudo apt-get install -y gcc git flex bison make curl wget
```

---

## STEP 2 — Download and Build the XSM Emulator + eXpOS Tools

```bash
# Create a working area and clone the myexpos repository
cd ~
git clone https://github.com/eXpOSNitc/eXpOS.git myexpos
cd ~/myexpos

# Build the XSM machine simulator
cd ~/myexpos/xsm
make
# Binary: ~/myexpos/xsm/xsm

# Build the SPL compiler
cd ~/myexpos/spl
make
# Binary: ~/myexpos/spl/spl

# Build the ExpL compiler
cd ~/myexpos/expl
make
# Binary: ~/myexpos/expl/expl

# Build the XFS interface (disk tool)
cd ~/myexpos/xfs-interface
make
# Binary: ~/myexpos/xfs-interface/xfs-interface
```

### Where each binary ends up

| Tool            | Path                                    | Purpose                        |
|-----------------|---------------------------------------- |--------------------------------|
| `xsm`           | `~/myexpos/xsm/xsm`                   | XSM machine simulator          |
| `spl`           | `~/myexpos/spl/spl`                    | SPL → XSM assembly compiler    |
| `expl`          | `~/myexpos/expl/expl`                  | ExpL → XSM assembly compiler   |
| `xfs-interface` | `~/myexpos/xfs-interface/xfs-interface`| Disk image management tool     |

---

## STEP 3 — Initialize the Disk Image

```bash
cd ~/myexpos/xfs-interface
./xfs-interface
```

At the `xfs-interface` prompt, type:

```
# fdisk
# exit
```

This creates a fresh XSM disk image at `~/myexpos/xsm/disk.xfs`.

---

## STEP 4 — Copy Source Files

Copy the four source files from this repo into the appropriate locations:

```bash
# Copy SPL files to the spl directory
cp /path/to/expos-memory-paging-demo/boot.spl ~/myexpos/spl/
cp /path/to/expos-memory-paging-demo/exception.spl ~/myexpos/spl/
cp /path/to/expos-memory-paging-demo/timer.spl ~/myexpos/spl/

# Copy ExpL file to the expl directory
cp /path/to/expos-memory-paging-demo/init.expl ~/myexpos/expl/
```

Replace `/path/to/expos-memory-paging-demo/` with the actual path where you cloned this repo.

---

## STEP 5 — Source File Descriptions

### `boot.spl` — OS Boot Code

What it does:
- Loads exception handler from disk blocks 15–16 into physical pages 2–3
- Loads timer interrupt handler from disk blocks 17–18 into physical pages 4–5
- Loads INIT code from disk blocks 7–8 into physical pages 40–41
- Sets up Page Table for PID 1 at physical page 32 (address 16384):
  - VPage 0 → PhysPage 40, attribute `"0100"` (code)
  - VPage 1 → PhysPage 41, attribute `"0100"` (code)
  - VPages 2–5 → invalid (`-1`, `"0000"`)
  - VPage 6 → PhysPage 42, attribute `"0110"` (data, read/write)
  - VPages 7–8 → invalid
  - VPage 9 → PhysPage 43, attribute `"0110"` (stack, read/write)
- Initializes Memory Free List at page 57 (address 29184)
- Sets PCB entry for PID 1 at PROCESS_TABLE + 1×16
- Sets PTBR, PTLR, SP and calls `ireturn` to enter user mode

### `exception.spl` — Exception Handler

Handles exception codes:
- EC=1: Illegal instruction
- EC=2: Page fault — prints PID and faulting virtual page
- EC=3: Arithmetic exception
- EC=4: Illegal memory access

On any exception, terminates the offending process (STATE=9) and schedules the next ready process.

### `timer.spl` — Timer Interrupt (Round-Robin Scheduler)

- Saves current process context (backup)
- Sets current process to READY
- Scans PROCESS_TABLE for the next READY or CREATED process
- Sets it to RUNNING, loads its PTBR and PTLR
- Restores context and returns to user mode (ireturn)

### `init.expl` — INIT User Program

- Assigns `myVal = 100`
- Prints "Process 1 writing 100 to vaddr 3072"
- Calls Fork to create a child process
- Parent: checks if `myVal` is still 100, prints ISOLATION OK or ISOLATION FAILED
- Child: sets `myVal = 200`, prints its message, then exits

---

## STEP 6 — Compile Everything

```bash
# Compile SPL files
cd ~/myexpos/spl
./spl boot.spl
# Produces: boot.xsm

./spl exception.spl
# Produces: exception.xsm

./spl timer.spl
# Produces: timer.xsm

# Compile ExpL file
cd ~/myexpos/expl
./expl init.expl
# Produces: init.xsm
```

---

## STEP 7 — Load All Files to Disk

```bash
cd ~/myexpos/xfs-interface
./xfs-interface
```

At the `xfs-interface` prompt, type these commands one by one:

```
# load --os ../spl/boot.xsm
# load --exec ../expl/init.xsm
# load --int=exception ../spl/exception.xsm
# load --int=timer ../spl/timer.xsm
# exit
```

What each command does:
- `load --os boot.xsm` → loads boot code to disk block 0
- `load --exec init.xsm` → loads INIT program to disk blocks 7–8
- `load --int=exception exception.xsm` → loads exception handler to disk blocks 15–16
- `load --int=timer timer.xsm` → loads timer interrupt handler to disk blocks 17–18

---

## STEP 8 — Run the Simulator

```bash
cd ~/myexpos/xsm
./xsm --timer 20
```

### Expected Console Output

```
Process 1 writing 100 to vaddr 3072
Process 2 writing 200 to vaddr 3072
Parent waiting for child...
ISOLATION OK: Parent still sees 100
```

---

## STEP 9 — Debugging

If it crashes, run in debug mode:

```bash
cd ~/myexpos/xsm
./xsm --timer 0 --debug
```

### Debug Commands

At the debug prompt:

| Command  | Action                                |
|----------|---------------------------------------|
| `s`      | Step one instruction                  |
| `r`      | Print all registers                   |
| `m X`    | Print memory at address X             |
| `m 16384`| Print page table contents (PTBR=16384)|
| `c`      | Continue execution                    |
| `q`      | Quit debugger                         |

### Check exception registers when an exception fires

```
r        # Look at EC, EPN, EMA values
m 16384  # Inspect page table
```

---

## STEP 10 — Exception Code Reference

### EC=1: Illegal Instruction
**Meaning:** CPU encountered an invalid opcode.
**Fix:** Check that your SPL compiled cleanly. Re-examine the boot code for typos. Make sure all SPL statements end with semicolons.

### EC=2: Page Fault
**Meaning:** Process accessed a virtual page that is marked invalid in the page table.
**Fix:** Check the page table setup in `boot.spl`. Make sure VPage entries that the program uses (0, 1, 6, 9) are all mapped to valid physical pages with correct attributes. The EPN register tells you which virtual page caused the fault.

### EC=3: Arithmetic Exception
**Meaning:** Division by zero or integer overflow.
**Fix:** Check your ExpL program for any division operations. Inspect the generated XSM assembly.

### EC=4: Illegal Memory Access
**Meaning:** Process tried to write to a read-only page, or accessed memory outside PTLR range.
**Fix:** Check page table attributes — data/stack pages need `"0110"` (read+write), not `"0100"` (read-only). Also verify PTLR is set to 10 (covers VPages 0–9).

---

## Memory Layout Reference

```
Physical Page  | Address Range     | Contents
0              | 0–511             | ROM code
1              | 512–1023          | OS startup
2–3            | 1024–2047         | Exception handler
4–5            | 2048–3071         | Timer interrupt handler
28             | 14336–14847       | PROCESS_TABLE (16 entries × 16 words)
32             | 16384–16895       | Page Table (PID 1)
40–41          | 20480–21503       | INIT code pages
42             | 21504–22015       | INIT data page (VPage 6)
43             | 22016–22527       | INIT stack page (VPage 9) / User Area
57             | 29184–29695       | Memory Free List
```

### Virtual Address Space for INIT (PID 1)

```
VPage 0  (0–511)     → PhysPage 40  "0100"  Code
VPage 1  (512–1023)  → PhysPage 41  "0100"  Code
VPage 2  (1024–1535) → Invalid               —
VPage 3  (1536–2047) → Invalid               —
VPage 4  (2048–2559) → Invalid               —
VPage 5  (2560–3071) → Invalid               —
VPage 6  (3072–3583) → PhysPage 42  "0110"  Data ← myVal lives here
VPage 7  (3584–4095) → Invalid               —
VPage 8  (4096–4607) → Invalid               —
VPage 9  (4608–5119) → PhysPage 43  "0110"  Stack
```

**Virtual address 3072** is the start of VPage 6 (the data page). Both processes use VPage 6, but their page tables point to **different physical pages** — demonstrating memory isolation.

---

## SPL Syntax Quick Reference

```
loadi(physPage, diskBlock);      // Load disk block into physical page
[address] = value;               // Write to memory address
PTBR = pageNumber * 512;         // Page Table Base Register (must be ADDRESS)
PTLR = 10;                       // Page Table Length Register
ireturn;                         // Return to user mode
return;                          // Stay in kernel mode
backup;                          // Save registers on stack
restore;                         // Restore registers from stack
print value;                     // Print to console
halt;                            // Stop the machine
```

### Important Constants

```
PROCESS_TABLE base = 28 × 512 = 14336
Each PCB entry = 16 words
  Offset 1: PID
  Offset 4: STATE (1=READY, 2=RUNNING, 3=CREATED, 9=TERMINATED)
  Offset 7: PTBR
  Offset 8: PTLR
  Offset 11: User Area Page
  Offset 12: SP / 512 (saved SP page)
  Offset 13: SP % 512 (saved SP offset)
Memory Free List base = 57 × 512 = 29184
Page table attribute strings: "0100"=read-only, "0110"=read-write
```

---

## License

MIT
