# HolyGrep

**HolyGrep** (`holygrep`) searches files, directory trees, and standard input with literal strings, multi-literal alternations, or regular expressions. It is written in pure safe **Omega** — **proved crash-free at compile time, zero `RawMemory`, and zero assembly** — cross-compiles to standalone native binaries for **Windows, Linux, and macOS on x86-64 and Arm64**, and is engineered from measured OS and hardware ceilings upward.

![HolyGrep vs bgrep & ripgrep 16](assets/holygrep_all_benches_side_by_side.png)

<details>
<summary>More launch benchmark &amp; safety slides (per-OS hero, real-world repositories, single-core comparison, compile-time proof)</summary>

![HolyGrep — 50.5 GB/s on a laptop](assets/holygrep_hero.png)
![Real-world codebase throughput](assets/holygrep_codebases.png)
![Single-core comparison](assets/holygrep_single_core.png)
![Proved crash-free without unsafe memory or assembly](assets/holygrep_verified_safety.png)

</details>

```text
holygrep [OPTIONS] PATTERN [PATH ...]
holygrep [OPTIONS] --pattern PATTERN ... [PATH ...]
holygrep [OPTIONS] --pattern-file PATH ... [PATH ...]
holygrep --list-files [OPTIONS] [PATH ...]
holygrep --list-types
```

Use **full-word flags only**. Single-letter options such as `-i`, `-l`, `-c`, `-r`, `-U`, `-b`, and `-p`, short-flag clusters, and a bare `-` are rejected with exit code `2`. Supply values as `--flag VALUE` or `--flag=VALUE`. Use `--` before a positional argument beginning with a dash.

With no paths, a terminal search starts in the current directory. Piped input is searched automatically. A search exits with `0` for a match, `1` for no matches, and `2` for invalid input, capacity limits, or I/O errors.

---

## Benchmarks & Hardware Ceilings

All numbers below are measured end-to-end CLI wall times (including process startup, file I/O, search, and output formatting) against official prebuilt release binaries:

- **`holygrep`:** `v0.1.0`, full UTF-8 Unicode enabled by default
- **`ripgrep 16.0.0`:** official release (`rev 669cb4c755`), tested in both default Unicode mode and `--no-unicode` ASCII mode
- **`ripgrep 14.1.1`:** official Windows MSVC release (included in the Windows 4-way sweep)
- **`bgrep 0.1.9`:** official release (`anoma.ly/release/bgrep/cli/stable.json`)

### Methodology & Contention Disclosure

Read these conditions before drawing conclusions from any row:

1. **Warm OS page cache:** All runs are warm in the host OS page cache (`1`–`2` warmups before timed rounds). Cold NVMe runs cap every grep tool near SSD bandwidth.
2. **Output redirected to `/dev/null` (`NUL` on Windows):** Every tool still formats every matching line and executes every `write`/`WriteFile` syscall; redirecting to null avoids capping all tools at the benchmark harness's parent-process pipe reader.
3. **Interleaved round-robin execution:** Within every table, all tools are executed back-to-back in interleaved rounds (`5` rounds on `torvalds/linux v6.12`, `7` rounds on Windows) and reported by **median** so transient host load affects every competitor equally.
4. **Exact output parity verified before timing:** Every single-file row verified **exact SHA-256 stdout parity** against `rg 16.0.0`; every directory-tree row verified **exact matching line count** (and sorted-line SHA-256 on Windows).
5. **Single-file multithreading caveat:** `ripgrep` intentionally runs **1 thread** on a single file, whereas both `holygrep` and `bgrep` parallelize large single files across threads. Always check the **`1T` (`--threads 1` vs `-j1`)** rows for strict single-core comparisons and the **`torvalds/linux v6.12` directory** tables for multi-file parallel scaling.
6. **Live host contention recorded candidly:**
   - **Windows 7950X:** Desktop with light ambient activity during the 19-case 4-way sweep (and quiet-host 1.08 GB 1T A/B reaching `7.35 GB/s` rare / `7.15 GB/s` common = **96%** of raw `7.69 GB/s` 1 MiB `ReadFile(SEQ)` ceiling).
   - **Linux (x86-64 KVM host):** Quiet host (`loadavg 0.47` during the 86,668-file kernel tree sweep; `loadavg 4.31` during the `1.05 GB` single-file sweep).
   - **Apple M4 (macOS host):** Quiet host during the 86,655-file directory sweep (`loadavg 2.66`), rising to `loadavg 10.30` during the `1.05 GB` single-file sweep. Idle Apple M4 single-file ceiling (`53.04 GB/s` median / `56.87 GB/s` peak MT, `15.46 GB/s` 1T) is also noted alongside the table.

### Test Machines & Measured Raw Hardware Ceilings

Before optimizing `holygrep`, we measured the literal single-process OS and DRAM ceilings on each host using standalone C/Rust probes on a `1.075 GB` warm-cache file:

