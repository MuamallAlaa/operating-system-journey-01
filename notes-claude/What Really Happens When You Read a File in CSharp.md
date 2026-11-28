# What Really Happens When You Read a File in C#

When you write this innocent line of C#:

```csharp
string config = File.ReadAllText("config.json");
```

You trigger a chain of events that spans **6 layers** — from your high-level C# code all the way down to magnetic platters spinning at 7200 RPM (or NAND flash cells toggling voltages). Let's trace every single step.

---

## Layer 1: C# Code → .NET Runtime

### What your code becomes

`File.ReadAllText()` is syntactic sugar. Under the hood, .NET does this:

```csharp
// Simplified version of what .NET actually does
public static string ReadAllText(string path)
{
    using FileStream fs = new FileStream(
        path,
        FileMode.Open,
        FileAccess.Read,
        FileShare.Read
    );
    
    using StreamReader sr = new StreamReader(fs, Encoding.UTF8);
    return sr.ReadToEnd();
}
```

### FileStream constructor — the real work begins

When `FileStream` is created, .NET needs to open the file. This means calling the operating system. But .NET is managed code — it can't just call kernel functions directly. It uses **P/Invoke** (Platform Invocation Services):

```
Your C# code
    │
    ▼
File.ReadAllText("config.json")
    │
    ▼
new FileStream(...)
    │
    ▼
FileStream._fileHandle = SafeFileHandle
    │
    ▼
[P/Invoke boundary]
    │
    ├── Windows: kernel32.dll → CreateFileW()
    │
    └── Linux:   libc.so    → open()
```

### On Windows (most C# devs):

```csharp
// .NET internally calls this via P/Invoke
[DllImport("kernel32.dll")]
static extern SafeFileHandle CreateFileW(
    string lpFileName,          // "config.json"
    uint dwDesiredAccess,       // GENERIC_READ
    uint dwShareMode,           // FILE_SHARE_READ
    IntPtr lpSecurityAttributes,// null
    uint dwCreationDisposition, // OPEN_EXISTING
    uint dwFlagsAndAttributes,  // FILE_ATTRIBUTE_NORMAL
    IntPtr hTemplateFile        // null
);
```

### On Linux (.NET on containers/servers):

```csharp
// .NET internally calls this via P/Invoke
[DllImport("libc")]
static extern int open(string pathname, int flags);
// flags = O_RDONLY (0)
```

**Key insight for backend devs:** Every `File.Open()`, `new FileStream()`, or database connection ultimately becomes a P/Invoke call crossing from managed → unmanaged code. This is why you should reuse `FileStream` objects and not open/close files in tight loops.

---

## Layer 2: The System Call — The Trap

This is where the magic happens. Your user-mode code needs to ask the kernel (which runs in a privileged mode) to do something. It can't just call a kernel function — that would be a security disaster.

### The syscall instruction

On x86-64 Linux, the `open()` libc wrapper does this:

```asm
; libc's open() wrapper (simplified)
mov rax, 2          ; syscall number 2 = sys_open
mov rdi, pathname   ; first argument: "config.json"
mov rsi, flags      ; second argument: O_RDONLY
syscall             ; THE TRAP — CPU switches to kernel mode
```

On Windows, `CreateFileW()` goes through `ntdll.dll`:

```asm
; ntdll!NtCreateFile (simplified)
mov r10, rcx
mov eax, 0x55       ; syscall number for NtCreateFile
syscall              ; THE TRAP
```

### CPU state: before and after the trap

```
┌─────────────────────────────────────────────────────────┐
│                    BEFORE syscall                        │
│                                                         │
│  CPU Ring:        Ring 3 (User Mode)                    │
│  Privilege:       Cannot access kernel memory            │
│  Stack:           User stack (your app's stack)          │
│  Code Segment:    User code segment (CS = 0x33)          │
│  Instruction Ptr: Points to your .NET code               │
│  rax:             2 (sys_open number)                    │
│  rdi:             pointer to "config.json"               │
│                                                         │
│ ════════════════ syscall instruction ═══════════════════ │
│                                                         │
│                    AFTER syscall                         │
│                                                         │
│  CPU Ring:        Ring 0 (Kernel Mode) ← CHANGED        │
│  Privilege:       Full hardware access  ← CHANGED        │
│  Stack:           Kernel stack          ← CHANGED        │
│  Code Segment:    Kernel code segment   ← CHANGED        │
│  Instruction Ptr: Kernel entry point    ← CHANGED        │
│  rax:             still 2 (kernel reads this)            │
│  rdi:             still pointer to path                  │
│                                                         │
│  Saved state:     User RIP, RSP, RFLAGS → kernel stack  │
└─────────────────────────────────────────────────────────┘
```

