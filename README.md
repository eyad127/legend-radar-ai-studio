# Legend Radar — Google AI Studio Import Bundle

This repository is an import-safe split of the complete project restoration bundle.

- `project-bundle.part1.txt` comes first.
- `project-bundle.part2.txt` immediately follows part 1.
- Both files are plain text and are split only at file boundaries.
- Concatenate them in this exact order to recreate the original bundle:

```bash
cat project-bundle.part1.txt project-bundle.part2.txt > legend-radar-project-bundle.txt
```

After concatenation, follow the restoration prompt at the beginning of the resulting file. Do not summarize, omit, rewrite, or reorder any content. The bundle includes text source files, binary assets encoded as Base64, paths, checksums, environment files, and a deterministic Python restoration script.
