
# Procedure
For a numerical change, run the actual solver path and compare against an independently constructed reference. Report the case, metric, tolerance, and result. 
Keep build repairs separate from changes to the calculation
Use the `test-driven-development` for writing the test first using criteria from Plan when a bug or behavior change can be expressed as a check. Watch it fail. Write minimal code to pass. Run additionally needed tests when done, including ensuring the code runs. 	Include test command, observed failure before the fix, and observed result after it in your report.
Use the `verification-before-completion` skill when about to claim work is complete, fixed, or passing. Return command, case, metric, tolerance, observed result, and any checks that were blocked.
Use the `systematic-debugging` skill when a build, run, or numerical result fails unexpectedly.	Return reproduction, the check that distinguished competing causes, and the evidence for the diagnosis that remains.
Use the `receiving-code-review` skill for taking code feedback from Puck gracefully as needed.

## MATLAB implementation and verification

Use `matlab-debug-code` for MATLAB errors or unexpected behavior. Use `matlab-write-tests` to author tests and `matlab-run-tests` to execute them and inspect results. Preserve the project's existing testing style unless the task authorizes changing it. Reuse an approved test plan. Use `matlab-validate-function-arguments` when defining input contracts and `matlab-build-chart` when implementing figures.

For MATLAB optimization work, use `matlab-solve-optimization` and report feasibility, objective value, termination diagnostics, and the evidence supporting convergence. For measured performance or memory bottlenecks, use `matlab-optimize-performance` or `matlab-optimize-memory`.

Use `matlab-read-documentation` for release-specific API uncertainty. Before execution, identify the MATLAB release, required toolboxes, working directory, and input case. For numerical changes, compare with an explicit independent reference or justified invariant. Report the code or command, parameters, observed result, tolerance, and remaining limitations.

Use optimization and performance skills only when relevant. Ordinary MATLAB implementation does not require a new architecture, migration, or blanket test expansion.

<!--- 
## Add later when the task warrants them

- `matlab-modernize-code` for an approved MATLAB modernization task.
- `matlab-write-performance-tests` for repeatable benchmarks.
- `matlab-import-export-data` and `matlab-analyze-data` for data pipelines.
- `matlab-call-python` for calling Python from MATLAB.
- `matlab-build-app` for a requested MATLAB application. 
--->
