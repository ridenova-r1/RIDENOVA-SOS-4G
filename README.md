# RIDENOVA SOS 4G

> Licence : le firmware est soumis aux conditions du fichier [LICENCE.md](LICENCE.md). Usage personnel et non commercial ; toute vente soumise à l'accord préalable du fondateur.

Boîtier d'alerte de chute **autonome** pour moto, **avec sa propre carte SIM** et son propre GPS. Il n'a pas besoin du téléphone pour envoyer l'alerte. Projet open source de la gamme [RIDENOVA](https://ridenova-r1.com).

> ⚠️ **Prototype en phase de conception et de simulation.** Le montage électronique et les essais avec SIM restent à réaliser. RIDENOVA SOS 4G n'est pas un dispositif de secours certifié et ne remplace ni les services d'urgence ni votre vigilance.

## Matériel prévu

- Carte Waveshare ESP32-S3 A7670E 4G V2, SIM et GNSS.
- Un capteur inertiel ICM-42688-P, un buzzer, trois LED et un bouton SOS déporté.
- Batterie 18650 de secours et alimentation moto protégée.
- Boîtier sous la selle, enveloppe provisoire **130 × 70 × 30 mm**, avec accès latéral SIM. Les STL d’essai comprennent le fond, le couvercle et la trappe.

## Fonctionnement simulé

Le banc logiciel vérifie la préalerte de 30 secondes, l’annulation, la coupure de contact et la surveillance de 10 minutes, le maintien pendant l’alerte, la fraîcheur GNSS et la reprise après une perte réseau. Le modem de ce banc est fictif. Le transport SMS, l’appel et l’intégration matérielle restent à développer.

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

L’envoi au 114 demeure verrouillé. Le banc 4G actuel utilise un modem simulé.

## Avancement

| Élément | État |
| --- | --- |
| Carte électronique avec carte SIM et GPS | Architecture retenue, montage à faire |
| Firmware autonome | Banc de simulation validé, pilote modem à développer |
| Fichiers du boîtier | STL REV1 d’essai prêts, ajustement physique à vérifier |
| SMS au 114 | Demande en attente de validation |

## Voir aussi

- [RIDENOVA SOS Connect](https://github.com/ridenova-r1/RIDENOVA-SOS) : la version sans carte SIM, qui utilise le téléphone.
- [RIDENOVA R1](https://github.com/ridenova-r1/RIDENOVA-R1) : le tableau de bord moto connecté.
- Site du projet : [ridenova-r1.com](https://ridenova-r1.com)

## Contribuer

Les idées sur le module 4G, l'antenne, l'alimentation ou le boîtier sont les bienvenues dans les *Issues* de ce dépôt.

<!-- Provenance du projet : RIDENOVA R1 · Philippe Rancillac · SOS PRO 4G REV 1.0 -->
