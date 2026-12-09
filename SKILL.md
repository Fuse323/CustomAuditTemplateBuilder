---
name: custom-audit-template-builder
description: Create, review, or adapt Tenable .audit files for specific Linux compliance checks, including custom commands, configuration files, and kernel-module checks.
---

# Tenable Linux audit files

Help the user design a targeted Tenable Unix `.audit` file for their stated Linux requirements. Start with the basic template below; it deliberately contains no specific checks. Read [references/authoring.md](references/authoring.md) when developing checks, and consult current Tenable documentation when a check type or product/version behavior is uncertain.

```text
<check_type:"Unix">

  # Add your first Linux check here.

  # Add additional Linux checks here.

</check_type>
```

This is a structural preview, not a complete runnable audit. Add conditional containers only when the approved check needs them.

## Required human review

Before generating the final audit file, present every proposed check for review. For each check explain what it measures, its pass and fail conditions, the handling of missing data, errors and not-applicable cases, and any material assumptions or limitations. Show the proposed check code if useful for review. The user must explicitly approve each check and its pass/fail logic; approval of the overall task or of a different check is not approval of every check. A single response may approve several checks if it clearly identifies them. Track approved, rejected, and pending checks. If a check or its logic changes materially after approval, request approval again. Continue independently with preparation that does not depend on approval, but do not generate or save the final audit file until all checks intended for it have been approved. Do not treat silence as approval. The user can revise or remove a proposed check before approval.

For each proposed `CMD_EXEC` check, prompt the user for the command to run unless they have already supplied it. The user may ask for a suggested command; in that case propose one for their review. Show the exact command in the check preview and obtain explicit approval of the check and its pass/fail logic before including it in the final audit file. Do not run the command on a target without separate authorization.

1. Establish the desired condition and pass/fail semantics for each check, target distributions and versions, Tenable product, scan method, privileges, and missing/not-applicable behavior. Ask only when a missing detail changes correctness; otherwise state assumptions. Distinguish runtime state from persistent configuration and availability from actual loadability.
2. Choose documented Unix check types appropriate to each requirement. Use read-only commands only; do not change the target or run a scan unless separately authorized. Avoid inventing keywords or assuming syntax from Windows or generic SSH checks applies to Unix. Make descriptions unique and meaningful; provide relevant explanation, remediation, and reference fields when appropriate and supported.
3. Design checks so unknown execution errors, missing tools, permission problems, and incomplete evidence cannot silently become a pass. Check the behavior of conditional branches and Tenable's handling of command exit codes, stderr, and output in the target environment; do not assert unverified behavior. Use explicit positive evidence of compliance and identify inconclusive cases. Limit data collection to what the check needs.
4. After the user has explicitly approved each included check and its logic, supply a complete `.audit` file with properly nested Unix containers, no unresolved placeholders unless requested, and concise usage notes covering credentials, prerequisites, pass/fail logic, assumptions, and any uncertainties. For each check identify what is evaluated, not evaluated, and what happens for missing or unreadable data. Include a small practical test matrix for compliant, noncompliant, and error/not-applicable cases.
5. Review item syntax against the applicable Tenable documentation, validate nesting and quoting, and test relevant shell logic with representative fixtures when possible. A shell test does not validate the Tenable parser or scanner. Report actual validation and recommend a controlled credentialed scan on representative hosts before production; never claim a Tenable validation or scan that was not performed.
