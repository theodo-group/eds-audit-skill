# EDS Audit Agent

Agent Claude Code pour l'audit de conformité de l'infrastructure Client EDS par rapport au référentiel CNIL "Entrepôt de Données de Santé".

## Structure du projet

```
eds-audit-agent/
├── .claude/
│   ├── settings.json      # Configuration des permissions de l'agent
│   └── skills/
│       └── eds-audit.md   # Définition du skill /eds-audit
├── referentiel/
│   └── requirements.yaml  # Base des exigences EDS
├── reports/               # Rapports d'audit générés
├── CLAUDE.md              # Contexte et instructions de l'agent
└── README.md              # Cette documentation
```

## Prérequis

1. **Claude Code CLI** installé et configuré
2. **gcloud CLI** configuré pour l'environnement S3NS
3. Accès aux repositories:
   - `eds-client-infra/` (Terraform)
   - `eds-client-gitops/` (Kubernetes)

## Installation

```bash
# Cloner le repository (si pas déjà fait)
cd /path/to/Client

# Vérifier que gcloud est configuré
gcloud projects list | grep s3ns
```

## Utilisation

### Lancer un audit

Depuis le dossier `eds-audit-agent/`:

```bash
# Lancer Claude Code
claude

# Utiliser le skill d'audit
/eds-audit SEC-RES-2
```

### Auditer toutes les exigences d'une catégorie

```bash
# Dans Claude Code
/eds-audit SEC-RES-*
```

### Lister les exigences disponibles

```bash
# Dans Claude Code
Montre-moi toutes les exigences disponibles dans le référentiel
```

## Exigences couvertes

| Catégorie | Code | Description |
|-----------|------|-------------|
| Réseau | SEC-RES-1 à SEC-RES-4 | Cloisonnement, filtrage, accès Internet, administration |
| Chiffrement | SEC-CHI-1 à SEC-CHI-3 | Repos, transit, gestion des clés |
| IAM | SEC-IAM-1 à SEC-IAM-3 | Authentification, moindre privilège, revue |
| Journalisation | SEC-JRN-1 à SEC-JRN-3 | Traçabilité, conservation, surveillance |
| Physique | SEC-PHY-1 à SEC-PHY-2 | Localisation, certifications |
| Documentation | GOV-DOC-1 à GOV-DOC-2 | Architecture, registre |
| Politiques | GOV-POL-1 à GOV-POL-2 | PSSI, incidents |
| Organisation | ORG-ROL-1 à ORG-ROL-2 | DPO, RSSI |

## Format des rapports

Chaque audit génère un rapport structuré:

```markdown
## Rapport d'évaluation de conformité [ID]

**Exigence:** [Texte complet]

### Verdict: CONFORME | PARTIELLEMENT CONFORME | NON CONFORME

### Éléments de conformité identifiés
| Mesure | Statut | Localisation |

### Éléments de non-conformité
| Lacune | Impact | Recommandation |

### Recommandations pour conformité complète

### Conclusion
```

## Personnalisation

### Ajouter une nouvelle exigence

Éditer `referentiel/requirements.yaml`:

```yaml
requirements:
  NEW-REQ-1:
    category: SEC-XXX
    title: "Titre de l'exigence"
    description: "Description complète"
    verification_points:
      - "Point de vérification 1"
      - "Point de vérification 2"
    gcp_components:
      - "Composant GCP concerné"
```

### Modifier les permissions de l'agent

Éditer `.claude/settings.json` pour ajuster les commandes autorisées/interdites.

## Mode de fonctionnement

L'agent fonctionne en **mode lecture seule**:
- Lecture du code Terraform/Terragrunt
- Lecture des configurations Kubernetes
- Requêtes gcloud en lecture (list, describe, get)
- Aucune modification de l'infrastructure

## Intégration CI/CD

Pour automatiser les audits dans une pipeline:

```bash
# Exemple avec GitHub Actions
- name: Run EDS Audit
  run: |
    echo "/eds-audit SEC-RES-2" | claude --no-interactive
```

## Contribuer

1. Mettre à jour `referentiel/requirements.yaml` avec les nouvelles exigences CNIL
2. Enrichir les `verification_points` basés sur les retours d'audit
3. Ajouter des skills spécialisés dans `.claude/skills/` si nécessaire

## Support

Pour toute question sur:
- Le référentiel EDS CNIL: https://www.cnil.fr/fr/la-cnil-adopte-un-referentiel-sur-les-entrepots-de-donnees-de-sante