| Host | CPU / Memory / OS | Warm-PTE DRAM Ceiling | Cold-Process OS Read Ceiling (`pread` / `ReadFile`) | Cold-Process `mmap` (with page faults) | `holygrep` End-to-End Peak (% of OS Ceiling) |
|---|---|---:|---:|---:|---:|
| **Windows x86-64** | AMD Ryzen 9 7950X (16C/32T, 2×32 MiB L3 CCDs, AVX2/AVX-512BW), 126.9 GiB RAM, Windows 11 Build 26300 | `38.0 GB/s` | `15.09 GB/s` unpinned<br>**`21.66 GB/s`** single-L3 CCD (`0xffff`)<br>**`7.69 GB/s`** 1T (1 MiB `SEQ`) | `5.7–7.8 GB/s`<br>(`263,089` faults) | **`23.30 GB/s`** MT / **`7.35 GB/s`** 1T (**96–100%** of Windows `ReadFile` walls) |
| **Linux x86-64** | AMD Ryzen 9 5950X (16 vCPU KVM guest, Zen 3, AVX2), 11 GiB RAM, Ubuntu 24.04.5 LTS (`Linux 6.8.0-151`) | `36.9 GB/s` | **`32.21 GB/s`** MT<br>**`10.79 GB/s`** 1T (256 KiB) | `18.18 GB/s`<br>(`16,424` faults) | **`32.08 GB/s`** MT / **`11.38 GB/s`** 1T (**99.6–100%** of Linux `pread`/`read` walls) |
| **Apple Silicon** | Apple M4 (10C: 4P + 6E, 16 KiB pages, NEON), 16 GiB Unified RAM, macOS 27.2.1 (`26B131`) | `113.7 GB/s` | **`61.83 GB/s`** MT<br>**`23.15 GB/s`** 1T (1 MiB) | `44.18 GB/s`<br>(`65,620` faults) | **`53.04 GB/s`** idle med / **`56.87 GB/s`** peak (**92%** of M4 `pread` wall) |

> **Why cold `mmap` lost on every OS:** For a one-shot CLI process, mapping a 1 GB file incurs `16k`–`263k` minor page faults (and `munmap` TLB shootdowns) before scanning even finishes. Repeated `pread`/`NtReadFile` into L2-resident reusable worker buffers incurred `20`–`2,700` total faults and beat cold `mmap` by **1.4×–2.8×** on every tested OS.
>
> **Why Windows jumped +44% with single-L3-CCD pinning:** On dual-CCD Ryzen CPUs (like the 7950X), unpinned threads reading the same file across both 32 MiB L3 chiplets bounce Windows Cache Manager / `NTFS.sys` locks across the Infinity Fabric (`15.09 GB/s` raw `ReadFile`, `136.9 ms` NTFS directory walk). `holygrep` dynamically queries `GetLogicalProcessorInformationEx(RelationCache, Level 3)` at startup and, when multiple L3 domains exist with `>= 4` logical CPUs per domain, pins its worker pool to the first L3 domain via `SetThreadAffinityMask` (`21.66 GB/s` raw `ReadFile`, `105.1 ms` NTFS walk). On single-L3 CPUs or VMs this is a clean no-op.

---

### 1. Public Reproducible Corpus: `torvalds/linux v6.12` (86,668 Files + `1.050 GB` Single File)

Reproducible from official kernel.org release tarball:
```sh
curl -LO https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.12.tar.xz
tar -xf linux-6.12.tar.xz
# 1.050 GB single file: sorted concatenation of .c/.h files from linux-6.12/ up to 1.05 GB
```

#### Linux (`x86_64`, Ryzen 9 5950X 16-vCPU KVM) — `torvalds/linux v6.12` Directory Tree (`86,668` files, `1.476 GB`, `loadavg 0.47`, **6/6 sweep over `bgrep` & `rg 16`**)

| Workload | Pattern | **`holygrep`** | `bgrep 0.1.9` | `rg 16.0.0` | `rg 16 --no-unicode` | vs `bgrep` | vs `rg 16` | Lines (`hg/rg`) |
|---|---|---:|---:|---:|---:|---:|---:|---|
| **rare** | `PM_QOS_NONEXISTENT_SYMBOL_42` | **89.9 ms** (`964k f/s`) | 95.5 ms | 135.2 ms | 135.4 ms | **1.06× faster** | **1.50× faster** | `0/0` |
| **count-lines** | `EXPORT_SYMBOL_GPL` | **94.1 ms** (`921k f/s`) | 105.9 ms | 142.4 ms | 143.7 ms | **1.13× faster** | **1.51× faster** | `3,481/3,481` |
| **common** | `EXPORT_SYMBOL_GPL` | **95.9 ms** (`904k f/s`) | 102.2 ms | 140.9 ms | 142.2 ms | **1.07× faster** | **1.47× faster** | `20,182/20,182` |
| **ignore-case** | `spin_lock_irqsave` | **101.8 ms** (`852k f/s`) | 107.8 ms | 149.8 ms | 151.9 ms | **1.06× faster** | **1.47× faster** | `17,503/17,503` |
| **regex** | `\bstatic\s+inline\s+[a-z_]+\(` | **103.6 ms** (`836k f/s`) | 109.1 ms | 150.1 ms | 150.9 ms | **1.05× faster** | **1.45× faster** | `122/122` |
| **4-way Teddy** | `spin_lock_irqsave\|mutex_lock_interruptible\|rcu_read_lock\|down_read_trylock` | **104.1 ms** (`833k f/s`) | 108.8 ms | 149.6 ms | 150.2 ms | **1.05× faster** | **1.44× faster** | `24,207/24,207` |

*(Linux `--list-files` on `linux-6.12` runs in `23.4 ms` (`3.70M files/sec` vs `rg 52.0 ms`); across all 86,668 files, `holygrep` makes `285,684` total syscalls vs `bgrep 380,247` and incurs `1,890` minor page faults vs `bgrep 3,703` / `rg 6,252`.)*

#### Linux (`x86_64`) — `1.050 GB` `linux_kernel_1g.c` (`loadavg 4.31`, **12/12 sweep over `bgrep` & `rg 16`**)