### What "trap" means

The `syscall` instruction is a **trap** — a controlled, intentional CPU exception. The CPU:

1. **Saves** the current instruction pointer and stack pointer
2. **Switches** the privilege level from Ring 3 → Ring 0
3. **Jumps** to a pre-registered kernel entry point (set during boot)
4. **Swaps** to the kernel's own stack

This is **not** a function call. It's a hardware-enforced context switch. The CPU itself prevents user code from jumping to arbitrary kernel addresses.

**Backend dev analogy:** Think of it like an HTTP request to a microservice. You can't directly access the other service's database — you have to go through its API (the syscall interface). The network boundary is like the Ring 3 → Ring 0 boundary.

---

## Layer 3: The Kernel Opens the File

Now we're in kernel mode. The kernel's `sys_open()` handler runs.

### Step 3.1: Path Resolution (Walking Inodes)

The kernel needs to find `config.json` on disk. Files are stored as **inodes** — data structures that hold file metadata and block pointers.

```
Path: /app/data/config.json

Resolution walk:
─────────────────────────────────────────────────

Step 1: Start at root inode (inode 2)
        └── Look up "app" in root's directory entries
        └── Found: "app" → inode 1547

Step 2: Read inode 1547 (directory)
        └── Look up "data" in its directory entries
        └── Found: "data" → inode 2891

Step 3: Read inode 2891 (directory)
        └── Look up "config.json" in its directory entries
        └── Found: "config.json" → inode 4523

Step 4: Read inode 4523 (regular file) ← THIS IS OUR FILE

Inode 4523:
┌──────────────────────────────────────┐
│  Type:        regular file           │
│  Size:        2,048 bytes            │
│  Owner UID:   1000                   │
│  Group GID:   1000                   │
│  Permissions: rw-r--r-- (644)        │
│  Link count:  1                      │
│  Timestamps:                         │
│    Created:   2024-01-15 10:30:00    │
│    Modified:  2024-03-20 14:22:15    │
│    Accessed:  2024-03-21 09:00:00    │
│  Block map:                          │
│    [0] → disk block 89421            │
│    [1] → disk block 89422            │
│    [2] → disk block 89423            │
└──────────────────────────────────────┘
```

On Windows (NTFS), this is similar but uses the **Master File Table (MFT)** instead of inodes.

### Step 3.2: Permission Check

The kernel checks if the calling process is allowed to read this file:

```
Permission check:
─────────────────────────────────────────

Process UID:    1000
Process GID:    1000
File owner UID: 1000
File permissions: rw-r--r--

Check order:
  1. Is process UID == file owner UID?
     1000 == 1000 → YES → use OWNER permissions
  2. Owner permissions = rw-
     Requested access = read (r)
     rw- includes r → ACCESS GRANTED ✓

If denied → EACCES error → your C# code gets
UnauthorizedAccessException
```

**Backend dev note:** This is why your ASP.NET Core app running as `www-data` can't read files owned by `root` with 600 permissions. The kernel enforces this check on **every** `open()` call.

### Step 3.3: File Descriptor Allocation

The kernel creates a **file descriptor** — an integer handle your process uses to refer to the open file.

```
Per-Process File Descriptor Table
(inside the kernel, for your .NET process)
┌──────┬──────────────────────────────────────┐
│  fd  │  Points to...                        │
├──────┼──────────────────────────────────────┤
│   0  │  → stdin  (console/pipe)             │
│   1  │  → stdout (console/pipe)             │
│   2  │  → stderr (console/pipe)             │
│   3  │  → socket (database connection)      │
│   4  │  → socket (HTTP listener :5000)      │
│   5  │  → config.json (OUR NEW FD) ← NEW   │
└──────┴──────────────────────────────────────┘
         │
         ▼
   Open File Description (kernel)
   ┌─────────────────────────────┐
   │  inode:    4523             │
   │  offset:   0 (start)       │
   │  flags:    O_RDONLY         │
   │  refcount: 1               │
   └─────────────────────────────┘
         │
         ▼
   inode 4523 (in inode cache)
   ┌─────────────────────────────┐
   │  size:  2048 bytes          │
   │  blocks: [89421,89422,89423]│
   └─────────────────────────────┘
```

