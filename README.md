# R documentation builder

A GitHub Actions tool for checking what an R package documentation rebuild would change. I use it to generate patches for public repositories under my GitHub account without pushing back to the source branches.

For one target, run [Rebuild R documentation](.github/workflows/rebuild-r-docs.yml) manually from the Actions tab. Use `request.json` for several targets. The builder executes package and README code, so only submit code you trust.

## Submit a batch

Edit `request.json` on `main`. Each entry becomes an independent matrix job. Up to 32 jobs per batch, with four running concurrently; failure of one job does not cancel the others. Use unique IDs for artifacts; replace the example repositories and refs with your targets.

```json
[
  {"id": "simmer-docs", "repository": "Moohan/simmer", "ref": "docs/monitoring-and-reneging", "mode": "docs"},
  {"id": "simmer-baseline", "repository": "Moohan/simmer", "ref": "master", "mode": "docs"}
]
```

Optional fields: `mode` (both/docs/readme, default both), `r_version` (default release), `roxygen_version` (default DESCRIPTION Config/roxygen2/version or RoxygenNote). Use `extra_packages` (an array of CRAN package names) for dependencies required by README examples but not declared in DESCRIPTION. Use `package_dir` to specify a nested package root, e.g. `pkg` for stringdist. A single request object is also accepted. Manual workflow dispatch supports one target.

Every push changing request.json starts the entire submitted batch. Replace previous requests unless you want to repeat them. Workflow changes also trigger the current batch.

## Results

Each job records the exact source SHA, build status, file list, statistics and a full binary-capable Git patch. Patches up to 2 MB are printed in the logs; all patches are retained as artifacts for 14 days. No target repository commits or pushes are made. Review each patch against the source SHA before applying only the intended changes. Failed builds may produce partial patches; do not apply them without investigation.

R packages at the root or in a specified subdirectory and conventional README.Rmd or README.qmd files are supported. Dependencies are installed using r-lib/actions. The checked-out package is installed before README rendering. Only run trusted code, since roxygen and README rendering execute package code. The workflow uses read-only repository permissions and does not require a secret.

## Licence

The workflow and repository configuration are [MIT-licensed](LICENSE). This does not change the licence of any target repository or generated content.