| Workload | **`holygrep`** | `bgrep 0.1.9` | `rg 16.0.0` *(1T)* | `rg 16 --no-unicode` *(1T)* | vs `bgrep` | vs `rg 16` | Parity |
|---|---:|---:|---:|---:|---:|---:|---|
| **1G count-lines (MT)** | **32.08 GB/s** | 25.18 GB/s | 7.55 GB/s | 7.48 GB/s | **1.27× faster** | **4.25× faster** | EXACT |
| **1G ignore-case (MT)** | **30.15 GB/s** | 18.23 GB/s | 6.05 GB/s | 6.10 GB/s | **1.65× faster** | **4.99× faster** | EXACT |
| **1G common (MT)** | **30.12 GB/s** | 19.72 GB/s | 7.33 GB/s | 7.44 GB/s | **1.53× faster** | **4.11× faster** | EXACT |
| **1G rare (MT)** | **29.98 GB/s** | 20.15 GB/s | 7.46 GB/s | 7.43 GB/s | **1.49× faster** | **4.02× faster** | EXACT |
| **1G 4-way Teddy (MT)** | **29.85 GB/s** | 15.14 GB/s | 6.24 GB/s | 6.29 GB/s | **1.97× faster** | **4.78× faster** | EXACT |
| **1G 8-way Teddy (MT)** | **29.78 GB/s** | 11.62 GB/s | 5.95 GB/s | 5.92 GB/s | **2.56× faster** | **5.00× faster** | EXACT |
| **1G regex (MT)** | **22.89 GB/s** | 15.09 GB/s | 5.69 GB/s | 6.84 GB/s | **1.52× faster** | **4.02× faster** | EXACT |
| **1G rare (1T)** | **11.38 GB/s** | 6.53 GB/s | 7.48 GB/s | 7.64 GB/s | **1.74× faster** | **1.52× faster** | EXACT |
| **1G common (1T)** | **11.03 GB/s** | 6.46 GB/s | 7.25 GB/s | 7.45 GB/s | **1.71× faster** | **1.52× faster** | EXACT |
| **1G ignore-case (1T)** | **10.56 GB/s** | 5.84 GB/s | 6.00 GB/s | 6.07 GB/s | **1.81× faster** | **1.76× faster** | EXACT |
| **1G regex (1T)** | **8.33 GB/s** | 4.64 GB/s | 5.55 GB/s | 6.47 GB/s | **1.80× faster** | **1.50× faster** | EXACT |
| **1G 4-way Teddy (1T)** | **7.82 GB/s** | 4.59 GB/s | 6.22 GB/s | 6.20 GB/s | **1.70× faster** | **1.26× faster** | EXACT |

#### Apple M4 (`macos_arm64`, 10C) — `torvalds/linux v6.12` Directory Tree (`86,655` files, **`loadavg 2.66`**, **6/6 sweep over `bgrep` & `rg 16`**)

| Workload | **`holygrep`** | `bgrep 0.1.9` | `rg 16.0.0` | `rg 16 --no-unicode` | vs `bgrep` | vs `rg 16` | Lines (`hg/rg`) |
|---|---:|---:|---:|---:|---:|---:|---|
| **count-lines** | **629.3 ms** (`138k f/s`) | 631.4 ms | 644.7 ms | 621.2 ms | **1.00×** | **1.02× faster** | `3,480/3,480` |
| **rare** | **629.9 ms** (`138k f/s`) | 656.9 ms | 639.9 ms | 617.3 ms | **1.04× faster** | **1.02× faster** | `0/0` |
| **regex** | **631.1 ms** (`137k f/s`) | 655.0 ms | 640.0 ms | 620.7 ms | **1.04× faster** | **1.01× faster** | `122/122` |
| **4-way Teddy** | **631.3 ms** (`137k f/s`) | 661.1 ms | 642.7 ms | 620.0 ms | **1.05× faster** | **1.02× faster** | `24,207/24,207` |
| **common** | **632.3 ms** (`137k f/s`) | 656.3 ms | 641.4 ms | 615.5 ms | **1.04× faster** | **1.01× faster** | `20,180/20,180` |
| **ignore-case** | **636.7 ms** (`136k f/s`) | 658.7 ms | 643.4 ms | 619.7 ms | **1.03× faster** | **1.01× faster** | `17,503/17,503` |

#### Apple M4 (`macos_arm64`) — `1.050 GB` `linux_kernel_1g.c` (**`loadavg 10.30`**, **12/12 sweep over BOTH `bgrep` & `rg 16`**)

| Workload | **`holygrep`** | `bgrep 0.1.9` | `rg 16.0.0` *(1T)* | `rg 16 --no-unicode` *(1T)* | vs `bgrep` | vs `rg 16` | Parity |
|---|---:|---:|---:|---:|---:|---:|---|
| **1G count-lines (MT)** | **50.54 GB/s** | 29.21 GB/s | 11.68 GB/s | 11.61 GB/s | **1.73× faster** | **4.33× faster** | EXACT |
| **1G common (MT)** | **49.38 GB/s** | 24.52 GB/s | 11.45 GB/s | 11.57 GB/s | **2.01× faster** | **4.31× faster** | EXACT |
| **1G ignore-case (MT)** | **47.85 GB/s** | 20.20 GB/s | 6.39 GB/s | 6.52 GB/s | **2.37× faster** | **7.48× faster** | EXACT |
| **1G rare (MT)** | **47.26 GB/s** | 25.25 GB/s | 11.65 GB/s | 11.60 GB/s | **1.87× faster** | **4.06× faster** | EXACT |
| **1G 4-way Teddy (MT)** | **32.67 GB/s** | 17.03 GB/s | 6.49 GB/s | 6.49 GB/s | **1.92× faster** | **5.03× faster** | EXACT |
| **1G 8-way Teddy (MT)** | **29.48 GB/s** | 12.40 GB/s | 6.10 GB/s | 6.26 GB/s | **2.38× faster** | **4.83× faster** | EXACT |
| **1G regex (MT)** | **29.32 GB/s** | 17.13 GB/s | 8.33 GB/s | 9.63 GB/s | **1.71× faster** | **3.52× faster** | EXACT |
| **1G rare (1T)** | **15.24 GB/s** | 11.70 GB/s | 11.65 GB/s | 11.61 GB/s | **1.30× faster** | **1.31× faster** | EXACT |
| **1G common (1T)** | **14.98 GB/s** | 11.06 GB/s | 11.52 GB/s | 11.57 GB/s | **1.36× faster** | **1.30× faster** | EXACT |
| **1G ignore-case (1T)** | **13.40 GB/s** | 8.13 GB/s | 6.40 GB/s | 6.53 GB/s | **1.65× faster** | **2.09× faster** | EXACT |
| **1G regex (1T)** | **10.86 GB/s** | 6.38 GB/s | 8.38 GB/s | 9.64 GB/s | **1.70× faster** | **1.30× faster** | EXACT |
| **1G 4-way Teddy (1T)** | **6.62 GB/s** | 6.37 GB/s | 6.50 GB/s | 6.49 GB/s | **1.04× faster** | **1.02× faster** | EXACT |

