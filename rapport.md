# NFT : fonctionnement, applications et limites

**Travail pratique collectif - TP3 : GitHub et projets blockchain**  
**Master FinTech / Blockchain**  
**Membres :** [Nom et prénom - @Losky-dotcom] ; Cablan Christ David [@compte à compléter]

## Résumé

Un jeton non fongible (NFT, *Non-Fungible Token*) est un actif numérique représenté par un jeton dont l'identifiant permet de le distinguer des autres jetons d'un même contrat. Sur Ethereum, le standard ERC-721 définit une interface pour créer, identifier, consulter et transférer des jetons non fongibles. Le NFT peut représenter ou référencer un contenu numérique, mais le fichier associé et les droits d'auteur ne sont pas automatiquement transférés avec le jeton.

Ce rapport présente les notions de base, le rôle des contrats intelligents, le standard ERC-721, plusieurs applications et les principales limites des NFT. Une étude de cas est consacrée au NFT **Fintech logo**, créé via Rarible et présenté comme un NFT Ethereum ERC-721.

## 1. Introduction et problématique

Les blockchains permettent d'enregistrer des opérations dans un registre partagé, vérifiable et difficile à modifier rétroactivement. Les NFT utilisent cette infrastructure pour attribuer un identifiant distinct à un jeton et suivre les opérations prévues par son contrat intelligent.

**Problématique :** comment les NFT fonctionnent-ils sur une blockchain, quelles sont leurs principales applications et quelles limites techniques, économiques, juridiques et pratiques faut-il prendre en compte ?

Les objectifs sont de définir les NFT, d'expliquer le rôle d'ERC-721, de présenter leur cycle de vie, puis d'évaluer leurs usages et leurs risques à partir d'un exemple pratique.

## 2. Définition et caractéristiques d'un NFT

Un NFT est un jeton numérique non fongible. « Non fongible » signifie qu'un jeton n'est pas interchangeable à l'identique avec n'importe quel autre jeton : son identifiant et les informations qui lui sont associées le distinguent.

À la différence d'une unité de cryptomonnaie telle qu'un ether, où une unité est généralement interchangeable avec une autre unité du même actif, un NFT possède une identité propre dans le cadre de son contrat.

Quelques notions à distinguer :

- **Identifiant du jeton (Token ID) :** numéro qui identifie un NFT dans le cadre d'un contrat donné. Le Token ID seul n'est donc pas toujours suffisant ; il faut aussi connaître l'adresse du contrat et le réseau.
- **Adresse du contrat :** adresse du programme intelligent qui gère les jetons et leurs règles.
- **Propriétaire du jeton :** adresse que le contrat reconnaît comme détenteur actuel du NFT, selon ses règles.
- **Métadonnées :** informations descriptives, par exemple le nom, la description, les attributs et une URI vers un média.
- **Actif numérique associé :** image, vidéo, fichier ou autre contenu référencé par les métadonnées. Ce contenu n'est pas nécessairement stocké directement sur la blockchain.

**Attention :** détenir un NFT ne signifie pas automatiquement détenir les droits d'auteur, le droit de reproduction ou une licence commerciale sur l'œuvre associée. Ces droits dépendent des conditions applicables et des accords conclus avec l'auteur ou le titulaire des droits.

## 3. Comment fonctionne un NFT ?

Le cycle général peut être résumé en cinq étapes :

1. **Préparer le contenu :** le créateur choisit un actif numérique et les informations qui le décrivent.
2. **Préparer les métadonnées :** le nom, la description, les attributs et une référence vers le fichier peuvent être regroupés dans un document de métadonnées.
3. **Créer ou minter le jeton :** une transaction appelle le contrat intelligent qui crée le jeton et l'associe à une adresse, selon les règles du contrat.
4. **Enregistrer la transaction :** le réseau traite la transaction et l'état du contrat est mis à jour après validation.
5. **Consulter ou transférer le NFT :** un portefeuille, un explorateur ou une place de marché peut lire les informations publiques et, si les conditions sont réunies, initier un transfert.

### Rôle du contrat intelligent

Un contrat intelligent est un programme déployé sur la blockchain. Pour un NFT ERC-721, il applique les règles prévues par le standard et par son propre code : gestion des identifiants, consultation du propriétaire, autorisations et transferts. Une place de marché comme Rarible fournit une interface pour interagir avec des contrats ; elle ne remplace pas le réseau Ethereum.

### Où se trouve l'image ?

Il faut distinguer le jeton et le fichier auquel il fait référence. Le contrat peut exposer une fonction qui renvoie une URI de métadonnées ; celles-ci peuvent ensuite référencer un fichier hébergé ailleurs. Selon le projet, les données peuvent être hébergées sur un serveur classique, sur un système distribué comme IPFS, ou directement sur la blockchain. Il faut examiner l'URI réelle du NFT avant de conclure où son image et ses métadonnées sont stockées.

## 4. Le standard ERC-721 sur Ethereum

