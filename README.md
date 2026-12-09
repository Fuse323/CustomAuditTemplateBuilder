# CustomAuditTemplateBuilder

CustomAuditTemplateBuilder is a Codex skill for designing Tenable Unix audit files for specific Linux compliance checks. It starts with a basic audit structure and guides a human review of each proposed check and its pass/fail logic before producing a final `.audit` file.

## Prerequisites and installation

- Codex with support for local skills.
- Git, to clone the repository.
- A Tenable product and appropriately configured Linux credentials for testing the generated audits.

Clone this repository into your Codex skills directory:

```sh
git clone https://github.com/Fuse323/CustomAuditTemplateBuilder.git ~/.codex/skills/custom-audit-template-builder
```

Start a new Codex session if necessary for the skill to be discovered.

## Usage

Ask Codex to use `$custom-audit-template-builder` and describe the Linux check you want. For `CMD_EXEC` checks, provide the command or ask for a suggested command. Review the check, pass/fail logic, and treatment of errors and missing evidence. Explicitly approve every check before the final audit file is generated.

The skill produces a proposed Tenable `.audit` file and usage notes after approval. It may consult Tenable documentation to verify syntax and behavior. It does not automatically execute checks on targets or launch scans.

## Limitations

Generated audits require review and testing with the intended Tenable product, scan configuration, Linux distributions, and credentials. Shell checks and Tenable parser behavior can vary; the skill does not guarantee a generated audit is valid or that an inconclusive result will be correctly classified without testing. Runtime module state, installed modules, and module loadability are distinct properties.
