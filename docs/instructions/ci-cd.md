# CI/CD and test environments

Read `.agents/skills/cylchatkit-cicd/SKILL.md` before running a build or test, or changing the workflow.

## Environments

| Where | System | Xcode | How it runs |
|:---|:---|:---|:---|
| **GitHub CI/CD** (`.github/workflows/ios.yml`, default for iOS; confirm against CYLTabBarController's `ios.yml`) | **macOS 26** (runner label `macos-26`; Linux jobs use `ubuntu-latest`) | the Xcode that the `macos-26` image provides | Every push and pull request; the macOS jobs build the library, the demo, and the podspec, and run the simulator screenshots |
| **Local run** | **macOS 27** | **Xcode 27** | On the user's own Mac, without GitHub CI/CD: build, run the simulator directly, and test with Xcode 27 |

- "Local run" means exactly that: the work happens on the user's Mac with Xcode 27 and the Simulator, and nothing goes through GitHub Actions. Use the same scripts as CI (`scripts/ci-build-example.sh`, `scripts/demo-screenshots.sh`, `scripts/update-cyltabbarcontroller-commit.sh`) so both environments build the same thing.
- An agent session in the cloud has no Xcode (Linux): it can only run the static checks. Its compile results come from GitHub CI/CD (macOS 26); when the user asks for a local run, hand over the commands for macOS 27 and Xcode 27 instead of guessing.
- The two environments can differ (SDK, Simulator runtimes, iOS 26 and iOS 27 behavior). Report which one produced a result: say "GitHub CI (macOS 26)" or "local (macOS 27, Xcode 27)", and do not treat one as proof for the other. Keep the Liquid Glass guards (see [objc-api.md](objc-api.md)) valid on both SDKs.
- Keep the deployment target at iOS 15.0 in both. Do not raise it because Xcode 27 or macOS 26 allows newer APIs.
- The workflow runs macOS jobs on `${{ vars.MACOS_RUNNER || 'macos-26' }}`; the default stays `macos-26`.
- **Always check the reference workflow first.** Before running or changing anything that depends on the GitHub runner (macOS version, Xcode version, runner label), read [CYLTabBarController's `.github/workflows/ios.yml`](https://github.com/ChenYilong/CYLTabBarController/blob/master/.github/workflows/ios.yml) at its current state to confirm the environment, and keep this repository's workflow in step with it. At the last check (CYLTabBarController `4209e37`, 2026-11-10) it used `runs-on: ${{ vars.MACOS_RUNNER || 'macos-26' }}` (macOS 26, Apple Silicon, default Xcode 26.x) and documented `xcode-27` as the value of the repository variable `MACOS_RUNNER` for the Xcode 27 public preview. For iOS the default GitHub CI/CD environment is **macOS 26** unless that file says otherwise.
- **A local run ignores this restriction.** When the user asks for a local run, do not look up the workflow or the runner: the system is macOS 27 with Xcode 27, on the user's own Mac, using the Simulator directly.

## CI and demo screenshots

- `.github/workflows/ios.yml` and `docs/ci.md` define CI. Keep the workflow, its scripts under `scripts/`, and `docs/ci.md` consistent.
- Every CI run that builds code (library, demo, project, podspec, dependency, or workflow changes) must produce screenshots of the running demo (`ChatKit-OC`) from the `Simulator screenshots` job. When you report the result of such a run, show the screenshots: download the `demo-screenshots` artifact, or decode the base64 blocks the job prints between `===BEGIN SCREENSHOT <name>===` and `===END SCREENSHOT <name>===`, and send the images to the user.
- If a run produces no screenshots, first find out why and change CI (workflow, `scripts/demo-screenshots.sh`, or the demo's `-CYLDemoScreen` launch hook) so that later runs do produce them, then run CI again. Only if that still fails, state the exact reason (failing job, step, and log excerpt) and record it as a `TODO` in `docs/ci.md`.
- Never report a build as verified from compilation alone when the screenshots are missing.