*(When idle on Apple M4, `holygrep` reaches `53.04 GB/s` median / `56.87 GB/s` peak on `1.11 GB` MT rare and `15.46 GB/s` on 1T rare.)*

---

### 2. Windows 11 x86-64 (Ryzen 9 7950X, 128 GB DDR5) — 19-Case 4-Way Sweep (**19/19 over `bgrep`, `rg 16`, & `rg 14`**)

Measured on `Omega/source` (`7,830` files, `175.8 MB`), `corpus_179m.omg` (`179.2 MB` concatenated source), and `corpus_1g.omg` (`1.075 GB` = 6× concatenated source), median of 7 interleaved rounds, exact SHA-256 parity:

| Workload | **`holygrep`** | `bgrep 0.1.9` | `rg 16.0.0` | `rg 14.1.1` | vs `bgrep` | vs `rg 16` | vs `rg 14` | Parity |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **1.08 GB count-lines (MT)** | **18.99 GB/s** | 10.78 GB/s | 2.52 GB/s | 2.44 GB/s | **1.76× faster** | **7.53× faster** | **7.77× faster** | EXACT |
| **1.08 GB rare (MT)** | **18.55 GB/s** | 9.30 GB/s | 2.71 GB/s | 2.62 GB/s | **1.99× faster** | **6.84× faster** | **7.07× faster** | EXACT |
| **1.08 GB regex (MT)** | **16.98 GB/s** | 3.07 GB/s | 2.06 GB/s | 1.96 GB/s | **5.54× faster** | **8.26× faster** | **8.65× faster** | EXACT |
| **1.08 GB ignore-case (MT)** | **16.91 GB/s** | 3.30 GB/s | 2.06 GB/s | 1.95 GB/s | **5.12× faster** | **8.22× faster** | **8.68× faster** | EXACT |
| **1.08 GB common (MT)** | **14.64 GB/s** | 2.73 GB/s | 2.28 GB/s | 2.18 GB/s | **5.37× faster** | **6.43× faster** | **6.72× faster** | EXACT |
| **179 MB rare (MT)** | **11.24 GB/s** | 5.44 GB/s | 2.43 GB/s | 1.72 GB/s | **2.07× faster** | **4.63× faster** | **6.52× faster** | EXACT |
| **179 MB count-lines (MT)** | **10.25 GB/s** | 6.24 GB/s | 1.77 GB/s | 1.41 GB/s | **1.64× faster** | **5.80× faster** | **7.25× faster** | EXACT |
| **179 MB common (MT)** | **9.66 GB/s** | 2.15 GB/s | 2.03 GB/s | 1.47 GB/s | **4.50× faster** | **4.76× faster** | **6.56× faster** | EXACT |
| **179 MB ignore-case (MT)** | **8.35 GB/s** | 2.29 GB/s | 1.73 GB/s | 1.38 GB/s | **3.65× faster** | **4.83× faster** | **6.05× faster** | EXACT |
| **179 MB regex `-n` (MT)** | **7.76 GB/s** | 1.80 GB/s | 1.55 GB/s | 1.27 GB/s | **4.32× faster** | **5.01× faster** | **6.13× faster** | EXACT |
| **179 MB rare (1T)** | **5.40 GB/s** | 4.10 GB/s | 2.42 GB/s | 1.86 GB/s | **1.32× faster** | **2.23× faster** | **2.90× faster** | EXACT |
| **179 MB common (1T)** | **4.76 GB/s** | 3.71 GB/s | 2.11 GB/s | 1.71 GB/s | **1.28× faster** | **2.26× faster** | **2.78× faster** | EXACT |
| **179 MB ignore-case (1T)** | **4.68 GB/s** | 3.46 GB/s | 1.86 GB/s | 1.54 GB/s | **1.35× faster** | **2.53× faster** | **3.04× faster** | EXACT |
| **179 MB regex `-n` (1T)** | **4.18 GB/s** | 2.82 GB/s | 1.76 GB/s | 1.48 GB/s | **1.48× faster** | **2.38× faster** | **2.83× faster** | EXACT |
| **Dir rare** (`7,823` files) | **2.38 GB/s** (`74.0 ms`) | 1.17 GB/s (`150.2 ms`) | 1.18 GB/s (`148.9 ms`) | 0.59 GB/s | **2.03× faster** | **2.01× faster** | **4.03× faster** | `0/0` |
| **Dir common** | **2.26 GB/s** (`77.8 ms`) | 1.10 GB/s | 1.15 GB/s | 0.45 GB/s | **2.05× faster** | **1.97× faster** | **5.02× faster** | `129,483/129,483` |
| **Dir count-lines** | **2.18 GB/s** (`80.8 ms`) | 1.08 GB/s | 1.05 GB/s | 0.56 GB/s | **2.01× faster** | **2.08× faster** | **3.89× faster** | `846/846` |
| **Dir ignore-case** | **2.15 GB/s** (`81.9 ms`) | 1.08 GB/s | 1.11 GB/s | 0.49 GB/s | **1.99× faster** | **1.94× faster** | **4.39× faster** | `81,596/81,596` |
| **Dir regex** | **1.92 GB/s** (`91.4 ms`) | 1.03 GB/s | 1.11 GB/s | 0.47 GB/s | **1.86× faster** | **1.73× faster** | **4.09× faster** | `113,231/113,231` |

