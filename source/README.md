# ogrep Source Map

`ogrep` follows the Omega compiler's layered layout: shared POD contracts sit in `foundation/`, self-contained domain engines live under `subsystems/`, and CLI parsing, presentation, and top-level dispatch live in `application/`. Dependencies flow strictly downward — no subsystem imports from `application/`.

Deep design narratives, hardware causal chains, scope boundaries, and measured justifications live directly in each module's **anchor file** (`anchor-doc-style`) so design reasoning stays beside the code it governs.

## Follow a search from entry to bytes

| Stage | Anchor | Supporting files |
| --- | --- | --- |
| Build plan & 6-target native bindings | [build.omg](../build.omg) | [tests.omg](tests.omg) |
| Shared POD contracts & search options | [foundation/types.omg](foundation/types.omg) | — |
| CLI parsing, matcher compilation & top-level dispatch | [application/application.omg](application/application.omg) | [cli.omg](application/cli.omg), [output.omg](application/output.omg), [records.omg](application/records.omg) |
| Literal, Teddy multi-literal & UTF-8 regex matching | [literal.omg](subsystems/matching/literal.omg), [teddy.omg](subsystems/matching/teddy.omg), [regex.omg](subsystems/matching/regex.omg) | [kernels/](subsystems/matching/kernels), [regex/](subsystems/matching/regex), [unicode.omg](subsystems/matching/unicode.omg), [encoding.omg](subsystems/matching/encoding.omg) |
| Directory traversal, `.gitignore` rules & type filters | [traversal/walker.omg](subsystems/traversal/walker.omg) | [glob.omg](subsystems/traversal/glob.omg) |
| Centralized SIMD dispatch & multi-core parallel execution | [scan_dispatcher.omg](subsystems/execution/scan_dispatcher.omg), [parallel_directory.omg](subsystems/execution/parallel_directory.omg), [parallel_file.omg](subsystems/execution/parallel_file.omg) | — |
| OS-native batch I/O, relative open/read & worker pools | [fast_io.omg](subsystems/platform/fast_io.omg), [threads.omg](subsystems/platform/threads.omg) | [windows_io.omg](subsystems/platform/windows_io.omg), [posix_io.omg](subsystems/platform/posix_io.omg) |

## Dependency layers

```text
foundation/types.omg
  ├── subsystems/matching/   (unicode -> kernels/{types,line_bounds,pair_literal,range_shufti,class_pair,line_anchored,sparse_window,motif_filter} -> literal -> teddy; regex/{types,prefilter_extract,parser,vm,dfa,anchored_suffix} -> regex)
  ├── subsystems/traversal/  (glob -> walker)
  └── subsystems/platform/   (fast_io -> windows_io, posix_io; threads)
        ↓
subsystems/execution/        (scan_dispatcher -> parallel_directory, parallel_file)
        ↓
application/                 (cli, output, records -> application)
```

## Subsystems

| Directory | Anchor(s) | Responsibility |
| --- | --- | --- |
| [foundation](foundation) | [types.omg](foundation/types.omg) | Leaf POD records (`SearchConfig`, `MatchSpan`, `LineMatch`, `FileSearchStats`, result enums) shared across every layer. |
| [subsystems/matching](subsystems/matching) | [literal.omg](subsystems/matching/literal.omg), [teddy.omg](subsystems/matching/teddy.omg), [regex.omg](subsystems/matching/regex.omg) | Modular SIMD prefilter kernel families under [kernels/](subsystems/matching/kernels) (`types`, `line_bounds`, `pair_literal`, `range_shufti`, `class_pair`, `line_anchored`, `sparse_window`, `motif_filter`) with typed per-family `LiteralSearcher` configs, stream-major 128B Slim Teddy (`2`–`64` patterns), UTF-8 Unicode classes/folding ([unicode.omg](subsystems/matching/unicode.omg)), and 5-tier linear-time regex modules under [regex/](subsystems/matching/regex) (`types`, `parser`, `prefilter_extract`, `vm`, `dfa`, `anchored_suffix`). |
| [subsystems/traversal](subsystems/traversal) | [walker.omg](subsystems/traversal/walker.omg) | DFS discovery, full Gitignore precedence (global excludes, `.git/info/exclude`, linked worktree `gitdir:`/`commondir`, ancestor/local `.gitignore`/`.ignore`/`.rgignore`), symlink cycle guard, `--sort-paths`, path globs, and 39 built-in file types ([glob.omg](subsystems/traversal/glob.omg)). |
| [subsystems/execution](subsystems/execution) | [scan_dispatcher.omg](subsystems/execution/scan_dispatcher.omg), [parallel_directory.omg](subsystems/execution/parallel_directory.omg), [parallel_file.omg](subsystems/execution/parallel_file.omg) | Single compile-time monomorphized `LiteralScanKind` × `PlainLineSink` dispatcher ([scan_dispatcher.omg](subsystems/execution/scan_dispatcher.omg)), lock-free work-stealing directory search with a 512-scope nested-`.gitignore` delta pool, and ordered zero-spin byte-range chunk search for large single files (`>= 2 MiB`). |
| [subsystems/platform](subsystems/platform) | [fast_io.omg](subsystems/platform/fast_io.omg), [threads.omg](subsystems/platform/threads.omg) | 64 KiB batch directory reads, relative `NtOpenFile`/`openat`, OS-tuned 1T streaming chunk ceilings (`1 MiB` Windows/macOS, `256 KiB` Linux), Windows single-L3-CCD affinity pinning, Linux pthreads, and Darwin P-core QoS workers. |
| [application](application) | [application.omg](application/application.omg) | Full-word CLI parsing ([cli.omg](application/cli.omg)), buffered text/color/replace/JSON/stats output ([output.omg](application/output.omg), [records.omg](application/records.omg)), hoisted-AVX2 1T streaming, and top-level dispatch. |
