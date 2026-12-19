# Sources et références documentaires

Cette bibliographie sert de point de départ. Les étudiants doivent ouvrir les références, vérifier les passages utilisés et ajouter la date de consultation dans la version finale. Les liens ci-dessous ne remplacent pas la vérification des données propres au NFT.

## 1. Références techniques principales

1. **Ethereum Improvement Proposals - EIP-721: Non-Fungible Token Standard.** Spécification de référence pour l'interface ERC-721, les fonctions de gestion, de transfert et l'extension de métadonnées.  
   https://eips.ethereum.org/EIPS/eip-721

2. **Ethereum.org - ERC-721 token standard.** Présentation pédagogique du standard et de son usage dans l'écosystème Ethereum.  
   https://ethereum.org/en/developers/docs/standards/tokens/erc-721/

3. **Ethereum.org - Smart contracts.** Introduction aux contrats intelligents et à leur exécution sur Ethereum.  
   https://ethereum.org/en/developers/docs/smart-contracts/

4. **Ethereum Improvement Proposals - EIP-2981: NFT Royalty Standard.** Spécification séparée qui décrit un mécanisme standardisé de signalement d'informations de royalties ; elle ne doit pas être confondue avec le noyau ERC-721.  
   https://eips.ethereum.org/EIPS/eip-2981

5. **IPFS Documentation.** Documentation générale sur le système de fichiers adressé par contenu, utile pour comprendre une option d'hébergement de fichiers et de métadonnées NFT.  
   https://docs.ipfs.tech/

## 2. Sources propres à l'étude de cas

6. **Rarible - NFT « Fintech logo ».** Page du NFT communiquée par l'étudiant. À utiliser pour relever les informations affichées par l'interface et non comme preuve unique de toutes les données on-chain.  
   https://og.rarible.com/token/0xc9154424b823b10579895ccbe442d41b9abd96ed:92227575672227967683947200544611470348082402821465327862010781958902296608769

7. **Etherscan - adresse du contrat.** Explorateur à utiliser pour contrôler le contrat, le réseau, les événements, les transactions et les informations lisibles disponibles. Vérifier que la page correspond bien au réseau Ethereum attendu.  
   https://etherscan.io/address/0xc9154424b823b10579895ccbe442d41b9abd96ed

## 3. Vérifications à consigner dans le rapport

Pour chaque information factuelle tirée du NFT, conserver la preuve et noter la date de consultation :

- réseau exact et adresse du contrat ;
- Token ID et propriétaire indiqué au moment de la consultation ;
- transaction de création (mint) et hash, si identifiable ;
- URI renvoyée par `tokenURI`, si cette fonction est disponible ;
- emplacement et disponibilité des métadonnées et du média ;
- règles de royalties réellement utilisées par le contrat ou la plateforme ;
- distinction entre prix de vente affiché, vente réalisée et paiement effectivement reçu.

## 4. Règles de citation et d'utilisation

- Citer la spécification EIP-721 pour les fonctions et les règles propres au standard.
- Citer EIP-2981 uniquement pour expliquer le mécanisme de signalement des royalties.
- Ne pas présenter une description marketing d'une plateforme comme une garantie technique ou juridique.
- Indiquer les outils utilisés, y compris l'assistant d'IA le cas échéant, et décrire brièvement son rôle.
- Ne jamais ajouter au dépôt une phrase de récupération, clé privée, mot de passe, jeton d'accès ou autre secret.
