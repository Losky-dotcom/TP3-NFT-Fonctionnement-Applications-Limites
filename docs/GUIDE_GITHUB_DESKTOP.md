# Guide de contribution - GitHub Desktop

Ce guide rappelle la procédure de travail à deux prévue pour le dépôt collectif.

## 1. Créer et cloner le dépôt

1. Sur https://github.com/new, créer `TP3-NFT-Fonctionnement-Applications-Limites`.
2. Choisir **Public** et cocher **Add a README file**.
3. Créer le dépôt.
4. Dans GitHub Desktop, choisir **Clone a repository from the Internet...**.
5. Dans l'onglet GitHub.com, sélectionner le dépôt, choisir un dossier local (par exemple `Documents/GitHub`) et cliquer sur **Clone**.
6. Depuis le site GitHub, aller dans les paramètres du dépôt, ouvrir la gestion des collaborateurs et inviter le compte GitHub de Cablan Christ David. Il doit accepter l'invitation.

## 2. Ajouter les documents

Copier les fichiers du dossier fourni dans le dossier local cloné. Ajouter la capture Rarible dans `images/` et remplacer le fichier placeholder/nommer le fichier selon le README. Dans GitHub Desktop, les fichiers nouvellement ajoutés apparaissent dans l'onglet **Changes**.

## 3. Enregistrer les modifications

1. Vérifier la liste des fichiers modifiés.
2. Dans **Summary**, écrire un message précis, par exemple `Add NFT report and ERC-721 case study`.
3. Cliquer sur **Commit to main** pour un premier dépôt initial, ou sur le nom de la branche de travail pour une contribution séparée.
4. Cliquer sur **Push origin** ou **Publish branch** pour envoyer les changements sur GitHub.

Un commit est un enregistrement identifiable d'un ensemble de changements. Préférer plusieurs commits cohérents à un seul commit vague.

## 4. Issues, branches et Pull Requests

Chaque membre doit avoir une Issue assignée qui décrit une tâche réelle. Exemples :

- **Issue 1 - Étudiant 1 :** documenter le fonctionnement des NFT, ERC-721 et l'étude de cas Rarible.
- **Issue 2 - Cablan Christ David :** documenter les applications, limites et risques des NFT.

Pour chaque tâche :

1. Dans GitHub Desktop, créer une branche (menu **Branch > New Branch**), par exemple `fonctionnement-erc721` ou `applications-limites`.
2. Faire les modifications dans les fichiers concernés.
3. Faire un commit avec un message explicite.
4. Cliquer sur **Publish branch**.
5. Sur GitHub, ouvrir **Compare & pull request** ou l'onglet **Pull requests**, puis créer la Pull Request vers `main`.
6. L'autre membre lit les changements et laisse un commentaire utile avant la fusion.
7. Fusionner la Pull Request après relecture et corrections.
8. Dans GitHub Desktop, cliquer sur **Fetch origin**, puis **Pull origin** si une mise à jour est proposée.

Chaque membre doit avoir une Issue, un commit et une Pull Request liés à sa propre contribution. Ne créez pas de contributions artificielles : chaque élément doit correspondre à du travail réellement effectué.

## 5. Bonnes pratiques

- Avant de commencer une tâche, cliquer sur **Fetch origin** et récupérer les changements de `main`.
- Ne pas travailler simultanément sur les mêmes passages sans se coordonner.
- Écrire des messages de commit compréhensibles.
- Relire le rapport après chaque fusion.
- Ne jamais publier de clé privée, phrase de récupération, mot de passe, jeton d'accès ou information personnelle sensible.
- Ne pas mettre le numéro Apogée dans un dépôt public ; le communiquer dans le courriel de remise selon les consignes du professeur.

## 6. Vérification finale

- [ ] Le dépôt collectif est distinct des dépôts individuels.
- [ ] Les deux membres sont collaborateurs et ont accepté l'invitation.
- [ ] Le README indique le sujet, les objectifs, les membres et leurs comptes GitHub.
- [ ] Chaque membre a une Issue assignée.
- [ ] Chaque membre a un commit réel.
- [ ] Chaque membre a une Pull Request relue par l'autre.
- [ ] Les Pull Requests sont fusionnées et chaque membre a récupéré la version à jour.
- [ ] Les liens, captures et références fonctionnent.
