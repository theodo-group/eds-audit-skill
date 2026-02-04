---
name: eds-audit-all
description: Run a comprehensive audit of all EDS requirements
---

# Full EDS Compliance Audit

Run a comprehensive audit of all EDS requirements and generate a consolidated report.

## Usage

```
/eds-audit-all [category]
```

Examples:
```
/eds-audit-all          # Audit all requirements
/eds-audit-all SEC-RES  # Audit all network security requirements
/eds-audit-all SEC-*    # Audit all security requirements
```

## Arguments

- `category` (optional): Filter to audit only specific category (SEC-RES, SEC-CHI, etc.)

## Instructions

1. **Load requirements**
   - Read `referentiel/requirements.yaml`
   - Filter by category if specified

2. **Execute audits sequentially**
   - For each requirement, perform the full audit process by launching an agent using /eds-audit skill
   - Track compliance status for each

3. **Generate consolidated report**
   - Create summary dashboard
   - Individual findings per requirement
   - Overall compliance score
   - Priority remediation list

4. **Save report**
   - Save to `reports/full-audit_<date>.md`

## Output Format

```markdown
# Rapport d'Audit EDS Complet

**Date:** YYYY-MM-DD
**Périmètre:** [All | Category name]

## Tableau de bord

| Catégorie | Conforme | Partiel | Non-conforme | Score |
|-----------|----------|---------|--------------|-------|
| SEC-RES   | 2        | 1       | 1            | 50%   |
| ...       | ...      | ...     | ...          | ...   |
| **Total** | **X**    | **Y**   | **Z**        | **N%**|

## Score Global: XX%

## Exigences Non-Conformes (Priorité Haute)

1. **SEC-RES-2** - Filtrage des flux réseau
   - Lacune: Pas de NetworkPolicies Kubernetes
   - Impact: Critique

## Exigences Partiellement Conformes

...

## Détail par Exigence

### 🟢/🟠/🔴 SEC-RES-1 - Cloisonnement réseau
[Full audit report]

### 🟢/🟠/🔴 SEC-RES-2 - Filtrage des flux réseau
[Full audit report]

...

## Plan de Remédiation Recommandé

| Priorité | Exigence | Action | Effort estimé |
|----------|----------|--------|---------------|
| 1        | SEC-RES-2| Activer NetworkPolicies | Moyen |
| ...      | ...      | ...    | ...           |
```

## Notes

- This is a long-running operation
- Consider running category by category for large audits
- Reports are saved incrementally
