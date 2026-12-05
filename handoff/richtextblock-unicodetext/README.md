# RichTextBlock UnicodeText performance handoff

Continue optimizing the Uno Platform port of RichTextBlock and RichTextBlockOverflow to UnicodeText. Retain the WinUI 3 layout, selection, hit-testing, overflow, and trimming behavior. Keep the port close to the Microsoft layout architecture and put engine-specific performance work beneath it. The user asked for one agent and serial local work to limit resource usage. Follow the repository's `AGENTS.md`, the WinUI porting and runtime test skills, and the native WinUI test workflow where a Windows host is available.

## Get the work

From an existing clone of Uno:

```bash
git fetch https://github.com/morning4coffe-dev/uno.git refs/heads/tmp/richtextblock-unicodetext-handoff
git switch -c tmp/richtextblock-unicodetext-handoff FETCH_HEAD
```

| Revision | Purpose |
| --- | --- |
| `5c979ec924f` | Parent of the original migration commit. Use as the historical pre-migration baseline. |
| `ce5cc79f9e4` | First upstream migration revision measured against that parent. |
| `ab03bc71d81` | Unmodified upstream baseline for the cache and glyph-buffer experiments. |
| `76239af6f28` | Tested optimization. Stores glyphs in a contiguous buffer and records each cluster's glyph range and original advance. |
| `01d7fded8ae` | Benchmark fixture with repeated and distinct mixed-direction runs. It is a separate commit so the implementation can be cherry-picked on its own. |
| `fe910337dc4` | Latest upstream migration head inspected when preparing this handoff. Fetch again before working on it. |

