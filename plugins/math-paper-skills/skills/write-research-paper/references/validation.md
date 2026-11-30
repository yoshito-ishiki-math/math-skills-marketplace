# Running manuscript checks

Choose the project's command for the current scope. A single-paper status or strict review command may already run structural and reference checks. Read its output before rerunning individual tools. If the source files changed during a check, repeat it on the settled revision.

For a Kicho manuscript, use `kicho check` and `kicho build`, or the project's documented wrapper that performs both. Inspect the resulting log and rendered pages. Preserve incremental build state. A recorded PDF can be reused when the input bytes, PDF and tool versions still match its record. Rebuild if that binding is missing or stale.

Run independent read-only checks together when appropriate. Finish a build before inspecting its outputs and use a single writer for each build directory. The sibling `review-scope.yaml` identifies these execution instructions. The project's review criteria and existing author decisions still govern the manuscript.
