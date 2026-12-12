# 01 — CS Core Systems

> **Scope:** Operating systems, memory, CPU hardware, concurrency, networking, compilers, and core data structures. Load this file when designing fast software, debugging freezes/crashes, or turning low-level performance ideas into clear prompts.

---

### 1. OS Kernel vs. User Space & System Calls
- **Core Mechanism:** The CPU enforces hardware privilege rings separating **kernel space** (full access to hardware, disk, network cards, and page tables) from **user space** (where normal apps run). Whenever an app reads a file, opens a socket, or allocates memory from the OS, it must trigger a **system call (syscall)**—saving CPU registers, switching privilege mode, executing kernel code, and switching back.
- **How Engineers Actually Use It:** High-throughput servers minimize syscalls by batching reads/writes (buffered I/O), pooling memory in user space, and using `io_uring` or `sendfile` (zero-copy) so bytes move from disk to network card without bouncing repeatedly into user memory.
- **Common Failure Modes:** Calling `read()` or `write()` one tiny byte/line at a time in a tight loop, causing thousands of context switches that burn CPU on kernel transitions instead of actual work.
- **Plain-English Prompt Hook:** *"Please batch disk reads and network writes instead of making tiny per-item OS calls, and check if we're accidentally copying large buffers back and forth between disk, app memory, and the socket."*

### 2. Processes vs. Threads
- **Core Mechanism:** A **process** has its own isolated virtual address space, file descriptors, and OS resources; crashing one process does not corrupt another's memory. **Threads** live inside a single process and share the same heap memory and open files, keeping only their own stack and CPU registers.
- **How Engineers Actually Use It:** Engineers run separate processes for fault isolation and multi-core parallelism in languages with a Global Interpreter Lock (like Python workers), while using thread pools inside a single process when tasks must share read-only data (such as large lookup tables) without duplicating RAM.
- **Common Failure Modes:** Spawning unbounded OS threads (each eating ~1–8 MB of stack space plus scheduler overhead), or using threads in Python expecting multi-core speedup on CPU-heavy math when the GIL serializes bytecode execution.
- **Plain-English Prompt Hook:** *"Help me choose between separate worker processes (for safety and CPU parallelism) and shared threads (for low memory overhead), and make sure we put a fixed cap on the number of workers."*

### 3. Virtual Memory, Paging & OOM Killer
- **Core Mechanism:** Programs see contiguous **virtual memory** addresses that the CPU's Memory Management Unit (MMU) maps in 4 KB (or 2 MB huge) **pages** onto scattered physical RAM or disk swap. When total committed memory exceeds physical RAM + swap, the Linux **OOM (Out-Of-Memory) killer** picks a high-memory process and terminates it instantly (`SIGKILL`, exit code 137) to save the machine.
- **How Engineers Actually Use It:** Engineers set container memory limits with headroom, stream large files/datasets in fixed-size chunks instead of `.read()`-ing whole blobs into RAM, and watch **RSS** (Resident Set Size) growth over time to spot leaks early.
- **Common Failure Modes:** Loading an entire 10 GB CSV, JSON array, or model checkpoint into memory at once, or holding unbounded in-memory caches/arrays until the container silently vanishes with exit code 137 and no stack trace.
- **Plain-English Prompt Hook:** *"Please process large files and database results as streams or small batches instead of loading everything into RAM at once, so our service never hits an out-of-memory crash."*

### 4. CPU Cache Locality (L1/L2/L3 & Spatial/Temporal Locality)
- **Core Mechanism:** Reading from main RAM takes ~60–100 nanoseconds, while reading from CPU L1 cache takes ~1 nanosecond—and the CPU fetches memory in 64-byte **cache lines**, not single bytes. **Spatial locality** means contiguous arrays pull neighboring elements into cache for free; **temporal locality** means reusing recently touched data keeps it warm in L1/L2.
- **How Engineers Actually Use It:** Performance engineers store hot records in contiguous arrays or Struct-of-Arrays (SoA) layouts instead of pointer-chasing linked lists, and keep hot working sets compact enough to fit inside L2/L3 cache.
- **Common Failure Modes:** Storing millions of tiny heap-allocated objects linked by pointers (causing a CPU cache miss on nearly every step), or letting two threads repeatedly write to different variables sitting on the same 64-byte cache line (**false sharing**).
- **Plain-English Prompt Hook:** *"Store hot data in flat, contiguous arrays rather than scattered pointer-heavy objects so the CPU doesn't stall waiting on main RAM."*

