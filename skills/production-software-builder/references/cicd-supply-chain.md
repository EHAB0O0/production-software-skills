# CI/CD & Supply Chain Production Reference

Load when authoring GitHub Actions workflows, cloud OIDC policies, or adding/updating dependencies.

## Package & Slopsquatting Defense
- **Verify Before Installing:** Confirm every AI-suggested package exists in the **target language ecosystem** (prevent cross-ecosystem leakage such as npm package names in `requirements.txt`), is `>= 30` days old with established downloads, and matches official docs—never blindly run `npm install` / `pip install` on unverified names.
- **Disable Auto-Scripts & Pin Hashes:** Run `npm ci --ignore-scripts` (or `npm config set ignore-scripts true`) and `pip install --require-hashes -r requirements.txt` where supported; inspect newly added packages for unexpected `preinstall`/`install`/`postinstall` hooks or native binaries.
- **SBOM & Isolation:** Generate/attest build SBOMs (`syft` + `cosign`) in release pipelines and run untrusted dependency installs in network-restricted CI containers.

## GitHub Actions Security
- **Pin Commit SHAs:** Pin every third-party Action to a full 40-character Commit SHA (`uses: owner/action@<40-hex-sha> # vX.Y.Z`)—never use mutable floating tags (`@v4`, `@v45`).
- **Prevent Shell Injection:** Never interpolate `${{ github.head_ref }}`, `${{ github.event.*.title|body }}`, or LLM output inside `run:` blocks. Pass them via `env:` and reference as double-quoted `"$VAR"`.
- **No `pull_request_target` + Untrusted Checkout:** Never combine `on: pull_request_target` with checking out PR head code (`ref: ${{ github.event.pull_request.head.sha }}`); use `on: pull_request` with `permissions: contents: read`.
- **Prevent Indirect Prompt Injection (`PromptPwnd`):** Never pass untrusted public inputs (`issues`, `issue_comment`, PR bodies) to an AI agent step that has shell/gh write tools or secrets (`GITHUB_TOKEN` write, API keys). Restrict via `author_association` (`OWNER`/`MEMBER`/`COLLABORATOR`) and separate toolless `read-only` classification from privileged jobs.

## Cloud IAM / OIDC Trust Policies
- Always bind OIDC conditions (e.g., AWS `token.actions.githubusercontent.com:sub`) to the exact organization, repository, and branch (`repo:<org>/<repo>:ref:refs/heads/main`)—never leave `sub` absent or wildcarded (`*`).
