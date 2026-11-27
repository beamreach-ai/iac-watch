---
title: "Bicep 0.49: Breaking Changes and How to Upgrade"
description: "Bicep 0.49.2 was released on 6 November 2026. It adds a --config option to the CLI and two version-constraint linter rules. One new compile error, but working templates should not break."
permalink: /bicep-0-49-upgrade-guide/
date: 2026-11-27
---

# Bicep 0.49: Breaking Changes and How to Upgrade

Bicep 0.49.2 was released on 6 November 2026 and is the first 0.49 release on GitHub. The biggest change is a new `--config <path>` option on the Bicep CLI, so one command can use a chosen `bicepconfig.json` instead of the file it would discover. There is one new compile error (BCP386 on some `@sealed()` types), but the maintainers say it only hits templates that could never deploy with real values. Working templates should compile and deploy as before.

*Published 27 November 2026.*

## The short version

- Released: Bicep v0.49.2, 6 November 2026 ([release notes](https://github.com/Azure/bicep/releases/tag/v0.49.2)). The previous release was v0.48.1.
- Breaking changes: no intentional ones. One stricter check (BCP386 on `@sealed()`) and new linter diagnostics can make a build that passed on 0.48.1 report errors or warnings.
- Requires: no new minimum runtime is documented. To pass `--config` through the Azure CLI you need `az bicep run` (Azure CLI 2.88.0 or later) with Bicep CLI v0.49 or later ([docs](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/bicep-config)).
- Upgrade now or wait: upgrade now. It is a minor release with no regressions reported against it in the three weeks since it shipped.
- Do now: build every entrypoint with 0.49.2 in CI and read the new linter output before you change the pinned version.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Bicep 0.49: Breaking Changes and How to Upgrade](https://beamreach.ai/docs/bicep-0-49-upgrade-guide.html).

## Sources

- [Bicep v0.49.2 release notes](https://github.com/Azure/bicep/releases/tag/v0.49.2)
- [Bicep releases list](https://github.com/Azure/bicep/releases)
- [PR #20412: --config option](https://github.com/Azure/bicep/pull/20412)
- [REP 0029: CLI config option](https://github.com/Azure/bicep-reps/blob/main/active/0029-cli-config-option.md)
- [PR #20337: version-constraint linter rules](https://github.com/Azure/bicep/pull/20337)
- [PR #20389: block @sealed() on resource-derived types](https://github.com/Azure/bicep/pull/20389)
- [PR #20396: Az PowerShell guidance](https://github.com/Azure/bicep/pull/20396)
- [Install Bicep tools](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/install)
- [Bicep CLI commands](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/bicep-cli)
- [Configure your Bicep environment](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/bicep-config)
- [Configure Bicep compiler version requirements](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/bicep-config-version)
- [Linter rule: no-conflicting-version-constraints](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/linter-rule-no-conflicting-version-constraints)
- [Linter rule: use-recent-az-powershell-version](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/linter-rule-use-recent-az-powershell-version)
- [Bicep what-if](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if)
- [az group export](https://learn.microsoft.com/en-us/cli/azure/group#az-group-export)
- [Issue #20546](https://github.com/Azure/bicep/issues/20546) and [issue #20556](https://github.com/Azure/bicep/issues/20556)

---

*Drafted with AI assistance; every breaking change and command checked by a second agent against the changelog and docs.*

[All IaC Watch cards](./..) · [IaC Watch on beamreach.ai](https://beamreach.ai/docs/iac-watch.html)
