# Observes scanner 2.0.1

## Azure DevOps fixes

- JSONL export skips malformed pipeline graphs and saves the rest of the scan. The scanner logs each failure, records it in `extensions.pir_export_failures` on the scan record, and marks pipeline graph coverage as partial for the affected projects.
- The scanner updates its PipelineIR dependency to `v1.0.1` to fix graph ID collisions. Jobs with similar names, such as `job-a` and `job_a`, and resources with colliding names, such as containers, packages, and artifacts, are represented separately.

## Downloads

| Platform | Archive |
| --- | --- |
| Linux x64 (glibc 2.31 or later) | `observes-linux-x64.tar.gz` |
| Windows x64 | `observes-windows-x64.zip` |

Verify downloads against `SHA256SUMS`. Run `observes --version` to check the scanner and bundled component versions. [Installation guide](https://docs.observes.io/userguide/scanning/install/)
