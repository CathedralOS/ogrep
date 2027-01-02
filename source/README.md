# HolyGrep Source Map

`HolyGrep` (`holygrep`) follows the Omega compiler's layered layout: shared POD contracts sit in `foundation/`, self-contained domain engines live under `subsystems/`, and CLI parsing, presentation, and top-level dispatch live in `application/`. Dependencies flow strictly downward — no subsystem imports from `application/`.

Deep design narratives, hardware causal chains, scope boundaries, and measured justifications live directly in each module's **anchor file** (`anchor-doc-style`) so design reasoning stays beside the code it governs.

## Follow a search from entry to bytes

| Stage | Anchor | Supporting files |
| --- | --- | --- |
| Build plan & 6-target native bindings | [build.omg](../build.omg) | [tests.omg](tests.omg) |
| Shared POD contracts & search options | [foundation/types.omg](foundation/types.omg) | — |
| CLI parsing, matcher compilation & top-level dispatch | [application/application.omg](application/application.omg) | [matcher.omg](application/matcher.omg), [stream.omg](application/stream.omg), [cli.omg](application/cli.omg), [output.omg](application/output.omg), [records.omg](application/records.omg) |
| Literal, Teddy multi-literal & UTF-8 regex matching | [literal.omg](subsystems/matching/literal.omg), [teddy/teddy.omg](subsystems/matching/teddy/teddy.omg), [regex.omg](subsystems/matching/regex.omg) | [kernels/](subsystems/matching/kernels), [teddy/](subsystems/matching/teddy), [regex/](subsystems/matching/regex), [unicode.omg](subsystems/matching/unicode.omg), [encoding.omg](subsystems/matching/encoding.omg) |
| Directory traversal, `.gitignore` rules & type filters | [walker/walker.omg](subsystems/traversal/walker/walker.omg) | [walker/](subsystems/traversal/walker), [glob.omg](subsystems/traversal/glob.omg) |
| Centralized SIMD dispatch & multi-core parallel execution | [scan_dispatcher.omg](subsystems/execution/scan_dispatcher.omg), [parallel_directory/parallel_directory.omg](subsystems/execution/parallel_directory/parallel_directory.omg), [parallel_file/parallel_file.omg](subsystems/execution/parallel_file/parallel_file.omg) | [parallel_directory/](subsystems/execution/parallel_directory), [parallel_file/](subsystems/execution/parallel_file) |
| OS-native batch I/O, relative open/read & worker pools | [fast_io.omg](subsystems/platform/fast_io.omg), [threads.omg](subsystems/platform/threads.omg) | [windows_io.omg](subsystems/platform/windows_io.omg), [posix_io.omg](subsystems/platform/posix_io.omg) |

## Dependency layers

```text
foundation/types.omg
  ├── subsystems/matching/   (unicode -> kernels/{types,line_bounds,pair_literal,range_shufti,class_pair,line_anchored,sparse_window,motif_filter} -> literal -> teddy/{types,slim,fat,teddy}; regex/{types,prefilter_extract,parser,vm,dfa,anchored_suffix} -> regex)
  ├── subsystems/traversal/  (glob -> walker/{paths,ignore,walker})
  └── subsystems/platform/   (fast_io -> windows_io, posix_io; threads)
        ↓
subsystems/execution/        (scan_dispatcher -> parallel_directory/{types,queues,search,walk,parallel_directory}, parallel_file/{types,chunk_scan,parallel_file})
        ↓
application/                 (cli, output, records, matcher, stream -> application)
```

## Subsystems

| Directory | Anchor(s) | Responsibility |
| --- | --- | --- |
| [foundation](foundation) | [types.omg](foundation/types.omg) | Leaf POD records (`SearchConfig`, `MatchSpan`, `LineMatch`, `FileSearchStats`, result enums) shared across every layer. |
| [subsystems/matching](subsystems/matching) | [literal.omg](subsystems/matching/literal.omg), [teddy/teddy.omg](subsystems/matching/teddy/teddy.omg), [regex.omg](subsystems/matching/regex.omg) | Modular SIMD prefilter kernel families under [kernels/](subsystems/matching/kernels) (`types`, `line_bounds`, `pair_literal`, `range_shufti`, `class_pair`, `line_anchored`, `sparse_window`, `motif_filter`), Teddy multi-literal modules under [teddy/](subsystems/matching/teddy) (`types`, `slim`, `fat`, `teddy`, `tests` for 8-bucket Slim and 16-bucket Fat Teddy over `2`–`256` patterns up to `16 KiB`), UTF-8 Unicode classes/folding ([unicode.omg](subsystems/matching/unicode.omg)), `CathedralOS/Strings` transcoding ([encoding.omg](subsystems/matching/encoding.omg)), and 5-tier linear-time regex modules under [regex/](subsystems/matching/regex) (`types`, `parser`, `prefilter_extract`, `vm`, `dfa`, `anchored_suffix`). |
| [subsystems/traversal](subsystems/traversal) | [walker/walker.omg](subsystems/traversal/walker/walker.omg) | Modular DFS discovery and Gitignore engine under [walker/](subsystems/traversal/walker) (`paths`, `ignore`, `walker`, `tests`) with full Gitignore precedence (global excludes, `.git/info/exclude`, linked worktree `gitdir:`/`commondir`, ancestor/local `.gitignore`/`.ignore`/`.rgignore`, `!` hidden whitelisting), symlink cycle guard, `--sort-paths`, path globs, and 39 built-in file types ([glob.omg](subsystems/traversal/glob.omg)). |
| [subsystems/execution](subsystems/execution) | [scan_dispatcher.omg](subsystems/execution/scan_dispatcher.omg), [parallel_directory/parallel_directory.omg](subsystems/execution/parallel_directory/parallel_directory.omg), [parallel_file/parallel_file.omg](subsystems/execution/parallel_file/parallel_file.omg) | Single compile-time monomorphized `LiteralScanKind` × `PlainLineSink` dispatcher ([scan_dispatcher.omg](subsystems/execution/scan_dispatcher.omg)), modular lock-free work-stealing directory search under [parallel_directory/](subsystems/execution/parallel_directory) (`types`, `queues`, `search`, `walk`, `parallel_directory`) with a 512-scope nested-`.gitignore` delta pool, and ordered zero-spin byte-range chunk search for large single files (`>= 2 MiB`) under [parallel_file/](subsystems/execution/parallel_file) (`types`, `chunk_scan`, `parallel_file`). |
| [subsystems/platform](subsystems/platform) | [fast_io.omg](subsystems/platform/fast_io.omg), [threads.omg](subsystems/platform/threads.omg) | 64 KiB batch directory reads, relative `NtOpenFile`/`openat`, OS-tuned 1T streaming chunk ceilings (`1 MiB` Windows/macOS, `256 KiB` Linux), Windows single-L3-CCD affinity pinning, Linux pthreads, and Darwin P-core QoS workers. |
| [application](application) | [application.omg](application/application.omg) | Full-word CLI parsing ([cli.omg](application/cli.omg)), matcher compilation & Unicode-folded Teddy setup ([matcher.omg](application/matcher.omg)), buffered text/color/replace/JSON/stats output ([output.omg](application/output.omg), [records.omg](application/records.omg)), hoisted-AVX2 1T streaming ([stream.omg](application/stream.omg)), and top-level dispatch ([application.omg](application/application.omg)). |
