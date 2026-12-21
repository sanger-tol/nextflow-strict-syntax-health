# Nextflow lint results

- Generated: 2026-12-21T00:03:46.371271+00:00
- Nextflow version: 26.12.0-edge
- Summary: 1 warning

## :warning: Warnings

- Warning: `modules/sanger-tol/busco/buscofulltabletogenebedgraph/main.nf:21:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^^
  ```