The `open()` syscall returns `5` to user space. Your .NET `SafeFileHandle` wraps this integer.

**Backend dev insight:** Every open file, socket, pipe, and database connection is a file descriptor. That's why you see `ulimit -n 1024` limits — it's the max number of file descriptors per process. If your web server runs out, new connections get rejected.

---

## Layer 4: The Kernel Reads File Contents

Now .NET calls `read(fd=5, buffer, count=2048)` — another trap into the kernel.

### Step 4.1: Inode → Block Map Lookup

The kernel looks at inode 4523's block map to figure out which disk blocks contain the data:

```
File offset 0–2048 bytes
  → Needs blocks 0, 1, 2 of the file
  → inode block map says:
      file block 0 → disk block 89421  (bytes 0–4095)
      file block 1 → disk block 89422  (bytes 4096–8191)
      file block 2 → disk block 89423  (bytes 8192–12287)
  → We only need block 89421 (file is 2048 bytes, fits in one 4KB block)
```

### Step 4.2: Page Cache Check — The Most Important Optimization

Before going to disk, the kernel checks the **page cache** — a region of RAM that caches recently-read disk blocks.

```
PAGE CACHE (in RAM)
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  The page cache uses ALL available free RAM              │
│  (Linux will use 90%+ of RAM for caching)               │
│                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │ block 12004 │  │ block 55102 │  │ block 89421 │ ←?  │
│  │ (nginx.conf)│  │ (app.dll)   │  │(config.json)│     │
│  │ 4096 bytes  │  │ 4096 bytes  │  │ 4096 bytes  │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│                                                         │
│  Lookup: hash(inode=4523, offset=0) → search radix tree │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Cache HIT (second+ request):

```
Page cache lookup for (inode 4523, block 0)
  → FOUND in cache!
  → Copy 2048 bytes from page cache → user buffer
  → Done! No disk I/O needed.
  → Time: ~1-2 microseconds

This is why your second API request is 100x faster than the first.
```

#### Cache MISS (first request):

```
Page cache lookup for (inode 4523, block 0)
  → NOT found in cache
  → Must read from physical disk
  → Allocate a page frame in the cache
  → Issue disk I/O request → go to Layer 5
  → Time: 50-16,000 microseconds (depending on disk type)
```

**This is the single most important thing for backend developers to understand.** The page cache is why:

- Your server's first request after deployment is slow (cold cache)
- Subsequent requests for the same files are blazing fast (warm cache)
- Adding more RAM to your server speeds up file-heavy workloads
- `free -h` on Linux shows "buff/cache" using most of your RAM — **this is good, not a memory leak**
- After a server restart, performance is degraded until the cache warms up

---

## Layer 5: Disk I/O (On Cache Miss)

If the page cache didn't have our data, we need to actually read the physical disk.

### Step 5.1: Block Layer — Creating a BIO Request

The kernel's block layer creates a **BIO** (Block I/O) request:

```
BIO Request:
┌──────────────────────────────────────┐
│  Operation:    READ                  │
│  Disk:         /dev/nvme0n1p2        │
│  Sector:       715368                │
│  Size:         4096 bytes (1 block)  │
│  Destination:  page cache frame      │
│  Callback:     end_bio_read()        │
└──────────────────────────────────────┘
```

### Step 5.2: I/O Scheduler

The I/O scheduler decides **when** to send this request to the disk. Different schedulers for different hardware:

```
I/O Schedulers:
─────────────────────────────────────────

For HDD (spinning disk):
  → Uses "mq-deadline" or "bfq" scheduler
  → Reorders requests to minimize head movement
  → Your read might wait while the disk head
    services nearby requests first
  → Like an elevator: doesn't go floor-by-floor,
    it services requests in physical order

For NVMe SSD:
  → Uses "none" (noop) scheduler
  → Sends requests directly — no reordering needed
  → SSDs have no moving parts, so random access
    is as fast as sequential
  → Like having teleporters instead of elevators