*(On quiet Windows 7950X, `1.08 GB` peaks reach **`23.30 GB/s`** count-lines MT / **`23.07 GB/s`** rare MT, **`7.35 GB/s`** rare 1T (**96%** of raw 1 MiB `ReadFile(SEQ)`), **`7.15 GB/s`** common 1T, **`5.22 GB/s`** 179 MB common 1T (`1.25×` bgrep / `2.38×` ripgrep 16), and **`6.05 GB/s`** 8-way Teddy 1T. Under heavy background load — 10 busy CPU burners saturating the host — `holygrep` still wins `Dir rare` in `86.2 ms` (`1.87×` bgrep), `Dir count-lines` in `87.1 ms` (`2.26×` bgrep), `Dir regex` in `98.9 ms` (`2.12×` bgrep), and `179 MB common 1T` in `46.9 ms` (`1.24×` bgrep). Prefix-less `[0-9]{4}-[0-9]{2}-[0-9]{2}` hits **`6.13 GB/s`** vs `rg 16 0.97 GB/s` (**6.3× faster**); `^[a-z]+_[a-z]+\(` hits **`6.52 GB/s`** vs `rg 16 1.12 GB/s` (**5.8× faster**).)*

---

## Architecture Highlights

- **Zero `RawMemory` & Zero Assembly:** Every buffer, SIMD vector, work-stealing queue, and directory batch is written in compile-time verified safe Omega slices and flat POD arenas — zero inline or hand-written assembly anywhere (`ForeignCodeExecution` is used strictly for OS syscalls/DLL imports).
- **Portable Wide SIMD (`u8x32` → AVX2 on x86-64, paired 128-bit NEON on Arm64):**
  - 2-byte rare-pair prefilter (`source/subsystems/matching/literal.omg`) with zero-copy scalar `verify_pair_block`, branchless overlapping 64-bit/32-bit SWAR exact & case-folded verification, and 4-instruction ARM64 `is_zero_u8x32` (`orr.16b` + `fmov` + `mov.d` + `orr` + `cbnz`).
  - **Slim Teddy SIMD multi-literal matcher** (`source/subsystems/matching/teddy.omg`, `2`–`64` patterns, exact & case-insensitive) using stream-major 128B-unrolled `vpshufb_u8x32` / paired NEON `tbl`, 4-instruction ARM64 zero-check, frequency-ranked rare-column selection, adaptive 2-stream lazy vs full 3-stream SIMD scanning, and exact leftmost-first priority across buckets.
  - Hoisted `delimiter_vec` SIMD line-bound & newline-count kernels + contiguous matching-line run coalescing.
- **Linear-Time UTF-8 Unicode Regex Engine (`source/subsystems/matching/regex.omg`, `source/subsystems/matching/unicode.omg`):**
  - Supports `\w`/`\W`/`\s`/`\S`/`\d`/`\D`/`\b`/`\B`, whole-codepoint `.`, simple Unicode case-folding (`café` ↔ `CAFÉ`, `Привет` ↔ `ПРИВЕТ`, `Ω` ↔ `ω`, `K` ↔ `k`), `--unicode` / `--no-unicode`, and inline `(?u)` / `(?-u)`.
  - Zero-overhead **local-ASCII anchored-suffix verification** + pre-line-bounds fast prefix-hit rejection (false positives like `static int` under `\bstatic\s+inline\s+[a-z_]+\(` reject in nanoseconds without scanning backward for line start or calling `is_pure_ascii` on the line).
  - Automatic progression across pure literal → Slim Teddy → anchored suffix → Shift-Or → cached lazy DFA → Thompson VM.
- **OS-Native Directory & Large-File Engines (`source/subsystems/execution/parallel_directory.omg`, `source/subsystems/execution/parallel_file.omg`):**
  - **Windows:** 64 KiB `NtQueryDirectoryFile` batches + relative `NtOpenFile`/`NtReadFile` + dynamic single-L3-CCD thread affinity pinning (`GetLogicalProcessorInformationEx`).
  - **Linux & macOS:** 64 KiB raw `getdents64` / `getdirentries64` batches + zero-`memset` direct relative `openat` (`syscall 257`/`56` on Linux, `_openat` on Darwin) + per-worker reusable scratch & hoisted SIMD capability probes + `QOS_CLASS_USER_INTERACTIVE` P-core scheduling on Darwin.
  - **Lock-free nested-`.gitignore` work stealing:** 512-scope lock-free delta rule pool + private-stack spillback + subdirs-first batch pre-pass keeps all cores saturated even in repos with hundreds of nested `.gitignore` files (such as `torvalds/linux`).
  - **Ordered zero-spin chunk-parallel & OS-tuned 1T streaming engines:** Zero per-chunk `CPUID`/`XGETBV` or `delimiter_vec` splats, OS-matched 1T streaming chunks (`1 MiB` on Windows & macOS, `256 KiB` on Linux), dynamic slice stealing with nonblocking two-arrival ordered output handoffs, and single-pass `--show-line-numbers` staging.

---

## Examples

