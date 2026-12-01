# GitHub publication

Remote: [truongnathan111-rgb/execute-authority](https://github.com/truongnathan111-rgb/execute-authority), created as **private** on December 1, 2026. Do not change visibility without the owner's decision.

## Initial payload

The initial payload is documentation, editor settings, ignore rules, an optional Rojo project, and empty source directories. It contains no imported game source or assets. Review the actual staged file list before any push; ignore rules are guardrails and do not remove previously tracked files or history.

## Connection and publication

GitHub connection and destination account were confirmed during setup. Use `main` as the default branch and verify remote visibility after publication. Do not paste access tokens or Roblox cookies into chat, source files, commit messages, or remote URLs. No automated Roblox publishing workflow is included.

For a future separate repository, GitHub CLI can create and push a reviewed local repository after authentication and account confirmation:

```powershell
gh repo create execute-authority --private --source . --remote origin --push
```

The remote above already exists; do not run this creation command for it. For another destination, confirm the account and that the repository name is unused. If an organization is the intended owner, specify that confirmed owner explicitly.

Before adding any game code or changing visibility, review the entire tracked tree and Git history for secrets and restricted content. Get separate consent before copying private assets. A private repository does not grant redistribution rights. Rotate any accidentally exposed credentials at their provider; deleting the latest file alone does not remove historical copies.

## Open-source program

Creating a repository alone does not establish eligibility for Anthropic's open-source program. This private scaffold is not an open-source release, and no adoption or contribution statistics are claimed.
