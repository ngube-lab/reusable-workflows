# reusable-workflows

Shared GitHub Actions workflows. Callers pin a tag:
`uses: <owner>/reusable-workflows/.github/workflows/<file>.yml@v1`

| Workflow | Used by | Does |
|---|---|---|
| `terraform.yml` | infrastructure repos | fmt, validate, plan (PR comment), approved apply of the saved plan |
| `terraform-module-ci.yml` | modules repo | fmt + init/validate in every module folder |
| `container-app-deploy.yml` | service repos | build, push to ACR, roll out, verify, auto-rollback |
| `release-from-manifest.yml` | shared repos | tag + GitHub Release when `manifest.json` changes |

## Versioning (automatic, from `manifest.json`)
- Bump `"version"` in `manifest.json` in your PR. Merging to `main` creates
  `v1.2.3` plus a GitHub Release, and moves the major tag `v1` to it.
- Callers on `@v1` get fixes automatically; a breaking change ships as
  `2.0.0`, so `v2` is created and nobody on `v1` breaks. For stricter
  control, callers pin a full commit SHA.
- `release-from-manifest.yml` is itself reusable, which the modules repo uses.

## Access
If this repo is private: **Settings → Actions → General → Access →
"Accessible from repositories owned by the user"**, so other repos can call it.

## OIDC note
Azure sees the **caller** repo in the token subject (for example
`repo:<owner>/infrastructure:environment:production`), so the federated
credentials are set per caller repo, not for this one.
