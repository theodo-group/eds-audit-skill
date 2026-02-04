---
name: eds-audit
description: Audit infrastructure compliance against a specific EDS requirement
---

# EDS Compliance Audit

Audit infrastructure compliance against a specific EDS (Entrepôt de Données de Santé) requirement.

## Usage

```
/eds-audit <requirement_id>
```

Example:
```
/eds-audit SEC-RES-2
```

## Arguments

- `requirement_id` (required): The EDS requirement identifier to audit (e.g., SEC-RES-1, SEC-CHI-3, GOV-DOC-1)

## Instructions

When this skill is invoked with a requirement ID:

1. **Load the requirement specification**
   - Read `referentiel/requirements.yaml` to get the full requirement details
   - If the requirement ID is not found, list available requirements and ask for clarification

2. **Identify audit scope**
   - Based on the requirement category (SEC, GOV, ORG, etc.), determine which components to analyze:
     - `SEC-RES-*` (Réseau): Network, firewall, VPC configurations
     - `SEC-CHI-*` (Chiffrement): Encryption, KMS, TLS configurations
     - `SEC-IAM-*` (Identité): IAM, RBAC, authentication
     - `SEC-JRN-*` (Journalisation): Logging, audit trails
     - `GOV-*` (Gouvernance): Policies, documentation, procedures
     - `ORG-*` (Organisation): Roles, responsibilities

3. **Analyze infrastructure code**
   - Search relevant Terraform modules in `../eds-client-infra/modules/`
   - Check environment configurations in `../eds-client-infra/layers/`
   - Review Kubernetes configs in `../eds-client-gitops/`

4. **Verify deployed state**
   - Use `gcloud` commands to verify actual deployment matches code
   - Check for configuration drift or missing resources
   - Projects use format: `s3ns:<project-name>`

5. **Generate compliance report**
   - Use the standard report format from CLAUDE.md
   - Include specific file paths and line numbers as evidence
   - Provide actionable recommendations for any gaps

6. **Save the report**
   - Save the report to `reports/<requirement_id>_<date>.md`
   - Date format: YYYY-MM-DD

## Output

The skill produces:
1. A detailed compliance report displayed in the terminal
2. A saved report file in `reports/` directory
