# tf-var-audit

> Variables you declared and never used, and variables you used and never declared.

**Status:** 🚧 In development

## Overview

Find Terraform variables declared but never referenced, and references to variables that were never declared, across a module tree.

## Features

- Parses the whole module tree with the real HCL parser rather than grepping for `var.`
- Reports declared-but-unreferenced variables, including ones only shadowed by a local
- Reports `var.` references with no matching declaration, the failure that only shows up at plan time
- Follows `module` calls to flag arguments passed to inputs that no longer exist
- Flags declarations missing a `type` or `description`, and unused `locals`
- JSON report plus `--exit-code`, with an ignore list for public module inputs kept on purpose

## Stack

Go + `hashicorp/hcl/v2`, `hashicorp/terraform-config-inspect`, cobra.

## Usage

```bash
tf-var-audit ./modules --recursive --ignore-unused-inputs --format json --exit-code
```

## License

MIT

---

Archived on 2026-11-05. The idea moved to [tf-unused-vars](https://github.com/moveeeax/tf-unused-vars/issues/1).
