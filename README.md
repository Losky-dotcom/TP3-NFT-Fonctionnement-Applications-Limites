# NFT : fonctionnement, applications et limites

**TP3 - GitHub et projets blockchain | Master FinTech / Blockchain**

## Membres du groupe

- **Étudiant 1 : Pierre Shilosky — compte GitHub : [@Losky-dotcom](https://github.com/Losky-dotcom)
- **Étudiant 2 :** Cablan Christ David — compte GitHub : https://github.com/cablanChristDavid

> Avant la remise, compléter les noms officiels, les comptes GitHub et les numéros Apogée (uniquement dans le courriel de remise, pas nécessairement dans le dépôt public).

## Problématique

Comment les NFT fonctionnent-ils sur une blockchain, quelles sont leurs principales applications et quelles limites techniques, économiques, juridiques et pratiques faut-il prendre en compte ?

## Objectifs

- Définir un NFT et le distinguer d'un actif fongible.
- Expliquer le rôle d'un contrat intelligent et du standard ERC-721 sur Ethereum.
- Présenter les étapes générales de création, de consultation et de transfert d'un NFT.
- Étudier quelques domaines d'application et les limites associées.
- Analyser un exemple pratique : le NFT **Fintech logo** créé sur Rarible.
- Documenter le travail à deux avec GitHub, les Issues, les commits et les Pull Requests.

## Étude de cas : Fintech logo

| Élément | Information communiquée pour le projet |
|---|---|
| Nom affiché | Fintech logo |
| Plateforme de création / consultation | Rarible |
| Réseau indiqué sur la capture | Ethereum |
| Standard indiqué sur la capture | ERC-721 |
| Adresse du contrat | `0xc9154424b823b10579895ccbe442d41b9abd96ed` |
| Token ID | `92227575672227967683947200544611470348082402821465327862010781958902296608769` |
| Royalties visibles sur la capture | 10 % |
| Prix visible sur la capture | 1 ETH (prix affiché au moment de la capture, pas une preuve de vente) |

**Liens :** [Voir le NFT sur Rarible](https://og.rarible.com/token/0xc9154424b823b10579895ccbe442d41b9abd96ed:92227575672227967683947200544611470348082402821465327862010781958902296608769) · [Ouvrir le contrat sur Etherscan](https://etherscan.io/address/0xc9154424b823b10579895ccbe442d41b9abd96ed)

> Important : le fait d'avoir créé un NFT via Rarible ne signifie pas nécessairement que le groupe a écrit ou déployé lui-même le contrat intelligent. Le rapport décrit la création/minting via la plateforme et le standard affiché. Le déploiement du contrat, l'historique on-chain, l'URI des métadonnées et le paiement effectif des royalties doivent être vérifiés séparément avant toute affirmation.

## Organisation du dépôt

```text
.
├── README.md
├── rapport.md
├── Rapport_TP3_NFT.docx
├── Rapport_TP3_NFT.pdf
├── docs/
│   ├── GUIDE_GITHUB_DESKTOP.md
│   └── sources.md
└── images/
    └── AJOUTER_ICI_capture-rarible.png
```

- `rapport.md` : version Markdown de l'étude, consultable directement sur GitHub.
- `Rapport_TP3_NFT.docx` : version modifiable du rapport.
- `Rapport_TP3_NFT.pdf` : version de lecture et de remise.
- `docs/GUIDE_GITHUB_DESKTOP.md` : rappel des manipulations de collaboration.
- `docs/sources.md` : références documentaires et points de vérification.
- `images/` : ajouter une capture Rarible et, si possible, un schéma réalisé par le groupe.

## Répartition proposée

- **Étudiant 1 (@Losky-dotcom) :** notions de base, fonctionnement technique, ERC-721 et étude de cas Rarible.
- **Cablan Christ David :** applications, limites, risques et références complémentaires.
- **Travail commun :** introduction définitive, relecture, harmonisation, conclusion et vérification des sources.

Cette répartition est une proposition : ajustez-la si les contributions réelles sont différentes et faites apparaître celles-ci dans les Issues et Pull Requests.

## Résultat attendu

Une étude documentaire et pratique, compréhensible et sourcée, qui explique le fonctionnement général des NFT et analyse un exemple réel de NFT associé à ERC-721 sur Ethereum.

## Outils utilisés

- GitHub et GitHub Desktop pour le versionnement et la collaboration.
- Rarible pour la création et la consultation du NFT présenté en étude de cas.
- Ethereum / standard ERC-721 comme contexte technique.
- Éditeur de texte ou traitement de texte pour la rédaction.
- Assistant d'IA, le cas échéant : indiquer précisément son usage (plan, reformulation, vérification de clarté, etc.) et relire/valider les informations avant remise.

## Sources principales

Voir [`docs/sources.md`](docs/sources.md). La spécification ERC-721 est la référence technique centrale. Les informations spécifiques au NFT doivent être contrôlées sur Rarible et sur un explorateur blockchain avant la version finale.

---

**Version de travail :** compléter les identités des membres, ajouter les captures, vérifier les informations on-chain et personnaliser le rapport avec les résultats réellement observés.