ERC-721 est un standard d'interface pour les jetons non fongibles sur Ethereum. Il facilite l'interopérabilité : les portefeuilles et applications qui prennent en charge le standard peuvent utiliser un ensemble commun de fonctions.

Parmi les fonctions importantes de l'interface :

| Fonction | Rôle général |
|---|---|
| `balanceOf(owner)` | Indique le nombre de NFT détenus par une adresse dans ce contrat. |
| `ownerOf(tokenId)` | Renvoie l'adresse propriétaire du Token ID demandé. |
| `transferFrom(from, to, tokenId)` | Transfère un jeton si l'appelant est autorisé. |
| `safeTransferFrom(...)` | Variante de transfert qui ajoute des vérifications de réception pour les contrats destinataires. |
| `approve(to, tokenId)` | Autorise une adresse à gérer un jeton précis. |
| `setApprovalForAll(operator, approved)` | Autorise ou révoque un opérateur pour l'ensemble des NFT du détenteur dans le contrat. |
| `tokenURI(tokenId)` | Extension de métadonnées : renvoie l'URI associée au jeton lorsque cette extension est implémentée. |

`tokenURI` appartient à l'extension de métadonnées ERC-721 et non au noyau minimal de l'interface. De même, les détails d'implémentation peuvent varier d'un contrat à l'autre.

Le standard définit une interface : il ne garantit pas à lui seul la qualité de l'image, la disponibilité permanente des fichiers, l'authenticité de l'auteur, la valeur marchande ou les droits juridiques associés.

## 5. Applications des NFT

Les NFT peuvent être utilisés dans plusieurs domaines, à condition que le jeton apporte une fonction utile et que les règles de l'application soient claires.

- **Art et objets de collection numériques :** associer un identifiant à une œuvre ou à une édition numérique et rendre certaines opérations consultables.
- **Jeux vidéo :** représenter des objets, équipements ou éléments de collection utilisables dans un environnement de jeu. Leur utilité dépend toutefois de l'intégration par l'éditeur.
- **Billetterie et accès :** représenter un billet ou un droit d'accès, avec des règles de validation et de transfert définies par l'organisateur.
- **Certificats et attestations :** enregistrer une preuve ou une référence vérifiable, sous réserve de protéger les données personnelles et de reconnaître l'autorité de l'émetteur.
- **Actifs et finance :** représenter certains droits ou actifs spécifiques, si la structure juridique et les mécanismes de garde sont adaptés.

Un NFT n'est pas automatiquement utile parce qu'il est inscrit sur une blockchain : l'intérêt dépend du problème résolu, de l'adoption, de la sécurité et des règles de gouvernance.

## 6. Limites et risques

### 6.1 Limites techniques

Les frais et les délais de transaction peuvent varier selon l'activité du réseau et les conditions de marché. Les contrats intelligents peuvent contenir des erreurs ou des vulnérabilités. Enfin, si les métadonnées ou les médias dépendent d'un hébergement externe, un lien peut devenir inaccessible ou le contenu peut être modifié selon le mode d'hébergement.

### 6.2 Limites économiques

Le prix d'un NFT peut être très volatil. La rareté affichée ne garantit pas une demande réelle ni une valeur durable. La liquidité peut être faible : un détenteur ne trouvera pas nécessairement un acheteur au prix souhaité. Les frais de réseau et de plateforme peuvent également réduire le montant net reçu.

### 6.3 Limites juridiques

Le transfert du jeton ne transfère pas automatiquement les droits de propriété intellectuelle sur le contenu. Les licences, les droits concédés, les conditions de vente et les règles applicables doivent être examinés séparément. Les responsabilités en cas de copie, d'usurpation ou de vente non autorisée peuvent être complexes.

### 6.4 Limites environnementales

L'impact environnemental dépend notamment du réseau et de son mécanisme de consensus. Il ne faut pas attribuer à tous les réseaux la même consommation énergétique. Pour analyser un cas précis, il faut identifier le réseau concerné et son fonctionnement au moment étudié.

### 6.5 Limites d'usage et de sécurité

Les utilisateurs peuvent être exposés à des faux sites, des liens malveillants, des signatures de transactions dangereuses, des copies d'œuvres ou des erreurs de manipulation. L'utilisateur doit vérifier le réseau, l'adresse du contrat, les autorisations demandées et la fiabilité de l'application avant de signer une transaction.

## 7. Étude de cas : « Fintech logo » sur Rarible

### 7.1 Présentation

Le groupe prend comme exemple le NFT nommé **Fintech logo**, créé et consulté via Rarible. La capture fournie indique « Rarible x Ethereum ERC-721 ». Elle présente également une indication de royalties de 10 % et un prix affiché de 1 ETH au moment de la capture.

