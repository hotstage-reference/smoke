# smoke

A manual smoke test for the Hotstage reference organisation. The workflow in `.github/workflows/smoke.yml` runs only on `workflow_dispatch`, uses no actions and no token permissions, and prints the operating system, `ImageOS`, `ImageVersion` and `RUNNER_ENVIRONMENT` on Linux, Windows and macOS GitHub-hosted runners.

Results are recorded in [docs/reference-org.md](https://github.com/hotstage/hotstage/blob/main/docs/reference-org.md) in hotstage/hotstage.