```

### Step 5.3: Device Driver

The scheduler passes the request to the device driver:

```
NVMe SSD path:
  BIO → NVMe driver → NVMe command queue → PCIe bus → SSD controller

HDD path:
  BIO → AHCI/SCSI driver → SATA command → SATA cable → disk controller
       → move head to track → wait for sector → read data
```

### Step 5.4: Hardware Interrupt

When the disk finishes reading, it sends a **hardware interrupt** to the CPU:

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  Disk completes read                                    │
│       │                                                 │
│       ▼                                                 │
│  Disk controller sends interrupt via PCIe/IRQ           │
│       │                                                 │
│       ▼                                                 │
│  CPU receives interrupt                                 │
│       │                                                 │
│       ▼                                                 │
│  CPU suspends current task (could be ANY process)        │
│       │                                                 │
│       ▼                                                 │
│  Runs interrupt handler (top half — very fast)           │
│    → Acknowledges interrupt                             │
│    → Schedules bottom half (deferred work)              │
│       │                                                 │
│       ▼                                                 │
│  Bottom half runs (softirq)                             │
│    → Copies data from DMA buffer to page cache          │
│    → Marks the page as up-to-date                       │
│    → Wakes up our sleeping .NET process                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Step 5.5: Copy to User Space

The kernel copies the data from the page cache (kernel memory) to the buffer in your .NET process's memory (user memory):

```
Kernel Space (Ring 0)              User Space (Ring 3)
┌──────────────────┐              ┌──────────────────┐
│   Page Cache     │   copy_to    │  .NET managed    │
│                  │  ─────────►  │  byte[] buffer   │
│  [config.json    │   user()     │                  │
│   2048 bytes]    │              │  [2048 bytes]    │
└──────────────────┘              └──────────────────┘
```

**Why copy?** The kernel can't just give you a pointer to the page cache — that's kernel memory. If user code could write to kernel memory, any process could crash the entire system.

---

## Layer 6: Back to .NET

The `read()` syscall returns to user space. We're back in Ring 3.

### Step 6.1: UTF-8 Decode

`StreamReader` takes the raw bytes and decodes them as UTF-8:

```csharp
// What StreamReader.ReadToEnd() does (simplified)
byte[] rawBytes = new byte[2048];
int bytesRead = fileStream.Read(rawBytes, 0, 2048);

// UTF-8 decode — this runs entirely in user space, no syscalls
string result = Encoding.UTF8.GetString(rawBytes, 0, bytesRead);
```

```
Raw bytes:  7B 0A 20 20 22 68 6F 73 74 22 ...
                                              
UTF-8 decode (pure CPU work, no kernel involved):
                                              
