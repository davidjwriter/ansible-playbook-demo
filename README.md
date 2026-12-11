# ansible-playbook-demo

**Demonstration automation only. Not production code.**

This repository holds three small Ansible roles used by the IBM Host Configuration Assistant (HCA)
demo package. They show how the HCA engine assembles and delivers a package of Ansible automation
to a customer: a git-sourced role, a git-sourced role under a subfolder (`path`), and a closed
role archive.

The roles do harmless, reversible work on a z/OS test system: create folders and files under a
demo area, make a data set, write an operator display message, run an archive round-trip and clean
up. They touch nothing outside the declared demo folder and high-level qualifier (see the guard).

## Contents

| Path | Role | HCA delivery shape |
|---|---|---|
| `roles/demo_dbb_automation/` | `demo_dbb_automation` | git source, no `path` |
| `debugger-sample/roles/demo_debugger_automation/` | `demo_debugger_automation` | git source with `path: debugger-sample` |
| `rse-api-role/` | `demo_rse_api_automation` | closed role archive |

## Versioning

Tagged `v0.1.0` after the first successful live run on the HCA demo system.
Topic branch: `feat/demo-roles`.

## Requirements

- IBM Open Enterprise SDK for Python installed on the managed node
- IBM Z Open Automation Utilities (ZOAU) installed on the managed node
- `ibm.ibm_zos_core` collection (installed by the HCA package's `requirements.yml`)

## Licence

Apache-2.0 — see `LICENSE`.