| Élément | Donnée du cas |
|---|---|
| Nom affiché | Fintech logo |
| Plateforme | Rarible |
| Réseau indiqué | Ethereum |
| Standard indiqué | ERC-721 |
| Adresse du contrat | `0xc9154424b823b10579895ccbe442d41b9abd96ed` |
| Token ID | `92227575672227967683947200544611470348082402821465327862010781958902296608769` |
| Royalties affichées sur la capture | 10 % |
| Prix affiché sur la capture | 1 ETH |

**Accès au NFT :** [ouvrir la page Rarible](https://og.rarible.com/token/0xc9154424b823b10579895ccbe442d41b9abd96ed:92227575672227967683947200544611470348082402821465327862010781958902296608769).  
**Explorateur :** [ouvrir l'adresse du contrat sur Etherscan](https://etherscan.io/address/0xc9154424b823b10579895ccbe442d41b9abd96ed).

### 7.2 Interprétation des données

L'adresse du contrat identifie le contrat concerné et le Token ID identifie un jeton au sein de ce contrat. Pour identifier un NFT sans ambiguïté, il convient donc de conserver ensemble le réseau, l'adresse du contrat et le Token ID.

Le prix de 1 ETH est une information de mise en vente visible sur la capture : il ne prouve pas que le NFT a été vendu à ce prix. De même, la mention de royalties de 10 % indique un paramètre ou une information affichée par la plateforme ; elle ne prouve pas que chaque revente sur toutes les places de marché donnera lieu à un paiement automatique de 10 %. Le standard ERC-721 de base ne garantit pas, à lui seul, le versement de royalties.

### 7.3 Ce que l'expérience permet d'observer

Cette expérience permet de relier les notions théoriques à une interface réelle : nom du NFT, réseau indiqué, standard, adresse du contrat, identifiant du jeton, informations de vente et royalties affichées. Elle permet aussi d'illustrer la différence entre une place de marché (interface d'utilisation) et le contrat intelligent (règles de gestion du jeton sur la blockchain).

### 7.4 Vérifications à effectuer avant la remise

Les éléments ci-dessous ne sont pas déduits de la seule capture. Le groupe doit les vérifier et compléter le rapport avec les résultats effectivement observés :

1. Ouvrir le contrat sur l'explorateur et vérifier le réseau et l'adresse.
2. Rechercher le Token ID dans les fonctions de lecture ou les événements du contrat et vérifier le propriétaire actuel.
3. Vérifier si `tokenURI` est disponible et relever l'URI renvoyée.
4. Examiner les métadonnées et identifier l'emplacement du média (serveur, IPFS, stockage on-chain ou autre).
5. Identifier, si possible, la transaction de minting et conserver son hash comme preuve.
6. Vérifier comment les royalties sont décrites et si leur exécution dépend de la place de marché ou d'une extension spécifique.
7. Préciser si le groupe a uniquement utilisé l'interface Rarible ou s'il a aussi écrit/déployé du code de contrat. Ne pas présenter une création via interface comme un déploiement personnel si ce n'est pas le cas.

## 8. Méthode de travail collaboratif avec GitHub

Le dépôt collectif regroupe les documents communs. Les contributions doivent rester identifiables :

- une Issue décrit une tâche précise et est attribuée à son responsable ;
- une branche isole le travail en cours ;
- un commit enregistre un ensemble cohérent de modifications ;
- une Pull Request propose l'intégration de la branche et permet la relecture par l'autre membre ;
- après fusion, chaque membre récupère la version à jour de la branche principale.

Répartition proposée :

- **Étudiant 1 (@Losky-dotcom) :** définition, fonctionnement, ERC-721 et étude de cas Rarible ;
- **Cablan Christ David :** applications, limites, risques et recherche de références ;
- **les deux membres :** relecture, vérification des faits, introduction finale et conclusion.

Cette répartition doit être reflétée dans les Issues et les Pull Requests réelles. Le README du dépôt doit préciser les noms et comptes exacts des deux membres.

## 9. Conclusion

Les NFT permettent d'identifier et de gérer des jetons non fongibles au moyen de contrats intelligents. Le standard ERC-721 définit une interface commune pour les opérations principales, mais ne garantit ni la permanence du média, ni la valeur économique du jeton, ni les droits d'auteur, ni le paiement automatique de royalties.

L'étude de « Fintech logo » sur Rarible illustre l'intérêt d'une expérimentation pratique pour comprendre la relation entre une plateforme, un contrat, un identifiant de jeton et un contenu numérique. Elle montre également l'importance de vérifier les données directement sur la blockchain et de distinguer les informations affichées par une place de marché des garanties réellement apportées par le contrat.

## Références

Les références à utiliser et à consulter sont répertoriées dans [`docs/sources.md`](docs/sources.md). La référence technique centrale est la spécification EIP-721. Les observations spécifiques au NFT doivent être vérifiées à partir de sa page Rarible et de l'explorateur du réseau.

---

**À compléter avant remise :** noms complets, comptes GitHub, capture du NFT dans `images/`, preuves de vérification sur l'explorateur, URI de métadonnées si disponible, hash de transaction si identifié et détails réels des contributions de chaque membre.
