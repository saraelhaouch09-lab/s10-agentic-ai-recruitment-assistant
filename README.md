# Assistant de recrutement IA (n8n + Ollama)

Mini-projet Agentic AI _ Master TNPEIC, ENSET Mohammedia (2026-2027)
Sujet 02 : **AI Recruitment Assistant**

Prototype agentique qui analyse un **CV fictif** (PDF) par rapport à une offre d'emploi, calcule un score de
correspondance avec un outil, puis propose **5 questions d'entretien** personnalisées.
**Le système ne prend aucune décision de recrutement** : la décision appartient toujours au recruteur.

> Données fictives uniquement. N'utilisez pas de vrais CV ni de données personnelles réelles.

## Fonctionnement

```
Formulaire candidature -> Lire le PDF -> CV exploitable ? --true--> Agent Recrutement -> Verifier et preparer le rapport -> Afficher le resultat
                                                          \--false--> Afficher erreur CV
```

| Nœud | Rôle |
|---|---|
| Formulaire candidature | Formulaire n8n : CV (PDF), poste, compétences requises |
| Lire le PDF | Extraction du texte du CV |
| CV exploitable ? | Vérifie qu'un texte a été extrait, sinon branche d'erreur |
| Agent Recrutement | Agent IA : appelle l'outil de score puis rédige les questions |
| Modele Ollama | Modèle de langage local |
| calculer_score_competences | Outil : compare compétences du CV et compétences requises |
| Verifier et preparer le rapport | Contrôle du score par mots-clés et mise en forme du rapport |
| Afficher le resultat / Afficher erreur CV | Pages de fin du formulaire |

## Prérequis

- [n8n](https://n8n.io) (npm ou Docker)
- [Ollama](https://ollama.com) avec un modèle local, par exemple :

```bash
ollama pull llama3.2
```

## Installation

1. Démarrer Ollama (par défaut sur `http://localhost:11434`).
2. Démarrer n8n :

```bash
npx n8n
```

3. Dans n8n : **Workflows > Import from file** et choisir `workflow/recruitment_assistant.json`.
4. Ouvrir le nœud **Modele Ollama**, créer l'identifiant Ollama avec l'URL de base
   (`http://localhost:11434`, ou `http://host.docker.internal:11434` si n8n tourne dans Docker) et choisir votre modèle.
5. Cliquer sur **Execute workflow** (ou activer le workflow) et ouvrir l'URL du formulaire.

Le fichier JSON ne contient ni clé API ni identifiant sensible.

## Utilisation

Dans le formulaire :

- **CV** : un PDF contenant du texte (voir `test_data/`)
- **Poste** : `Développeur Web Junior`
- **Compétences requises** : `javascript, react, node.js, sql, git, api rest`

## Scénarios de test

| Scénario | Fichier | Résultat |
|---|---|---|
| Nominal | `test_data/CV_fictif_test.pdf` | Correspondance 100 %, aucune compétence manquante, 5 questions |
| Correspondance partielle | `test_data/CV_partiel_test.pdf` | Correspondance 50 %, manquantes : node.js, sql, api rest |
| Erreur | `test_data/CV_vide_test.pdf` | Message « CV illisible », l'agent n'est pas appelé |

Les captures d'écran sont dans `screenshots/` (workflow, appel d'outil, résultats, scénario d'erreur).

## Vérifier l'exécution de l'outil

Dans n8n, ouvrir le nœud **Agent Recrutement** > onglet **Output** > `intermediateSteps` : l'action
`calculer_score_competences` apparaît avec ses entrées `competences_cv` et `competences_requises`.

## Limites connues

- Correspondance par mots-clés littéraux (pas de gestion des synonymes).
- Le modèle local ne couvre pas toujours toutes les compétences manquantes dans ses questions.
- Exécution lente en local (près de 2 minutes selon la machine).
- Les PDF scannés (sans texte) ne sont pas pris en charge.

## Structure du dépôt

```
.
├── README.md
├── workflow/recruitment_assistant.json
├── docs/Rapport_S10_ProjetAgenticAI.pdf
├── screenshots/
└── test_data/
```

## Auteurs

Binôme : EL HAOUCH Sara et MESSAK Wiam - Master TNPEIC, ENSET Mohammedia
