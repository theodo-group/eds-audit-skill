---
name: eds-list
description: List all available EDS requirements from the referential
---

# List EDS Requirements

List all available EDS requirements from the referential.

## Usage

```
/eds-list [category]
```

Examples:
```
/eds-list           # List all requirements
/eds-list SEC-RES   # List network security requirements only
/eds-list SEC-CHI   # List encryption requirements only
```

## Arguments

- `category` (optional): Filter by category prefix (SEC-RES, SEC-CHI, SEC-IAM, SEC-JRN, SEC-PHY, GOV-DOC, GOV-POL, ORG-ROL)

## Instructions

1. Read `referentiel/requirements.yaml`
2. Parse and display requirements in a formatted table
3. If category is specified, filter by that category
4. Show: ID, Category, Title, Number of verification points

## Output Format

Display as a markdown table:

```markdown
| ID | Catégorie | Titre | Points de vérification |
|----|-----------|-------|------------------------|
| SEC-RES-1 | Sécurité Réseau | Cloisonnement réseau | 4 |
| ... | ... | ... | ... |
```

Also show category summary:
- Total requirements per category
- Overall total
