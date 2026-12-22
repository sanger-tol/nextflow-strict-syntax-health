# Nextflow lint results

- Generated: 2026-12-22T00:07:08.310393+00:00
- Nextflow version: 26.12.0-edge
- Summary: 1 warning

## :warning: Warnings

- Warning: `modules/sanger-tol/blobtoolkit/generateparamsfile/main.nf:19:5`: The `when` section is deprecated -- use conditional logic in the calling workflow, or the `process.when` config option to disable a process at runtime

  ```nextflow
      when:
      ^^^^^
  ```