```powershell
# Show the first matching byte column and the line offset for each result.
holygrep --literal --show-columns --show-byte-offset 'machine ' ./src

# Group results by file and include two lines of context.
holygrep --heading --context 2 '\bmachine\s+[a-z_]+\(' ./src

# Count individual occurrences of multiple patterns (Teddy SIMD accelerated).
holygrep --count-matches --pattern TODO --pattern FIXME ./src

# Search UTF-8 Unicode words (default) or restrict to ASCII with --no-unicode.
holygrep --only-matches '\w+' unicode.txt
holygrep --no-unicode --only-matches '\w+' unicode.txt

# Wrap every occurrence in brackets and leave the files unchanged.
holygrep --replace '[$0]' 'TODO|FIXME' ./src

# Search across line breaks and print only the matching spans.
holygrep --multiline --dot-matches-newline --only-matches 'start.*?end' notes.txt

# Parse one JSON event at a time.
holygrep --json --context 1 'TODO' ./src | ForEach-Object { $_ | ConvertFrom-Json }

# List Rust files in path order while excluding generated files.
holygrep --list-files --sort-paths --type rust --exclude-glob '**/generated/**' .

# Search standard input explicitly.
Get-Content input.txt | holygrep --stdin --literal --ignore-case 'needle'
```

## CLI reference

### Patterns and matching

| Flag | Effect |
| --- | --- |
| `--pattern PATTERN` | Add a pattern, up to 64 arguments |
| `--pattern-file PATH` | Read one pattern per line, up to 16 files |
| `--literal` | Treat all patterns as literal text |
| `--ignore-case` | Ignore case (simple Unicode folding by default; ASCII-only with `--no-unicode`) |
| `--case-sensitive` | Match case exactly (default) |
| `--smart-case` | Ignore case unless any pattern contains uppercase `A-Z` |
| `--unicode` | Enable UTF-8 Unicode word/space/digit/dot/case-folding semantics (default) |
| `--no-unicode` | Disable Unicode semantics (ASCII byte mode; equivalent to `(?-u)`) |
| `--invert-match` | Select lines outside matches |
| `--whole-word` | Match whole words |
| `--whole-line` | Match entire lines |
| `--multiline` | Allow patterns to span lines while `^` and `$` still match line boundaries |
| `--dot-matches-newline` | Allow `.` to match LF, with or without `--multiline` |

Patterns are alternatives in argument order. Pattern files accept LF or CRLF endings. A blank line supplies an empty pattern. An empty file supplies no patterns. If all sources are empty files, the search exits with `1`.

For a specific line break, use `--multiline 'alpha\nbeta'` for LF or `--multiline 'alpha\r?\nbeta'` for LF and CRLF. A multiline result includes the full lines touched by the match. Use `--only-matches` to select just the matched text.

### Selection and counts

| Flag | Effect |
| --- | --- |
| `--only-matches` | Print each non-overlapping match separately |
| `--count-lines` | Count selected lines per file. For multiline expressions that observe line breaks, count matches |
| `--count-matches` | Count individual matches per file |
| `--list-matching-files` | Print paths containing a match |
| `--list-non-matching-files` | Print paths containing no matches |
| `--list-files` | List searchable files without searching their contents |
| `--max-matches NUM` | Stop after this many matching lines or multiline matches in each file |
| `--quiet` | Suppress output and stop on the first match |
| `--passthrough` | Print matching and non-matching lines, highlighting matches when color is enabled |
| `--context-before NUM` | Show this many lines before each match |
| `--context-after NUM` | Show this many lines after each match |
| `--context NUM` | Show this many lines on both sides of each match |

### Output

| Flag | Effect |
| --- | --- |
| `--show-line-numbers` | Print 1-based line numbers |
| `--hide-line-numbers` | Hide line numbers even when showing columns |
| `--show-columns` | Show the first match's 1-based byte column and enable line numbers unless hidden |
| `--show-byte-offset` | Show the 0-based byte offset of the line, or of the match with `--only-matches` |
| `--show-paths` | Show file paths even for a single file |
| `--hide-paths` | Omit paths and headings from text results |
| `--heading` | Group results under each displayed file path with a blank line between files |
| `--no-heading` | Prefix each result with the path when paths are enabled |
| `--replace TEMPLATE` | Substitute each match in the printed output |
| `--color MODE` | Select `always`, `never` or `auto` (default) |
| `--json` | Emit one JSON event per line |
| `--stats` | Append totals for matches, matched lines, files with matches, files searched and bytes searched |

Path display defaults to on for multiple inputs and directory searches. Terminal output defaults to line numbers, color and headings for visible paths in line and match output. Piped output defaults to per-line paths. A line with all prefixes enabled looks like `src/main.omg:12:5:240:    machine run()`. The column counts bytes from the start of the line, and the offset counts bytes from the start of the file.

`--replace` preserves unmatched text unless combined with `--only-matches`. The template forms `$0`, `${0}` and `$&` expand to the entire match. Use `$$` for one dollar sign or `--replace=` to remove matches. Quote templates with single quotes in PowerShell and POSIX shells to prevent variable expansion.

`--json` emits a subset of ripgrep's event fields. For each file with results, `begin` introduces the path and `end` includes file statistics. The `match` and `context` events carry `path.text`, `lines.text`, `line_number`, `absolute_offset` and `submatches`. Each submatch's `start` and exclusive `end` are byte positions relative to the reported block. Context events have an empty submatch list. Invalid UTF-8 bytes are sanitized in JSON strings. Positions still refer to original input bytes.

The final `summary` event reports `searches`, `searches_with_match`, `bytes_searched`, `matched_lines` and `matches`. With both `--json` and `--stats`, the totals remain in JSON. A single match spanning two physical lines contributes one match and two matched lines to statistics.

### Input and traversal