String:     { \n   " h  o  s  t  " ...
                                              
Result: "{\"host\": \"localhost\", ...}"
```

### Step 6.2: GC Allocation

The resulting `string` is allocated on the .NET **managed heap**:

```
.NET Managed Heap:
┌────────────────────────────────────────────────┐
│  Gen 0 (short-lived objects)                   │
│  ┌──────────────────────────────────────┐      │
│  │  string "config.json" (the path)     │      │
│  │  byte[] rawBytes (2048 bytes)        │      │
│  │  string result (2048 chars) ← NEW    │      │
│  │  StreamReader sr                      │      │
│  │  FileStream fs                        │      │
│  └──────────────────────────────────────┘      │
│                                                │
│  Gen 1 (survived one GC)                       │
│  Gen 2 (long-lived objects)                    │
│  LOH  (large objects > 85KB)                   │
└────────────────────────────────────────────────┘
```

If the file were larger than 85KB, the string would go on the **Large Object Heap** — which is more expensive to collect. That's why reading huge files into strings is a bad idea for server applications.

### Step 6.3: Close — Another Trap

When `using` disposes the `FileStream`, .NET calls `close(fd=5)`:

```
close(5) → another syscall trap into kernel

Kernel:
  1. Remove fd 5 from process's fd table
  2. Decrement refcount on open file description
  3. If refcount == 0, release the file description
  4. The page cache entry STAYS (for next reader)
  5. The inode cache entry STAYS (for next access)
  6. Return 0 (success) to user space
```

**Key insight:** Closing a file does NOT flush the page cache. The cached data stays in RAM until the system needs that memory for something else. This is why the next `File.ReadAllText("config.json")` will be instant.

---

## Complete Timeline

| Step | What Happens | Mode | Approx. Time |
|------|-------------|------|--------------|
| 1 | `File.ReadAllText()` called | User | ~0.1 μs |
| 2 | `FileStream` constructor, P/Invoke setup | User | ~1 μs |
| 3 | `open()` syscall — **TRAP** into kernel | User → Kernel | ~0.5 μs |
| 4 | Path resolution (walk directory inodes) | Kernel | ~2-10 μs |
| 5 | Permission check (UID vs file mode) | Kernel | ~0.1 μs |
| 6 | Allocate file descriptor (fd=5) | Kernel | ~0.3 μs |
| 7 | Return fd to user space | Kernel → User | ~0.5 μs |
| 8 | `read()` syscall — **TRAP** into kernel | User → Kernel | ~0.5 μs |
| 9 | Lookup inode block map | Kernel | ~0.2 μs |
| 10a | **Cache HIT:** copy from page cache | Kernel | ~1-2 μs |
| 10b | **Cache MISS:** create BIO, I/O scheduler | Kernel | ~5 μs |
| 11b | Disk read (NVMe SSD) | Hardware | ~10-50 μs |
| 11b | Disk read (SATA SSD) | Hardware | ~50-200 μs |
| 11b | Disk read (HDD) | Hardware | ~2,000-16,000 μs |
| 12b | Hardware interrupt, copy to page cache | Kernel/CPU | ~2-5 μs |
| 13 | Copy data to user space buffer | Kernel | ~0.5 μs |
| 14 | Return to user space | Kernel → User | ~0.5 μs |
| 15 | UTF-8 decode, string allocation | User | ~1-5 μs |
| 16 | `close()` syscall — **TRAP** into kernel | User → Kernel | ~0.5 μs |
| 17 | Release fd, cleanup | Kernel | ~0.3 μs |
| 18 | Return to user space, GC cleanup later | Kernel → User | ~0.5 μs |

**Total time (cache hit on NVMe):** ~8-20 μs
**Total time (cache miss on NVMe):** ~25-80 μs
**Total time (cache miss on HDD):** ~2,000-16,000 μs (up to **1000x slower**)

---

## The Full Picture — ASCII Diagram

```
YOUR C# CODE                .NET RUNTIME               KERNEL                    HARDWARE
─────────────              ─────────────              ──────                    ────────

File.ReadAll               FileStream                 
Text("config  ──────►     constructor    ──────►     sys_open()
.json")                    P/Invoke                     │
                                                        ├─► Path resolution
                                                        │   (walk inodes)
                                                        │
                                                        ├─► Permission check
                                                        │   (UID vs mode)
                                                        │
                                                        ├─► Allocate fd=5
                                                        │
                           SafeFileHandle  ◄──────     return fd=5
                           wraps fd=5

                           StreamReader
                           .ReadToEnd()   ──────►     sys_read(5,buf,2048)
                                                        │
                                                        ├─► Page cache lookup
                                                        │
                                              ┌─────────┴─────────┐
                                              │                   │
                                           HIT ✓              MISS ✗
                                              │                   │
                                         Copy from            Block I/O
                                         cache to             request
                                         user buf                │
                                              │              I/O scheduler
                                              │                   │
                                              │              Device driver ──►  Disk
                                              │                   │             read
                                              │              Interrupt    ◄──  data
                                              │              handler          ready
                                              │                   │
                                              │              Copy to
                                              │              page cache
                                              │              + user buf
                                              │                   │
                                              └─────────┬─────────┘
                                                        │
                           byte[] data    ◄──────     return bytes
                           UTF-8 decode
                           string alloc
                           (GC heap)

string config  ◄──────    return string

using block                FileStream
ends           ──────►    .Dispose()      ──────►     sys_close(5)
                           P/Invoke                     │
                                                        ├─► Free fd entry
                                                        ├─► Decrement refcount
                                                        │   (page cache STAYS)
                                                        │
                           Done            ◄──────     return 0
```

---

## 3 Practical Backend Takeaways

### 1. First Request Slow, Subsequent Requests Fast (Page Cache)

```csharp
// First request to your API after deployment:
// File.ReadAllText("config.json")
//   → Page cache MISS → disk read → ~50 μs (SSD) or ~10 ms (HDD)

// Second request (and every request after):
// File.ReadAllText("config.json")
//   → Page cache HIT → memory copy → ~2 μs

// This is 25-5000x faster!
```

**What this means for you:**
- After deploying, your first few requests will be slower — this is normal
- Don't panic if you see slow response times right after a restart
- Some teams do "warm-up" requests after deployment to prime the cache
- Adding RAM to your server directly improves file-read performance because more data stays cached
- When you see `buff/cache` eating most of your RAM in `htop` — that IS your page cache doing its job. Don't try to free it.

```csharp
// Warm-up pattern for ASP.NET:
public class WarmupService : IHostedService
{
    public Task StartAsync(CancellationToken ct)
    {
        // Pre-read critical files to warm the page cache
        _ = File.ReadAllText("appsettings.json");
        _ = File.ReadAllText("wwwroot/index.html");
        return Task.CompletedTask;
    }
    
    public Task StopAsync(CancellationToken ct) => Task.CompletedTask;
}
```

### 2. Each File Operation = Multiple Traps = Overhead (Batch Your Reads)

A single `File.ReadAllText()` causes at least **3 system call traps**:
1. `open()` — trap
2. `read()` — trap (possibly multiple if file is large)
3. `close()` — trap

Each trap costs ~0.5-1 μs for the mode switch alone. If you're reading many small files:

```csharp
// BAD: 100 files × 3 traps = 300 traps = ~150-300 μs just in mode switches
foreach (var file in Directory.GetFiles("configs/"))
{
    var content = File.ReadAllText(file);  // 3 traps per file
    Process(content);
}

// BETTER: Read once, cache in memory
var configCache = new Dictionary<string, string>();
foreach (var file in Directory.GetFiles("configs/"))
{
    configCache[file] = File.ReadAllText(file);
}
// Now use configCache — zero traps, pure user-space lookups

// BEST: Use IOptionsMonitor<T> or IConfiguration which reads once
// and watches for changes via inotify (1 trap to set up the watch)
services.Configure<AppSettings>(
    configuration.GetSection("App")
);
```

**Rule of thumb:** If you're reading the same file more than once per request, you're making unnecessary trips to the kernel. Cache it in your application.

### 3. Async Doesn't Skip Traps — It Frees the Thread During Disk Wait

A common misconception: `await File.ReadAllTextAsync()` doesn't reduce the number of system calls. The same traps happen. What async does is **free the thread** while waiting for disk I/O.

```csharp
// Synchronous — thread is BLOCKED during entire disk read
string config = File.ReadAllText("config.json");
// Thread sits idle for 50 μs (SSD) or 10 ms (HDD)
// Can't serve other requests during this time

// Async — thread is FREED during disk wait
string config = await File.ReadAllTextAsync("config.json");
// Same traps happen (open, read, close)
// BUT: during the disk wait, this thread returns to the thread pool
// and can serve other HTTP requests
// When disk completes → interrupt → thread pool picks up where we left off
```

```
Synchronous:
Thread 1: [open][read][=========WAITING=========][process] → 1 request

Async:
Thread 1: [open][read][free]                     [process] → serves other
Thread 1:                   [handle req2][handle req3]       requests while
Thread 1:             [interrupt: disk done]                  disk works
```

**What this means for you:**
- Always use `async` file I/O in ASP.NET Core request handlers
- It doesn't make ONE request faster — it makes your server handle MORE concurrent requests
- The kernel still does the same work; async is a thread management optimization, not a kernel optimization
- For CPU-bound operations (JSON parsing, compression), async gives no benefit — the CPU is busy either way

---

## Summary

That single line of `File.ReadAllText("config.json")` triggered:

- **3 system call traps** (open, read, close) — each one a hardware-enforced privilege switch
- **Path resolution** walking potentially dozens of directory inodes
- **Permission checks** comparing your process UID against file ownership
- **Page cache lookup** — the make-or-break moment for performance
- **Possibly physical disk I/O** — involving schedulers, drivers, DMA, and hardware interrupts
- **Memory copies** from kernel space to user space
- **UTF-8 decoding** and **GC heap allocation** in .NET

All of this in roughly **10 microseconds** (cache hit) to **16 milliseconds** (HDD cache miss). The operating system does an enormous amount of work to make that one line of C# look simple.
