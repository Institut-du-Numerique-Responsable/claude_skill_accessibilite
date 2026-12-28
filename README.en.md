# Create a compliant RGAA accessibility statement

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-blanc.svg">
    <img src="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-couleur.svg" alt="Institut du Numérique Responsable" width="300">
  </picture>
</p>

🇫🇷 [Lire en français](README.md)

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![RGAA 4.1.2](https://img.shields.io/badge/RGAA-4.1.2-005AEE.svg)](https://accessibilite.numerique.gouv.fr/)
[![Public page](https://img.shields.io/badge/page-online-brightgreen.svg)](https://institut-du-numerique-responsable.github.io/claude_skill_accessibilite/)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-orange.svg)](CONTRIBUTING.md)

**Claude Code skill** for generating an **RGAA 4.1.2 (French web accessibility standard) accessibility statement** that complies with the French State's official template, under **article 47 de la loi n°2005-102** (Article 47 of French Law No. 2005-102).

Published by the [Institut du Numérique Responsable](https://institutnr.org/).
Public page: [institut-du-numerique-responsable.github.io/claude_skill_accessibilite](https://institut-du-numerique-responsable.github.io/claude_skill_accessibilite/)

---

## Primary audiences

| Audience | Description |
|--------|-------------|
| **Accessibility managers** | In public administrations (State, local authorities, public institutions) |
| **Public sector** | Organisations delegated to provide a public service |
| **Developers** | Technical teams in charge of accessibility compliance |

---

## Why this skill

Every public entity must publish an **accessibility statement** that complies with a strict official template.

Writing this document manually is **error-prone**:
- Missing mandatory sections
- Compliance rates inconsistent with the audit
- Unintentional rewording of the legal text
- Confusion between the two metrics (percentage of criteria met vs average compliance rate)

This skill **structures the collection of audit data** and generates the statement from the [official template of the French State design system](https://design.numerique.gouv.fr/outils/exemple-declaration-accessibilite/), **without ever inventing results**.

---

## Editorial workflow

### 1️⃣ RGAA audit
Carry out a full audit with a qualified tool (Tanaguru, AccessiNum) or a certified auditor.
Note:
- The non-conformities found
- The derogations for disproportionate burden
- The compliance rates (percentage of criteria met AND average rate)

### 2️⃣ Verified data
The skill collects your data and **validates its consistency**:
- The compliance level (fully/partially/non-compliant) must match the rates
- Every derogation must have a justification **and** an accessible alternative
- All mandatory fields are present

### 3️⃣ Statement ready to publish
Automatic generation of a **compliant Markdown statement**, ready to be published.
All official links (Défenseur des droits, the French Defender of Rights; gouv.fr template) are included.

---

## What it does

✅ **Collects** the necessary data:
- RGAA 4.1.2 audit (date, auditor)
- **Percentage of criteria met** and **average compliance rate** (two distinct metrics)
- Non-conformities with correction deadlines
- Derogations with justification **and accessible alternative**
- Technologies, test environments, pages checked
- Links to the **multi-year accessibility plan** (schéma pluriannuel) and the **action plan** (when they exist)

✅ **Generates** a complete accessibility statement in Markdown, from [`template.md`](skills/rgaa-declaration-accessibilite/template.md).

✅ **Preserves word for word** the legal notices:
- Commitment under **article 47 de la loi n°2005-102 du 11 février 2005** (Article 47 of French Law No. 2005-102 of 11 February 2005)
- Procedure for appealing to the **Défenseur des droits**

✅ **Explicitly flags** missing information rather than guessing it.

---

## What it does not do

❌ **Does not carry out** the RGAA audit itself (use a dedicated audit tool or a qualified RGAA auditor).

❌ **Does not fix** code to make a site accessible — it is a skill for **drafting statements**, not for technical remediation.

❌ **Does not invent** compliance rates or lists of non-conformities: if no audit is provided, it says so and stops.

❌ **Does not treat** the multi-year accessibility plan as a standalone deliverable — this skill only generates the statement.

---

## Installation

Copy the skill folder into your Claude skills directory:

```bash
cp -r skills/rgaa-declaration-accessibilite ~/.claude/skills/
```

Or place it in `.claude/skills/` at the root of a project to enable it for that project only.

---

## Usage

In **Claude Code**, invoke the skill whenever a task involves:
- An accessibility statement to create or update
- An RGAA audit to formalise as a legal statement

Claude asks the necessary questions about the **missing fields** (see [Expected fields](#expected-fields)), then generates the statement.
The detailed process is documented in [`SKILL.md`](skills/rgaa-declaration-accessibilite/SKILL.md).

---

## Example

**Request:**

> Génère la déclaration d’accessibilité pour www.exemple.gouv.fr. 
> Audit RGAA 4.1.2 du 12/03/2026, partiellement conforme, 
> 72% de critères respectés, taux moyen de conformité 85%, 
> non-conformité sur les formulaires (échéance T3 2026), 
> dérogation pour les vidéos (justification : coût de 50 000€, alternative : transcripts disponibles).

**Output (excerpt):**

```markdown
## État de conformité

www.exemple.gouv.fr est partiellement conforme avec le référentiel général
d’amélioration de l’accessibilité (RGAA 4.1.2), en raison des non-conformités
et des dérogations énumérées ci-dessous.

**Résultats des tests** :
- **Pourcentage de critères respectés** : 72%
- **Taux moyen de conformité** des critères applicables : 85%

## Contenus non accessibles

### Non-conformités
- **Formulaires** : erreurs de saisie non annoncées aux lecteurs d’écran.
  Échéance de mise en conformité : T3 2026.

### Dérogations pour charge disproportionnée
- **Vidéos pré-existantes** : 150 vidéos sans sous-titres.
  **Justification** : Coût estimé à 50 000€.
  **Alternative accessible** : Transcripts disponibles sur demande.
```

Fields that are not provided are **requested before generation**, never invented.

---

## Expected fields

| Field | Mandatory | Example |
|-------|-------------|---------|
| Organisation | ✅ | Institut du Numérique Responsable |
| Service | ✅ | INR website |
| Site/app URL | ✅ | https://institutnr.org |
| RGAA version | ✅ | RGAA 4.1.2 (fixed) |
| Audit date | ✅ | 12/03/2026 |
| Auditor | ✅ | Société Audit Accessibilité |
| Compliance level | ✅ | non / partially / fully compliant |
| **Percentage of criteria met** | ✅ | 72% |
| **Average compliance rate** | ✅ | 85% |
| Non-conformities | ✅ | title + description + deadline |
| Derogations | ✅ | title + description + justification + **accessible alternative** |
| Multi-year accessibility plan (URL) | ⚠️ | https://exemple.gouv.fr/schema-pluriannuel |
| Action plan (URL) | ⚠️ | https://exemple.gouv.fr/plan-action |
| Accessibility strategy | ✅ | Annual training, quarterly audits… |
| Technologies | ✅ | HTML5, CSS, JS, ARIA… |
| Test environments | ✅ | Firefox + NVDA, Safari + VoiceOver |
| Evaluation tools | ✅ | Tanaguru, AccessiNum |
| Pages checked | ✅ | List of URLs |
| Date the statement was established | ✅ | 01/01/2026 |
| Date of last update | ✅ | 27/08/2026 |
| Contact | ✅ | accessibilite@exemple.gouv.fr |

> ⚠️ = Required if applicable. The skill explicitly flags missing fields.

Full details in [`SKILL.md`](skills/rgaa-declaration-accessibilite/SKILL.md).

---

## Automatic validations

The skill **validates the consistency** of the data before generation:

| Rule | Condition |
|-------|-----------|
| Level = Fully compliant | Must have **100%** for both rates |
| Level = Partially compliant | Must have **>= 50%** and **< 100%** for both rates |
| Level = Non-compliant | Must have **< 50%** for both rates |
| Derogation | Must have a **justification** |
| Derogation with alternative | Must include the **accessible alternative** if there is one |

---

## Repository structure

```
.
├── README.md                    # Main documentation
├── CONTRIBUTING.md             # Contribution rules
├── LICENSE                     # MIT License
├── CHANGELOG.md                # Change history
├── SECURITY.md                 # Security policy
├── docs/
│   ├── index.html              # Public page (GitHub Pages)
│   ├── llms.txt                # Summary for AI assistants
│   ├── robots.txt              # Crawling directives
│   └── sitemap.xml             # Sitemap
└── skills/
    └── rgaa-declaration-accessibilite/
        ├── SKILL.md             # Triggers, fields, steps
        └── template.md          # RGAA 4.1.2 template with placeholders

└── tests/
    └── test_project.py          # Compliance tests (29 tests)

└── .github/
    ├── workflows/
    │   └── quality.yml          # Continuous integration
    ├── PULL_REQUEST_TEMPLATE.md
    └── ISSUE_TEMPLATE/
        └── bug.yml
```

---

## Contributing

Contributions are welcome via **pull request** — no direct pushes to `main` (protected branch, review required).

See [CONTRIBUTING.md](CONTRIBUTING.md).

**Specific rules:**
- Any change to the **legal text** (article 47 commitment, appeal procedure) must be justified by a proven discrepancy with the official gouv.fr template, **not a stylistic rewording**.
- The tests must **all pass** before merging.
- Commits must **never** credit an AI as author or co-author.

---

## Safety and reliability

✅ **The skill never fabricates** audit results: when data is missing, it asks the question rather than filling in the gap arbitrarily.

✅ **The legal sections** (appeal to the Défenseur des droits, article 47 commitment) are **fixed** and must not be paraphrased.

✅ **Report any discrepancy** between `template.md` and the official template via an [issue](../../issues).

---

## Official resources

| Resource | Description |
|-----------|-------------|
| [Official template](https://design.numerique.gouv.fr/outils/exemple-declaration-accessibilite/) | French State design system — template to follow |
| [RGAA 4.1.2](https://accessibilite.numerique.gouv.fr/) | Official standard applicable in France |
| [Legal obligations](https://accessibilite.numerique.gouv.fr/obligations/declaration-accessibilite/) | Who is concerned, mandatory content, penalties |
| [Article 47](https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000031977820) | Legal obligation (loi n°2005-102) |
| [Défenseur des droits](https://formulaire.defenseurdesdroits.fr/) | Online referral form |

---

## Limitations

⚠️ **The skill does not carry out the audit**: a pre-existing RGAA 4.1.2 audit is **mandatory**.

⚠️ **The generated results depend on the quality of the data provided**: the skill validates formal consistency, not the accuracy of the audits.

⚠️ **For multi-year accessibility plans**: this skill only generates the statement. The multi-year accessibility plan is a separate document.

---

## Keywords

RGAA 4.1.2, digital accessibility, accessibility statement, article 47 loi 2005-102, WCAG, eco-design, sustainable IT, public sector, digital public service, accessibility manager.

---

## License

[MIT](LICENSE) — Institut du Numérique Responsable