| Flag | Effect |
| --- | --- |
| `--stdin` | Read standard input explicitly |
| `--include-hidden` | Include hidden files and directories |
| `--glob PATTERN` | Include matching paths, or exclude them with a leading `!` (repeatable) |
| `--exclude-glob PATTERN` | Exclude matching paths (repeatable) |
| `--glob-case-insensitive PATTERN` | Apply a glob without regard to ASCII case (repeatable) |
| `--type NAME` | Include a built-in file type (repeatable) |
| `--exclude-type NAME` | Exclude a built-in file type (repeatable) |
| `--list-types` | Print supported file types and globs |
| `--no-ignore-vcs` | Skip `.gitignore`, `.git/info/exclude`, and global gitignore rules |
| `--no-ignore` | Skip all ignore files (`.gitignore`, `.git/info/exclude`, global gitignore, `.ignore`, `.rgignore`) |
| `--follow-symlinks` | Follow linked files and directories with cycle detection and a depth limit of 64 |
| `--sort-paths` | Search each directory argument in normalized path order |
| `--max-depth NUM` | Limit directory traversal depth |
| `--threads NUM` | Set the worker count for parallel searches (`0` selects automatically) |
| `--binary-as-text` | Search binary files and print matches as text |
| `--binary-detect` | Search binary files and stop on the first match |
| `--null-delimited` | Use NUL (`0x00`) as the record delimiter |
| `--suppress-errors` | Suppress file and directory error messages |

Directory filters apply to discovered entries. Explicit file arguments are searched even if a filter would exclude them. The last matching glob wins. A file must pass both glob and type filters when both are present. Ignore precedence follows Git and ripgrep: global excludes (`core.excludesfile` in `~/.gitconfig`, `$XDG_CONFIG_HOME/git/ignore`, or `~/.config/git/ignore`) → repository `.git/info/exclude` (including linked Git worktree `gitdir:` and `commondir`) → ancestor and local `.gitignore` → `.ignore` → `.rgignore`, with `!` negation overriding earlier rules.

### General

| Flag | Effect |
| --- | --- |
| `--` | Treat remaining arguments as positional |
| `--help` | Show usage and options |
| `--version` | Show version information |

### Limits & Intentional Non-Goals

- **No single-letter short flags by design:** Full-word `--kebab-case` flags only.
- **Linear-time regex engine only:** No PCRE2 backtracking lookarounds or backreferences (`(?<=...)`, `\1`).
- **Pattern & buffer capacities:** Combined pattern input is limited to 1 MiB and 256 entries (Slim Teddy accelerates `2`–`256` literal alternatives up to 16 KiB combined, and `--literal` multi-pattern sets compile directly to Slim Teddy bypassing the regex NFA cap); compiled regexes fit within 512 instructions; chunk-parallel single-file search caps individual records at `2 MiB` (`parallel_directory.omg` grows dynamically for multi-file directory walks); `--multiline` / `--dot-matches-newline` buffer up to `64 MiB`; stdin buffers up to `16 MiB`.
- **Unicode scope:** Supports 1-to-1 simple Unicode case-folding (accelerated via folded UTF-8 Slim Teddy prefilters for non-ASCII case-insensitive literals), UTF-8 `\w`/`\b`/`\s`/`\d`, and whole-codepoint `.`; does not currently implement multi-byte case expansions (`ß` ↔ `SS`), `\p{...}` Unicode property escapes, or non-ASCII codepoint ranges inside `[...]`.
- **Encodings & archives:** Auto-transcodes UTF-16LE/BE BOM files via `CathedralOS/Strings` in both single-file and parallel directory walks (and supports explicit `--encoding`); does not currently decompress `.gz`/`.zst` archives (`-z`).

## Cross-platform builds

Use a matching Omega compiler and library tree. Set `OMEGA_LIBRARY_ROOT` to the library directory. Put `omega` on `PATH`, set `OMEGA_COMPILER`, or supply `--omega PATH` to `holygrep_tools build-all`.

| Operating system | CPU | Build target | Build output |
| --- | --- | --- | --- |
| Windows | x86-64 | `windows_x86_64` | `dist/windows_x86_64/holygrep.exe` |
| Windows | Arm64 | `windows_arm64` | `dist/windows_arm64/holygrep.exe` |
| Linux | x86-64 | `linux_x86_64` | `dist/linux_x86_64/holygrep` |
| Linux | Arm64 | `linux_arm64` | `dist/linux_arm64/holygrep` |
| macOS | Arm64 | `macos_arm64` | `dist/macos_arm64/holygrep` |
| macOS | x86-64 | `macos_x86_64` | `dist/macos_x86_64/holygrep` |

Linux builds use glibc 2.34 pthread symbols. The helper cross-compiles each target in a temporary directory under `target/` and leaves `target/release/` intact. Repeat `--target` to select several targets or omit it to build all six.

### Windows PowerShell

```powershell
$env:OMEGA_LIBRARY_ROOT = 'C:\path\to\Omega\source\library'
$env:OMEGA_COMPILER = 'C:\path\to\omega.exe'

# Build the pure-Omega developer tools once.
& $env:OMEGA_COMPILER build --build-dir target/release/tools tools/build.omg

# Build all six targets or just the local one.
.\target\release\tools\holygrep_tools.exe build-all
.\target\release\tools\holygrep_tools.exe build-all --target windows_x86_64

# Install the build for your CPU and enable it in this session.
$bin = Join-Path $HOME 'bin'
New-Item -ItemType Directory -Path $bin -Force | Out-Null
Copy-Item -LiteralPath '.\dist\windows_x86_64\holygrep.exe' -Destination $bin
$env:Path = "$bin;$env:Path"
holygrep --version
```

### Linux and macOS

```sh
export OMEGA_LIBRARY_ROOT=/path/to/Omega/source/library
export OMEGA_COMPILER=/path/to/omega
target=linux_x86_64   # or macos_arm64, macos_x86_64, linux_arm64
"$OMEGA_COMPILER" build --build-dir target/release/tools tools/build.omg
./target/release/tools/holygrep_tools build-all --target "$target"
mkdir -p "$HOME/.local/bin"
install -m 755 "dist/$target/holygrep" "$HOME/.local/bin/holygrep"
export PATH="$HOME/.local/bin:$PATH"
holygrep --version
```

## Testing & Multi-Corpus Benchmark Suite

