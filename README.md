# No Claude Licenses — Strict Edition (`+NC-2.0-STRICT` Suite)

A hardened collection of standard GitHub licenses adapted with the **STRICT NO CLAUDE EXCLUSION, ANTI-CIRCUMVENTION & RESERVATION OF RIGHTS (NC-2.0 STRICT ADDENDUM)**.

> **Root License:** The root `LICENSE` file uses **MITNC-2.0-STRICT** (`MIT + STRICT NO CLAUDE License`).

---

## Included Strict Licenses

| Folder | SPDX Identifier | Base License Type | Description |
| :--- | :--- | :--- | :--- |
| `MITNC/` | `LicenseRef-MITNC-2.0-STRICT` | Permissive | Short permissive license + Strict NC-2.0 Addendum (matches root `LICENSE`). |
| `Apache-2.0NC/` | `LicenseRef-Apache-2.0NC-2.0-STRICT` | Permissive + Patent | Patent grant & retaliation + Strict NC-2.0 Addendum. |
| `GPL-3.0NC/` | `LicenseRef-GPL-3.0NC-2.0-STRICT` | Strong Copyleft | GPL v3 strong copyleft + Strict NC-2.0 Addendum. |
| `GPL-2.0NC/` | `LicenseRef-GPL-2.0NC-2.0-STRICT` | Strong Copyleft | GPL v2 strong copyleft + Strict NC-2.0 Addendum. |
| `LGPL-3.0NC/` | `LicenseRef-LGPL-3.0NC-2.0-STRICT` | Weak Copyleft | Library weak copyleft + Strict NC-2.0 Addendum. |
| `AGPL-3.0NC/` | `LicenseRef-AGPL-3.0NC-2.0-STRICT` | Network Copyleft | Network/SaaS copyleft + Strict NC-2.0 Addendum. |
| `BSD-3-ClauseNC/` | `LicenseRef-BSD-3-ClauseNC-2.0-STRICT` | Permissive | BSD 3-Clause + Strict NC-2.0 Addendum. |
| `BSD-2-ClauseNC/` | `LicenseRef-BSD-2-ClauseNC-2.0-STRICT` | Permissive | BSD 2-Clause + Strict NC-2.0 Addendum. |
| `ISCNC/` | `LicenseRef-ISCNC-2.0-STRICT` | Permissive | ISC permissive license + Strict NC-2.0 Addendum. |
| `MPL-2.0NC/` | `LicenseRef-MPL-2.0NC-2.0-STRICT` | File-Level Copyleft | File-level copyleft + Strict NC-2.0 Addendum. |
| `EPL-2.0NC/` | `LicenseRef-EPL-2.0NC-2.0-STRICT` | Weak Copyleft | Eclipse Public License v2.0 + Strict NC-2.0 Addendum. |
| `BSL-1.0NC/` | `LicenseRef-BSL-1.0NC-2.0-STRICT` | Permissive | Boost Software License 1.0 + Strict NC-2.0 Addendum. |
| `UnlicenseNC/` | `LicenseRef-UnlicenseNC-2.0-STRICT` | Minimal / Reserved | Minimal restrictions for non-Excluded parties + Strict NC-2.0 Addendum. |

---

## What Makes `NC-2.0-STRICT` Stronger?

Compared to the v1.0 addendum, `NC-2.0-STRICT` adds:
1. **Tighter Affiliate Threshold (25%+)**: Covers subsidiaries, holding entities, board representation, and >5% equity holders acting for Anthropic, PBC.
2. **Proxy & Pass-Through Ban**: Explicitly blocks data brokers, API wrappers, aggregators, and third-party intermediaries from supplying the Work to Anthropic.
3. **Anti-Circumvention / Clean-Room Ban**: Prohibits paraphrasing, translating, or summarizing the Work using Anthropic tools to bypass the license, and prohibits sending the Work to Anthropic endpoints with logging, caching, or training enabled.
4. **Viral Taint / Non-Strippability**: Stripping or relicensing without the addendum voids all rights *ab initio* (from the beginning).
5. **No Cure Period for Intentional Breach + Tighter Unintentional Cure (15 Days)**: Intentional breaches terminate permanently without notice; unintentional breaches by non-Excluded parties have 15 calendar days to destroy offending copies.
6. **Remedies Clause**: Expressly entitles the copyright holder to seek injunctive relief, disgorgement of profits, model-weight deletion / machine unlearning orders, and legal fees.

---

## How to Use

1. Copy `LICENSE` from the folder of your choice into your repository root.
2. Replace `[Copyright Holder]` and `2026` with your name/organization and year.

---

## Legal Note

These licenses are **source-available / non-OSI-approved**. Consult a qualified IP attorney for jurisdiction-specific enforceability and litigation advice.

---

## Technical Protection (`robots/robots.txt`)

A ready-to-use `robots.txt` file is included in the `robots/` folder to technically signal and block Anthropic/Claude crawlers (`ClaudeBot`, `Claude-Web`, `Claude-User`, `Claude-SearchBot`, and `anthropic-ai`) from indexing or scraping your website or documentation.

To use it, place `robots/robots.txt` at the root of your web server (`https://yourdomain.com/robots.txt`).