### 5. Concurrency, Locks & Deadlocks
- **Core Mechanism:** When multiple threads read and modify shared state concurrently, race conditions corrupt data unless guarded by synchronization primitives (mutexes, read-write locks, or atomic compare-and-swap instructions). A **deadlock** freezes two or more threads forever when Thread A holds Lock 1 waiting for Lock 2 while Thread B holds Lock 2 waiting for Lock 1.
- **How Engineers Actually Use It:** Engineers keep shared mutable state as small as possible, prefer immutable data or message-passing channels over shared locks, acquire multiple locks in one strict global order, and never hold a lock while waiting on network I/O.
- **Common Failure Modes:** Holding a mutex across an external API call or database query (stalling every other thread behind one slow network request), or inconsistent lock ordering that works on a developer laptop and deadlocks once a week in production.
- **Plain-English Prompt Hook:** *"Keep any lock around shared state as brief as possible, never hold a lock during a network or disk call, and either pass messages or take locks in one fixed order so threads can't deadlock."*

### 6. Async Event Loops & Non-Blocking I/O
- **Core Mechanism:** An event loop (Node.js, Python `asyncio`, Rust `tokio`) runs on a thread that asks the OS (`epoll`/`kqueue`/`IOCP`) to notify it only when sockets or timers are ready, switching between thousands of waiting tasks in user space without spawning a thread per connection.
- **How Engineers Actually Use It:** Event loops excel at I/O-bound workloads (HTTP gateways, WebSockets, orchestrating LLM API calls). Any heavy CPU work (image resizing, encryption, large JSON parsing, local ML math) is offloaded to a separate worker thread/process pool.
- **Common Failure Modes:** Running a synchronous blocking call (like `time.sleep`, sync SQL driver, or heavy regex/JSON parsing) directly inside an `async` handler—freezing every single concurrent user connected to that event loop.
- **Plain-English Prompt Hook:** *"Make sure nothing on our async event loop blocks for more than a couple of milliseconds—move any heavy CPU math or synchronous library calls onto a worker pool."*

### 7. Networking Stack: TCP, UDP, TLS & HTTP/3 (QUIC)
- **Core Mechanism:** **TCP** guarantees ordered, reliable byte delivery using a 3-way handshake, sequence numbers, and congestion control, while **UDP** sends raw datagrams with no handshake or retransmission. **TLS** encrypts traffic after key exchange, and **HTTP/3 (QUIC)** runs multiplexed encrypted streams over UDP so one dropped packet doesn't freeze unrelated requests (**head-of-line blocking**).
- **How Engineers Actually Use It:** Engineers reuse persistent connection pools (keep-alive) to avoid paying TCP+TLS handshake latency on every request, set explicit connect + read timeouts on every client, and pick WebSockets/SSE for server push or UDP/WebRTC for real-time audio/video where old dropped frames shouldn't pause live playback.
- **Common Failure Modes:** Opening a brand-new HTTPS connection inside a loop (paying 3+ round trips per call and exhausting ephemeral ports), or leaving HTTP clients without timeouts so hung upstream sockets leak indefinitely.
- **Plain-English Prompt Hook:** *"Reuse one persistent HTTP connection pool with strict connect and read timeouts on every external call, so we don't pay handshake delays or hang forever when a partner server stalls."*

### 8. Compilers, Parsers & Abstract Syntax Trees (ASTs)
- **Core Mechanism:** Source code or structured text goes through **lexing** (splitting characters into tokens), **parsing** (checking grammar to build an **Abstract Syntax Tree**, a structured tree representing scopes, calls, and expressions), and optional **lowering/optimization** into bytecode or machine code.
- **How Engineers Actually Use It:** Instead of fragile regexes, engineers use AST parsers (`tree-sitter`, TypeScript Compiler API, Python `ast`) to safely rename symbols, extract function signatures, enforce lint rules, and index codebases for AI coding tools.
- **Common Failure Modes:** Writing complex regexes to parse nested code, HTML, SQL, or JSON—which breaks silently on nested brackets, comments, or string literals containing escaped quotes.
- **Plain-English Prompt Hook:** *"Use a real parser or AST tool instead of regex to inspect or edit code, SQL, or nested syntax, so comments and nested brackets don't break the logic."*

### 9. Fundamental Data Structures & Memory/Lookup Tradeoffs
- **Core Mechanism:** Choosing how data sits in memory sets your speed and RAM floor: **contiguous arrays** give $O(1)$ index access and cache speed; **hash maps** give average $O(1)$ key lookup at ~2–3x memory overhead; **balanced trees / B-trees** keep keys sorted for $O(\log N)$ range queries; **ring buffers** give fixed-memory FIFO queues with zero allocations.
- **How Engineers Actually Use It:** Engineers convert nested $O(N^2)$ list lookups into a hash set/map index ($O(N)$), use sorted structures or heaps when they need top-$K$ or time-range scans, and use bounded ring buffers for recent logs/telemetry so memory stays flat forever.
- **Common Failure Modes:** Using `.includes()` or linear array scans inside a loop over 50,000 items (turning a 10ms job into 30 seconds), or letting an unbounded array/map grow with every request as a hidden memory leak.
- **Plain-English Prompt Hook:** *"Index lookup lists into a map or set before looping so we don't scan arrays inside loops, and cap any in-memory history buffer to a fixed maximum size."*