Run all `9` registered Omega Psi unit test suites (`cli`, `output`, `literal`, `regex`+`unicode`, `walker`, `glob`, `teddy`, `encoding`, `jit`) and the pure-Omega differential oracle against `ripgrep 16.0.0`:

```sh
"$OMEGA_COMPILER" run --tests build.omg
./target/release/tools/holygrep_tools oracle --holygrep ./dist/linux_x86_64/holygrep --rg rg
```

Run the pure-Omega multi-corpus benchmark suite (`holygrep_tools suite`), which downloads pinned real codebases (`torvalds/linux v6.12`, `python/cpython v3.13.1`, `golang/go go1.23.4`, `microsoft/TypeScript v5.7.2`, `rust-lang/rust 1.84.0`) and competitor releases (`ripgrep`, `bgrep`, `ugrep`, `rawgrep`) into gitignored `.bench_cache/`, generates deterministic synthetic log/stress corpora on demand, verifies streaming `rg` parity on every case, and reports separate **Real-World Headline** vs **Diagnostic & Stress** rollups (median + IQR + geometric mean):

```sh
# Fast offline self-test exercising all 6 suites (zero downloads, < 20s):
./target/release/tools/holygrep_tools suite --holygrep ./dist/linux_x86_64/holygrep --smoke --rounds 3

# Real-world headline suites (Linux C + Polyglot + 1.05 GB Single-File + 256 MiB NDJSON Logs):
./target/release/tools/holygrep_tools suite --holygrep ./dist/linux_x86_64/holygrep --suite headline --rounds 5 --markdown bench.md --json bench.json

# Full 98-case suite (Headline + SIMD Kernels + Minified/UTF-8/Adversarial/.gitignore/-f Stress):
./target/release/tools/holygrep_tools suite --holygrep ./dist/linux_x86_64/holygrep --suite all --ephemeral --rounds 5
```

## Implementation

See [source/README.md](source/README.md) for the layered subsystem map and dependency diagram. Deep design narratives live directly in each subsystem's anchor files.

| File | Role | Responsibility |
| --- | --- | --- |
| `build.omg` | Anchor | 6-target build plan, platform provider selection, native bindings, and test registration |
| `source/foundation/types.omg` | Anchor | Shared leaf POD records (`SearchConfig`, spans, stats, result enums) |
| `source/application/application.omg` | Anchor | Top-level entry (`main`), matcher compilation, hoisted-AVX2 1T streaming, and dispatch |
| `source/application/cli.omg` | Support | Explicit full-word argument parser, usage, and version reporting |
| `source/application/output.omg` | Support | Buffered text, ANSI colors, replacement templates, JSON events, and statistics |
| `source/application/records.omg` | Support | Per-file headings, context rows, multiline records, and prefix formatting |
| `source/subsystems/matching/literal.omg` | Anchor | AVX2/NEON 2-byte rare-pair prefilters, SWAR exact/fold verify, and delimiter scans |
| `source/subsystems/matching/teddy.omg` | Anchor | Stream-major 128B Slim Teddy (`vpshufb`/`tbl`) multi-literal matcher (`2`–`64` patterns) |
| `source/subsystems/matching/regex.omg` | Anchor | UTF-8 regex parser, local-ASCII anchored verifier, Shift-Or, cached lazy DFA, and Thompson VM |
| `source/subsystems/matching/unicode.omg` | Support | UTF-8 decoder, SIMD `is_pure_ascii`, Unicode `\w`/`\s`/`\d` classes, and simple case-folding |
| `source/subsystems/traversal/walker.omg` | Anchor | DFS traversal, `.gitignore`/`.git/info/exclude`/global ignore rules, symlink cycle guard, and path sorting |
| `source/subsystems/traversal/glob.omg` | Support | Path globs and built-in file type registry (39 types + 13 aliases) |
| `source/subsystems/execution/parallel_directory.omg` | Anchor | Lock-free work-stealing directory search with 512-scope nested-`.gitignore` delta pool |
| `source/subsystems/execution/parallel_file.omg` | Anchor | Ordered zero-spin byte-range chunk search for large single files (`>= 2 MiB`) |
| `source/subsystems/platform/fast_io.omg` | Anchor | Cross-OS `PlatformFastIo` boundary: batch directory reads, relative open/read, and 1T chunk ceilings |
| `source/subsystems/platform/threads.omg` | Anchor | Windows L3-CCD affinity pinning, Linux pthreads, and Darwin P-core QoS worker pools |
| `source/subsystems/platform/windows_io.omg` | Support | Windows `CreateFileW`/`NtOpenFile`/`NtReadFile`/`NtQueryDirectoryFile` backend |
| `source/subsystems/platform/posix_io.omg` | Support | Linux/macOS 64 KiB `getdents64`/`getdirentries64` batching and zero-`memset` relative `openat` |
| `source/tests.omg` | Support | Registered Omega Psi unit test suites (`9/9`) |
| `tools/build.omg` | Tool | Build plan for pure-safe `holygrep_tools` (zero `Unsafe`, zero Python) |
| `tools/tools.omg` | Tool | Subcommand router (`build-all`, `oracle`, `bench`, `suite`) |
| `tools/build_all.omg` | Tool | 6-target cross-platform build packager |
| `tools/oracle.omg` | Tool | Pure-Omega differential test suite and `hyperfine` benchmark runner against `ripgrep 16.0.0` |
| `tools/bench_suite.omg` + `tools/bench/` | Tool | Modular multi-corpus benchmark suite (`types`, `corpora`, `synth`, `catalog`, `runner`, `report`) |

## License

Dual-licensed under either of:

- **MIT License** ([LICENSE-MIT](LICENSE-MIT))
- **Apache License, Version 2.0** ([LICENSE-APACHE](LICENSE-APACHE))

at your option.
