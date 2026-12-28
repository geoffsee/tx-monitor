# CI unstick patches (apply when RELEASE_TOKEN has `workflows` write)

Fine-grained PATs without the Workflows permission cannot push
`.github/workflows/*`. Prefer `scripts/unstick-patches/` (includes Weekly
Deploy and Test). Copy onto main once the token has that scope:

```bash
cp scripts/unstick-patches/ci.yml .github/workflows/
cp scripts/unstick-patches/dependabot-auto-merge.yml .github/workflows/
cp scripts/unstick-patches/update-outdated-prs.yml .github/workflows/
cp scripts/unstick-patches/auto-tag.yml .github/workflows/
cp scripts/unstick-patches/weekly-deploy.yml .github/workflows/
```

What they fix:

- Test on `pull_request` instead of `pull_request_target` (GitHub blocks
  `pull_request_target` by default on public repos since 2026-12-02)
- auto-merge via `pull_request` + `RELEASE_TOKEN` stored as a **Dependabot**
  secret so Dependabot merges trigger Auto Tag / Test on main
- outdated-PR rebases comment as RELEASE_TOKEN (Dependabot rejects GITHUB_TOKEN)
- Weekly Deploy safety-net release instead of missing `caretta-action`
- format package.json after `npm version` so Release lint stays green

Last GH013 rejection: 2026-11-24. That week Auto Tag did cut `v1.1.18`
after a non-GITHUB_TOKEN push of the `@xyflow/react` 13 fix (also covering
#99 lockfile); live workflow patches remain blocked without Workflows write.

Last GH013 rejection still in effect as of 2026-12-08. That week Dependabot
#103 needed a Biome 2.6.10 schema/docs unstick; Weekly Deploy remains red on
missing `caretta-action` until live workflow patches can be applied.

Last GH013 rejection still in effect as of 2026-12-15. That week Dependabot
#104 (codeql-action) and the bun-minor-and-patch lockfile bump landed on
main; Auto Tag cut `v1.1.20`. Weekly Deploy is still red on missing
`caretta-action` until these live workflow patches can be applied.

Last GH013 rejection still in effect as of 2026-12-21. That week Dependabot
#107 needed a Biome 2.6.11 schema bump plus formatter fix in `src/types.ts`;
it was merged with the PAT (not GITHUB_TOKEN auto-merge) so Auto Tag cut
`v1.1.21`. #106 (codeql-action) auto-merged via GITHUB_TOKEN and skipped Test
on main. Weekly Deploy is still red on missing `caretta-action`.

Last GH013 rejection still in effect as of 2026-12-28. Dependabot #108 was
green and auto-merge was enabled, but it never landed; it was merged with
the PAT so Auto Tag cut `v1.1.22` and Release succeeded. Test
`pull_request_target` runs still fail at startup (GitHub public-repo default
since 2026-12-02). Weekly Deploy remains red on missing `caretta-action`
(run 52265964184). Live workflow copies, including the Test `pull_request`
switch, stay blocked without Workflows write.
