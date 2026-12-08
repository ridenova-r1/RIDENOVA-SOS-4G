# RIDENOVA SOS 4G

> Licence : le firmware est soumis aux conditions du fichier [LICENCE.md](LICENCE.md). Usage personnel et non commercial ; toute vente soumise à l'accord préalable du fondateur.

Boîtier d'alerte de chute **autonome** pour moto, **avec sa propre carte SIM** et son propre GPS. Il n'a pas besoin du téléphone pour envoyer l'alerte. Projet open source de la gamme [RIDENOVA](https://ridenova-r1.com).

> ⚠️ **Électronique en cours de fabrication.** Aucun matériel n'est encore disponible. RIDENOVA SOS 4G n'est pas un dispositif de secours certifié et ne remplace ni les services d'urgence ni votre vigilance.

## Le matériel

- **Une carte électronique dédiée**, en cours de fabrication, dans laquelle on insère une **carte SIM 4G**.
- **Un petit GPS** intégré, qui capte la position de la moto.
- **Le bouton SOS** au guidon. Il permet aussi d'**annuler l'envoi** d'une alerte.
- **Le kit Bluetooth du casque ou le téléphone** (facultatif), pour entendre le message vocal et confirmer ou annuler l'alerte.

## Comment ça marche

Tout est **automatique** et **autonome** :

1. Le boîtier détecte la chute.
2. Un message vocal est diffusé dans le kit Bluetooth du casque ou sur le téléphone, pour confirmer ou annuler l'alerte. On peut aussi annuler avec le bouton au guidon.
3. Sans réponse, le boîtier envoie lui-même l'alerte par SMS avec la position GPS, grâce à sa carte SIM. Le téléphone n'est pas nécessaire.

## Localiser la moto

Grâce à son GPS et à sa carte SIM, le boîtier pourra aussi servir à **savoir où se trouve la moto**.

## Combien ça coûte à l'usage

Seulement le prix d'un **forfait 4G bon marché** pour la carte SIM.

## Différence avec SOS Connect

| | [SOS Connect](https://github.com/ridenova-r1/RIDENOVA-SOS) | SOS 4G |
| --- | --- | --- |
| Carte SIM dans le boîtier | Non, il utilise le téléphone | Oui |
| GPS | Celui du téléphone | Intégré au boîtier |
| Fonctionne sans téléphone | Non | Oui |
| Localiser la moto | Non | Oui |

## Urgence 114

Un envoi d'alerte au 114 est prévu, mais il ne fonctionne pas encore. La demande auprès du 114 est en attente de validation officielle. Tant qu'elle n'est pas validée, l'alerte est envoyée **uniquement aux proches enregistrés**. Le 114 est réservé aux personnes sourdes, sourdaveugles, malentendantes ou aphasiques.

## Avancement

| Élément | État |
| --- | --- |
| Carte électronique avec carte SIM et GPS | En cours de fabrication |
| Firmware | À venir dans ce dépôt |
| Fichiers du boîtier | À venir dans ce dépôt |
| SMS au 114 | Demande en attente de validation |

## Voir aussi

- [RIDENOVA SOS Connect](https://github.com/ridenova-r1/RIDENOVA-SOS) : la version sans carte SIM, qui utilise le téléphone.
- [RIDENOVA R1](https://github.com/ridenova-r1/RIDENOVA-R1) : le tableau de bord moto connecté.
- Site du projet : [ridenova-r1.com](https://ridenova-r1.com)

## Contribuer

Les idées sur le module 4G, l'antenne, l'alimentation ou le boîtier sont les bienvenues dans les *Issues* de ce dépôt.
