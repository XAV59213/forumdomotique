---
title: "Commande intelligente de volet roulant ?"
description: "Commande intelligente de volet roulant ? Réponse de XAV59213 du 2 décembre 2026, avec un exemple d’automatisation Home Assistant qui ferme les volets 30 minutes après le coucher du soleil."
image: /assets/images/vignettes-themes/home-assistant.jpg

date: 2026-12-02
seo:
  title: "Commande intelligente de volet roulant (sujet 4105) | XAV59213"
cover_alt: "Vignette de rubrique Home Assistant — XAV59213, Forum Domotique"
---
<p class="forum-cta"><a href="https://forumdomotique.com/forums/topic/4105-commande-intelligente-de-volet-roulant/">Lire et commenter sur Forum Domotique</a></p>

# Commande intelligente de volet roulant ?

- **Catégorie :** [Café Domotique](https://forumdomotique.com/forums/85-caf%C3%A9-domotique/)
- **Sujet :** https://forumdomotique.com/forums/topic/4105-commande-intelligente-de-volet-roulant/
- **Auteur du premier message du sujet :** un autre membre (XAV59213 a répondu dans ce sujet)
- **Messages de XAV59213 archivés dans cette page :** 1
- **Message archivé de XAV59213 :** 2 décembre 2026 à 19:07 (Europe/Paris)

---

## Question d’origine (résumé)

Un autre membre, domi59, a ouvert ce sujet pour remplacer un module de volet roulant et piloter l’ouverture et la fermeture de façon plus moderne, y compris selon le soleil. Ce message répond à une question de suivi de domi59 : il souhaite que les volets s’actionnent aussi pendant une absence prolongée, en tenant compte des heures de lever et de coucher du soleil.

---

## Message 1 — 2 décembre 2026 à 19:07 (Europe/Paris)

- **Identifiant :** `5613`
- **Lien :** https://forumdomotique.com/forums/topic/4105-commande-intelligente-de-volet-roulant/#findComment-5613

Bonjour domi59,

Tu as raison : la plupart des capteurs de luminosité vendus sont des capteurs de présence et de luminosité, pensés d’abord pour l’éclairage. Pour piloter des volets au rythme du soleil, on peut d’ailleurs s’en passer. Home Assistant calcule chaque jour les heures de lever et de coucher du soleil pour ta ville, et l’automatisation fonctionne aussi bien quand tu es là qu’en ton absence, même pendant plusieurs semaines.

Pour exemple, voici celle que j’utilise chez moi : elle ferme tous les volets 30 minutes après le coucher du soleil. Il suffit de la coller dans Home Assistant (Automatisations, nouvelle automatisation, puis « Modifier en YAML ») et de remplacer les noms de volets par les tiens :

```yaml
alias: Fermeture des volets (soleil + 30 min)
description: Ferme les volets 30 minutes après le coucher du soleil
triggers:
  - trigger: sun
    event: sunset
    offset: "00:30:00"
conditions: []
actions:
  - action: cover.close_cover
    target:
      entity_id:
        - cover.volet_cuisine
        - cover.volet_salon
        - cover.volet_chambre
mode: single
```

Pour l’ouverture, même principe avec `event: sunrise`.

Avant d’aller plus loin, j’ai besoin de deux précisions pour bien te conseiller :

1. Sur quel module de volet roulant pars-tu (marque et modèle, Zigbee, Wi-Fi ou autre) ? Ou bien tu n’as pas encore choisi ?
2. As-tu l’intention d’utiliser Home Assistant, ou plutôt une autre box ou l’application du fabricant ?

Au plaisir,
— XAV59213

---