The branch preserves the tested optimization on its original base. The current migration belongs to the upstream PR. The benchmark PR is a separate tests-only change. The latest benchmark PR CI passed, including native WinUI and Linux WebGPU. [Migration PR #26741](https://github.com/unoplatform/uno/pull/26741), [benchmark PR #26837](https://github.com/unoplatform/uno/pull/26837), [latest benchmark CI](https://dev.azure.com/uno-platform/1dd81cbd-cb35-41de-a570-b0df3571a196/_build/results?buildId=250946)

## Measured results

All local performance figures are from the same Arm64 macOS Skia host, .NET 10 Release. For each comparison, each binary ran in three fresh processes in the order before, after, after, before, before, after. Tables use the median of the three per-process medians. A warm case uses 12 warmups and 31 timed samples. A first-layout case uses a fresh control for each sample after four warmups and takes 15 timed samples. The timer includes synchronous Measure and Arrange. Allocation counts cover managed UI-thread bytes. See [measurements.csv](measurements.csv) for all 204 per-process observations, including the reported trimming state when available.

### Original migration versus its historical parent

| Workload | Parent | Migration |
| --- | ---: | ---: |
| 512 mixed-direction runs, alternating widths | 2.673 ms | 11.353 ms |
| 512 mixed-direction runs, progressively changing widths | 1.969 ms | 8.396 ms |
| 512 Latin runs, progressively changing widths | 2.770 ms | 8.947 ms |
| First layout, 64 hard-break lines with character ellipsis | 5.146 ms | 3.665 ms |
| First layout, 64 hard-break lines with word ellipsis | 4.840 ms | 3.259 ms |

In the mixed-direction changing-width case, allocations increased from 1,795,296 to 4,330,344 bytes. Latency and allocation remain separate acceptance criteria.

### Glyph buffer versus its matching migration baseline

| Workload | Migration baseline | Glyph buffer | Managed UI-thread bytes before → after |
| --- | ---: | ---: | ---: |
| 512 repeated mixed-direction runs, changing widths | 8.793 ms | 6.659 ms | 4,330,344 → 3,642,232 |
| 512 distinct mixed-direction runs, changing widths | 5.426 ms | 4.342 ms | 4,793,288 → 4,031,448 |
| 512 repeated mixed-direction runs, alternating widths | 11.639 ms | 10.050 ms | 4,297,752 → 3,609,592 |
| First layout, 64 hard-break lines with character ellipsis | 3.593 ms | 3.453 ms | 1,592,096 → 1,401,240 |
| First layout, 64 hard-break lines with word ellipsis | 3.336 ms | 3.263 ms | 1,595,168 → 1,404,312 |

The glyph buffer improves these workloads. The historical 1.969 ms result shows the size of the remaining gap. The distinct-run process medians were noisier than the allocation result. Compare against freshly built baselines after updating the upstream base.

### Rejected experiment

We passed the bounded `UnicodeText.ShapingCache` already used by RichEditBox through the RichTextBlock paragraph cache and reused it across widths and trimmed layouts. A focused test showed width-only layout incurred zero additional shaping operations. In matched runs, repeated mixed-direction resize moved from 7.906 to 8.631 ms, distinct mixed-direction resize from 6.623 to 6.679 ms, and managed allocation stayed effectively flat. The implementation and test are preserved in [shaping-cache-experiment.patch](shaping-cache-experiment.patch), which applies to `ab03bc71d81`.

A .NET EventPipe trace of the unmodified migration identified per-glyph and per-cluster linked-list insertion among prominent active layout samples. Whole-process samples included substantial idle time, so avoid treating those percentages as UI layout percentages. The glyph-buffer experiment addresses glyph storage. Cluster creation, per-layout copies and reordering, and line construction remain candidates for profiling.

## Validation

- The glyph-buffer implementation passed 2,035 targeted macOS Skia runtime cases with 81 platform skips and zero failures. The filter covered RichTextBlock, TextFormatter, RichEditBox, UnicodeText, TextBlock, and TextBox.
- The .NET 11 unit suite built and had identical before/after results on macOS, with 4,543 passed, 107 failed, and 23 skipped. The failed test identities matched. The solution build needed `-p:WarningsNotAsErrors=NU1608` for the Roslyn dependency warning. The macOS unit host needed the existing Uno ICU dylibs beside the test assembly because its output only included Windows ICU binaries.
- The benchmark PR's CI validates the fixture against native WinUI and Uno across platforms. The glyph-buffer implementation itself was validated locally on macOS. Obtain cross-target runtime coverage for the updated optimization before shipping it.
- Track synchronous `IsTextTrimmed` as a diagnostic in these benchmarks. Native WinUI CI reported 0/15 immediately trimmed samples for the ellipsis cases, while Skia locally reported 15/15. The dedicated trimming and geometry tests provide behavioral coverage. Compare the diagnostic when interpreting elapsed times.

## Reproduce

Use two isolated worktrees on the same host. Put the identical benchmark source from `01d7fded8ae` into each worktree:

```bash
bench=src/Uno.UI.RuntimeTests/Microsoft/UI/Xaml/Controls/Given_RichTextBlock_LayoutPerformance.cs
git show 01d7fded8ae:"$bench" > "$bench"
dotnet build src/SamplesApp/SamplesApp/SamplesApp.csproj -c Release -f net10.0-desktop -m:1 \
  -p:UnoTargetFrameworkOverride=net10.0 -p:UnoFastDevBuild=true
```

Run the benchmark from the SamplesApp output directory. Set a distinct absolute XML path for each run and capture stdout for the timing and allocation medians. Validate each XML result before aggregating. Run processes in alternating order and keep other local builds stopped.

```bash
cd src/SamplesApp/SamplesApp/bin/Release/net10.0-desktop
export UITEST_RUNTIME_TESTS_FILTER=$(printf '%s' 'Given_RichTextBlock_LayoutPerformance' | base64)
dotnet SamplesApp.dll --runtime-tests=/absolute/path/benchmark-results.xml > /absolute/path/benchmark.log 2>&1
```

For targeted runtime QA, replace the filter text with:

```text
Given_RichTextBlock|Given_TextFormatter|Given_RichEditBox|Given_UnicodeText|Given_TextBlock|Given_TextBox
```

For the unit suite, use the .NET 11 SDK and run these commands from the repo root. On macOS, if the unit host cannot load ICU, copy `libicudata.dylib` and `libicuuc.dylib` from the SamplesApp output at `runtimes/osx/native` beside the unit test DLL. Keep that workaround local to the build output.

```bash
dotnet build src/Uno.UI-UnitTests-only.slnf -c Release -m:1 \
  -p:UnoTargetFrameworkOverride=net11.0 -p:UnoFastDevBuild=true -p:WarningsNotAsErrors=NU1608
dotnet test --project src/Uno.UI.UnitTests/Uno.UI.UnitTests.csproj --no-build -c Release -f net11.0 \
  -p:UnoTargetFrameworkOverride=net11.0 -p:UnoFastDevBuild=true
```

## Continue from the current upstream migration

1. Fetch the latest `refs/pull/26741/head` from `unoplatform/uno`. Measure its unmodified behavior first with the extended benchmark. The old tables describe pinned snapshots.
2. Inspect `UnicodeText.ShapedText.cs`, `UnicodeText.cs`, `UnicodeParagraphLayout.cs`, `UnicodeTextFormatter.cs`, and `UnicodeTextRunCache.cs`. The current stack has an opt-in reusable `ShapedText` path and size-equivalent layout reuse. At `fe910337dc4`, `UnicodeParagraphLayout.Build` did not pass `previousLayout` to `UnicodeText`, so RichTextBlock took the one-shot shaping path. Confirm this on the latest head. Investigate sharing width-independent shaping between layouts of the same paragraph while preserving cache invalidation for text, fonts, foreground, bidi and flow direction, culture, continuation indices, and hosted inline objects. Existing tests require the full-layout cache to keep only the current width per page.
3. Re-evaluate the glyph buffer on that base. The latest upstream code shares glyph storage through `ShapedText`, so the tested append-only buffer patch needs adaptation. Keep per-layout ellipsis glyphs out of shared glyph storage. Preserve glyph order within clusters, glyph advance and character spacing, and indices when clusters reorder for RTL or are discarded during trimming. Measure each change independently and together.
4. Confirm continuous and alternating-width reflow with both repeated and distinct mixed-direction runs. Profile the remaining cost if the reflow gap persists. Keep the first-layout ellipsis gains and run targeted QA for caret movement, selection, glyph bounds, RTL, overflow, inline elements, tab stops, trimming, font fallback and mutation at the same width. Capture results on additional Uno targets and align production changes with the upstream migration PR.

[Earlier local migration patch](earlier-local-migration.patch) preserves the separate prototype from the initial working tree, including its matching benchmark source. It applies to `41a724406606b6e6cae056b9cca4df3ddf2a03c2` from the upstream `dev/doti/temp-webview2-improve` branch. Use it as historical reference. Review found that it rebuilt and retained a paragraph layout for each collapsed line, a quadratic risk on multiline trimming. The independent upstream port is the continuation base.
