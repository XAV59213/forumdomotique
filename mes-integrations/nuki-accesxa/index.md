---
title: "Nuki Accès XA : l’intégration Home Assistant (HACS) pour gérer les accès de votre Nuki"
short_title: "Nuki Accès XA"
description: "Nuki Accès XA : intégration HACS qui crée et supprime les codes du Keypad Nuki (séjours, profils, famille) dans Home Assistant via l’API Nuki Web."
image: /mes-integrations/nuki-accesxa/images/couverture-nuki-accesxa.jpg
cover_alt: "Couverture : Nuki Accès XA, l’intégration HACS qui gère les accès de votre Nuki dans Home Assistant"
date: 2026-12-06
last_modified_at: 2026-12-09
github_repo: nuki_accesxa
depot: nuki_accesxa
permalink: /mes-integrations/nuki-accesxa/
tags:
  - domotique
  - home-assistant
  - hacs
  - nuki
  - serrure-connectee
  - location
seo:
  title: "Nuki Accès XA : intégration HACS pour les codes Keypad Nuki | XAV59213"
faq_inline: true
faq:
  - q: "Faut-il un Bridge Nuki ?"
    a: "Non avec un Smart Lock Pro, qui intègre le Wi-Fi : l’API Nuki Web fonctionne sans Bridge. Il en faut un pour un modèle plus ancien, sans Wi-Fi."
  - q: "Mes codes existants sont-ils modifiés ou supprimés ?"
    a: "Non. Seuls les codes Keypad dont le nom commence par `NA-` (préfixe configurable) sont gérés par l’intégration. Les autres sont affichés dans l’onglet Autorisations, mais jamais modifiés ni supprimés, sauf si vous activez l’option de gestion des autorisations existantes et confirmez chaque action."
  - q: "Combien de codes le Keypad peut-il contenir ?"
    a: "Le Keypad accepte 200 codes. L’intégration s’arrête à 190 pour garder une marge, et une réparation signale que la limite approche dès 180 codes sur la serrure."
  - q: "Peut-on ouvrir la porte depuis Home Assistant avec cette intégration ?"
    a: "Seulement si vous activez l’entité `lock` (ou le service `lock_action`) avec un jeton d’API qui a la portée `smartlock.action`. C’est désactivé par défaut : l’entité `lock` est facultative."
  - q: "Pourquoi un code créé n’apparaît-il pas tout de suite sur le Keypad ?"
    a: "L’API Nuki est asynchrone : un code créé devient visible environ 15 à 20 secondes plus tard. L’intégration attend et évite les doublons."
  - q: "L’intégration fonctionne-t-elle sans connexion Internet ?"
    a: "Non. Elle dépend de l’API Nuki Web (connectivité cloud) : il faut un compte Nuki Web et un jeton d’API."
cas_usage:
  - titre: "Louer un logement"
    texte: "Chaque séjour réservé dans un calendrier Home Assistant (Airbnb, Booking, Google Agenda, CalDAV…) ou dans une adresse iCal produit un code Keypad à 6 chiffres. Il est créé quelques jours avant l’arrivée (2 jours par défaut), valable de l’arrivée au départ (16 h et 10 h par défaut, avec 30 minutes de marge), puis supprimé."
  - titre: "Gérer les accès d’une maison principale"
    texte: "Sans réservation, des profils donnent à chacun un code limité à une plage horaire. Le README cite par exemple le ménage le mardi et le vendredi de 9 h à 12 h, ou une infirmière tous les jours de 7 h à 8 h. Chaque passage est notifié et inscrit à l’historique, et un interrupteur suspend un profil pendant les vacances sans perdre son code."
  - titre: "Programmer le code du ménage entre deux séjours"
    texte: "Le profil Ménage est programmé automatiquement du départ (avec un délai) jusqu’à l’arrivée suivante, avec une heure de fin au plus tard et une durée maximale."
---
{% assign nuki_version = site.data.integrations | where: "repo", "nuki_accesxa" | map: "version" | first %}

<p class="ha-kicker">Mes intégrations · HACS · Home Assistant · Nuki</p>

# Nuki Accès XA : l’intégration Home Assistant (HACS) pour gérer les accès de votre Nuki

<figure class="ha-figure">
  <picture>
    <source type="image/webp" srcset="images/couverture-nuki-accesxa.webp 1200w, images/couverture-nuki-accesxa@2x.webp 2400w" sizes="(min-width: 900px) 860px, 100vw">
    <img src="images/couverture-nuki-accesxa.jpg" srcset="images/couverture-nuki-accesxa.jpg 1200w, images/couverture-nuki-accesxa@2x.jpg 2400w" sizes="(min-width: 900px) 860px, 100vw" alt="Couverture : Nuki Accès XA, l’intégration HACS qui gère les accès de votre Nuki dans Home Assistant" width="1200" height="630" loading="eager" decoding="async">
  </picture>
  <figcaption>Nuki Accès XA, une intégration Home Assistant à installer avec HACS. <span class="credit">Visuel : XAV59213. Logos : Nuki, Home Assistant, HACS.</span></figcaption>
</figure>

Créer un code pour un voyageur, le supprimer au départ, savoir qui est passé et quand, ne jamais atteindre la limite des 200 codes du Keypad… Tout cela, l’application Nuki ne le fait pas toute seule, et Home Assistant non plus quand la serrure est branchée en Matter.

**Nuki Accès XA** est une nouvelle intégration que Xavier (XAV59213) publie sur GitHub. Elle s’installe avec HACS et pilote les **codes du Keypad Nuki** grâce à l’**API Nuki Web**, pour une **résidence principale** comme pour des **logements en location**.

<div class="ha-callout info">
<p><strong>En bref (état au 6 décembre 2026) :</strong></p>
<ul>
<li><strong>Nom :</strong> Nuki Accès XA, domaine <code>nuki_accesxa</code>, dépôt <a href="https://github.com/XAV59213/nuki_accesxa">XAV59213/nuki_accesxa</a>.</li>
<li><strong>Dernière version publiée :</strong> <a href="https://github.com/XAV59213/nuki_accesxa/releases/tag/v0.13.1">0.13.1</a> (6 décembre 2026, 18 h 57, heure de Paris), licence MIT, Home Assistant <strong>2026.8.0 ou plus récent</strong>.</li>
<li><strong>Matériel prévu :</strong> Nuki Smart Lock Pro (5<sup>e</sup> génération) avec un Keypad 2 NFC. Les autres serrures et l’Opener du compte sont pris en charge, d’après la documentation du dépôt.</li>
<li><strong>Installation :</strong> comme <strong>dépôt personnalisé</strong> dans HACS (elle n’est pas encore dans la liste par défaut).</li>
<li><strong>État :</strong> « quasiment terminée », et ouverte aux contributions.</li>
</ul>
</div>

## Pourquoi cette intégration existe

<div class="ha-avis" markdown="1">
### 💬 Le mot de Xavier

« Pourquoi je l’ai créée : pour compléter en totalité l’intégration. J’ai fait beaucoup de recherches et je n’ai trouvé aucune intégration complète, donc voilà le résultat après 2 semaines non-stop de code. L’intégration est quasiment terminée. N’hésitez pas à créer une issue, ou pour les codeurs une PR, si vous voulez participer à l’amélioration. »
</div>

Pour l’instant, Xavier ne loue pas encore, mais bientôt : c’est pour cela qu’il a mis ce système en place.

Pour comprendre le « pourquoi », deux faits vérifiés.

**1. Matter ne gère pas les codes PIN d’une Nuki.** Avec une Smart Lock Pro appairée en Matter, Home Assistant voit la serrure, mais pas la gestion des codes. Jürgen Pansy l’a écrit, au nom de Nuki, sur le forum des développeurs de Nuki, le 4 avril 2026 : « *Nuki locks currently do not support to manage PIN codes via Matter.* » (les serrures Nuki ne permettent pas, aujourd’hui, de gérer les codes PIN via Matter). La discussion est ici : [Matter support in Home Assistant 2026.4](https://developer.nuki.io/t/matter-support-in-home-assistant-2026-4/39721).

**2. Le Keypad a une limite.** D’après l’[aide officielle de Nuki](https://help.nuki.io/hc/fr/articles/5543038254353), on peut créer jusqu’à **200 codes d’accès** pour le Keypad d’une Smart Lock 4<sup>e</sup> ou 5<sup>e</sup> génération (Pro, Ultra, Go), et au maximum 20 empreintes. Pour une location, créer un code par séjour sans jamais en supprimer mène droit à ce plafond : il faut **créer, puis nettoyer**. C’est précisément ce que l’intégration automatise.

Nuki documente la création et la suppression d’un code Keypad par programme avec l’**API Nuki Web** (`PUT /smartlock/auth` avec le type 13, jeton « Bearer » ; le code a 6 chiffres, sans zéro, et ne commence pas par 12). Nuki Accès XA s’appuie sur elle.

## Ce que fait Nuki Accès XA

Tout ce qui suit est décrit dans le [README du dépôt](https://github.com/XAV59213/nuki_accesxa#readme) (version {{ nuki_version }}) et retrouvé dans le code : assistant de configuration, services, cartes et blueprints.

### Pour une location

- **Un code Keypad par séjour**, créé quelques jours avant l’arrivée (2 jours par défaut), valable de l’arrivée au départ (avec des marges de 30 minutes par défaut), puis **supprimé** après.
- Les réservations viennent d’un **calendrier Home Assistant** (Airbnb, Booking, Google Agenda, CalDAV… via l’intégration « Calendrier distant » pour les liens iCal) ou d’une adresse iCal. Les jours « bloqués » ou « indisponibles » sont ignorés.
- Des **événements** Home Assistant à chaque étape : `nuki_accesxa_arrival`, `nuki_accesxa_guest_arrived` (première ouverture réelle avec le code du séjour) et `nuki_accesxa_departure`.
- Un profil **Ménage entre séjours** : son code est valable du départ à l’arrivée suivante.
- Plusieurs logements, y compris plusieurs logements sur une même serrure (avec les garde-fous décrits dans le README).

<figure class="ha-figure">
  <img src="images/schema-architecture.png" alt="Schéma en quatre étapes : réservations, Nuki Accès XA dans Home Assistant, API Nuki Web, puis serrure Smart Lock Pro et Keypad 2 NFC" width="900" height="1092" style="max-width:min(100%,640px);height:auto" loading="lazy" decoding="async">
  <figcaption>Le chemin d’un code : de la réservation jusqu’à la serrure. <span class="credit">Schéma : XAV59213</span></figcaption>
</figure>

<figure class="ha-figure">
  <img src="images/schema-cycle-code-voyageur.png" alt="Schéma en cinq étapes : réservation lue, code créé deux jours avant, arrivée à 16 h, première ouverture, départ à 10 h et suppression du code" width="900" height="1408" style="max-width:min(100%,640px);height:auto" loading="lazy" decoding="async">
  <figcaption>La vie d’un code voyageur, avec les valeurs par défaut du dépôt. <span class="credit">Schéma : XAV59213</span></figcaption>
</figure>

### Pour une maison principale

- **Profils d’accès** : ménage, médecin, infirmière, gardien, amis, famille, personnalisé, avec jours, plages horaires, dates ou calendrier Home Assistant. Un profil peut être **suspendu** sans perdre son code.
- **Famille** : un code par membre (entités `person`), attribué et affiché en local seulement.
- **Qui est passé, quand** : dernière ouverture, historique des passages, présence estimée des intervenants.
- **Planning des accès** : un calendrier mensuel et hebdomadaire des créneaux, avec les passages réels.
- **Code temporaire en un clic** (30 minutes à 1 jour) et **mode vacances** qui suspend les codes non familiaux avec un aperçu avant validation.
- **Retour des enfants** et **verrouillage quand tout le monde est parti** : désactivés par défaut. Le verrouillage automatique n’envoie que l’ordre « verrouiller », jamais « déverrouiller ».

<figure class="ha-figure">
  <img src="images/carte-planning-acces-maison-principale.jpg" alt="Carte Planning des accès d’une maison principale, vue mensuelle avec des créneaux colorés par groupe" width="828" height="724" loading="lazy" decoding="async">
  <figcaption>Le Planning des accès d’une maison principale. <span class="credit">Capture du dépôt nuki_accesxa, données fictives</span></figcaption>
</figure>


### Veille de la maison principale (depuis la 0.12.0)

Quatre fonctions facultatives, **désactivées par défaut**, s’ajoutent aux profils d’une maison principale (Options → *Fonctions de la maison principale*) :

- **Photo à chaque entrée** : une caméra Home Assistant au choix (Frigate n’est pas obligatoire) prend un instantané, rangé dans un dossier privé, joint à la notification et visible en vignette dans l’historique (administrateurs). Le clip vidéo Frigate n’est pas repris.
- **Sécurité de nuit** : un interrupteur *Mode nuit* par maison ; au début de la plage, la serrure est verrouillée si la porte est fermée (jamais de déverrouillage automatique). Une alerte part à chaque entrée de nuit, et une alerte critique si la porte reste ouverte trop longtemps.
- **Bilan de la semaine** : un résumé réglable (dimanche 19:00 par défaut), avec un service `send_weekly_report`.
- **Batterie anticipée** : une estimation des jours restants pour la serrure. Le Keypad, lui, n’a pas de pourcentage dans l’API Nuki : seulement un indicateur « critique ».

Les séjours de voyageurs ne sont pas photographiés. Aucun code et aucun nom n’apparaissent dans les états, les journaux ou les notifications.

<figure class="ha-figure">
  <img src="images/carte-veille-maison-principale.jpg" alt="Section Surveillance de la maison d’une carte Lovelace : mode nuit, photos des dernières entrées, bilan de la semaine et batterie anticipée" width="828" height="925" loading="lazy" decoding="async">
  <figcaption>La veille de la maison principale, dans la carte. <span class="credit">Capture du dépôt nuki_accesxa, données fictives</span></figcaption>
</figure>

### Pour les deux

- **Cinq cartes Lovelace** avec éditeur visuel, enregistrées automatiquement : carte principale, calendrier, carte géographique, historique des passages et vue d’ensemble (avec une page Statut).
- **Toutes les autorisations de la serrure en lecture seule** : comptes de l’application, codes Keypad, empreintes (rattachées à un code Keypad), télécommandes Fob, badges NFC. Rien n’est modifié sans que vous l’autorisiez dans les options.
- **État de la serrure** : verrouillée ou non, porte, batterie, connexion, firmware, journal d’activité. L’entité `lock` est **facultative** et désactivée par défaut.
- **14 blueprints** d’automatisation : batterie faible, message d’accueil, rappel de fin d’accès, tentatives Keypad refusées, nouvelle autorisation créée hors intégration, porte restée ouverte, télécommande utilisée, sonnerie de l’Opener, etc.
- **Une interface en français et en anglais**, et un capteur « Résumé (Assist) » avec une phrase prête à être lue par la voix.

<figure class="ha-figure">
  <img src="images/carte-vue-ensemble.jpg" alt="Carte Vue d’ensemble : trois logements avec frise des séjours, état de la serrure, batterie et nombre de codes Keypad sur 200" width="828" height="1058" loading="lazy" decoding="async">
  <figcaption>La vue d’ensemble : séjours, serrure, batterie et nombre de codes face à la limite de 200. <span class="credit">Capture du dépôt nuki_accesxa, données fictives</span></figcaption>
</figure>

<div class="ha-note">
<p>📷 <strong>Les captures de cet article viennent de la documentation du dépôt et utilisent des données fictives</strong> (noms de logements et d’intervenants inventés). Elles ne montrent aucune installation réelle, aucun code, aucun nom de voyageur.</p>
</div>

## Ce qu’il faut avant de commencer

1. **Un compte Nuki Web et un jeton d’API.** Nuki Web doit être activé dans l’application Nuki. Ensuite, sur [web.nuki.io](https://web.nuki.io/), ouvre le menu **API** et génère un jeton.
2. **Les bonnes portées (permissions) pour ce jeton** : `smartlock`, `smartlock.auth` et `smartlock.log`. Ajoute `smartlock.action` seulement si tu veux l’entité `lock` ou le service `lock_action`, et `account` si tu veux la liste des utilisateurs du compte.
3. **Une Smart Lock Pro 5<sup>e</sup> génération** (ou une serrure compatible) avec un **Keypad 2 NFC** appairé. Le Wi-Fi de la Smart Lock Pro suffit : aucun Bridge n’est nécessaire pour l’API Nuki Web.
4. **Pour une location : un calendrier** Home Assistant (ou une adresse iCal) qui contient les réservations.

<div class="ha-note">
<p>🔒 <strong>Le jeton d’API donne accès à ta serrure.</strong> Ne le publie jamais (ni dans un message, ni dans une capture d’écran, ni dans une issue GitHub). Il se colle une seule fois dans l’assistant de configuration, et l’intégration ne l’écrit pas dans ses journaux, d’après sa documentation. Si tu le perds de vue, révoque-le sur web.nuki.io et crée-en un autre.</p>
</div>

À savoir : selon ton compte, certaines fonctions de Nuki Web peuvent demander une mise à niveau de l’abonnement (le dépannage du dépôt cite les erreurs 402 et 426).

## Installer Nuki Accès XA avec HACS

Nuki Accès XA **n’est pas dans la liste par défaut de HACS** : on l’ajoute comme [dépôt personnalisé](https://hacs.xyz/docs/faq/custom_repositories/).

1. Dans Home Assistant, ouvre **HACS**, puis le menu ⋮ en haut à droite, puis **Dépôts personnalisés**.
2. Colle l’adresse `https://github.com/XAV59213/nuki_accesxa` et choisis la catégorie **Intégration**.
3. Cherche **Nuki Accès XA** dans HACS, clique sur **Télécharger**, puis **redémarre Home Assistant**.
4. Va dans **Paramètres → Appareils et services → Ajouter une intégration → Nuki Accès XA**.

Raccourcis : [ouvrir le dépôt dans HACS](https://my.home-assistant.io/redirect/hacs_repository/?owner=XAV59213&repository=nuki_accesxa&category=integration) et [lancer la configuration](https://my.home-assistant.io/redirect/config_flow_start/?domain=nuki_accesxa). Pour une **installation manuelle**, copie le dossier `custom_components/nuki_accesxa` dans le dossier `custom_components` de ta configuration, puis redémarre.

## La configuration, pas à pas

1. **Colle le jeton.** L’intégration liste les serrures de ton compte.
2. **Choisis le type de logement** : *Maison principale* ou *Location*. Donne-lui un nom, choisis la ou les serrures, puis (pour une location) le calendrier des réservations. L’adresse et l’emplacement sont facultatifs, mais utiles pour le message d’accueil.
3. **Ajoute d’autres logements ou des profils d’accès**, puis termine.

Le type se choisit **par logement**. Pour une maison principale et un gîte sur deux serrures différentes, crée un logement par serrure. Le type peut se changer plus tard (*Configurer → Changer le type d’un logement*), sans laisser d’entité orpheline.

Si le calendrier devient injoignable, aucun code n’est touché : une **réparation** guide vers un autre calendrier.

## Exemple d’automatisation : le message d’accueil

Cet exemple vient du dépôt (valeurs fictives). Il se déclenche au début d’un séjour, récupère l’adresse et le code, puis envoie un message.

{% raw %}
```yaml
automation:
  - alias: "Message d'accueil voyageur"
    triggers:
      - trigger: event
        event_type: nuki_accesxa_arrival
    actions:
      - action: nuki_accesxa.get_access_info
        data:
          property_id: "{{ trigger.event.data.property_id }}"
          reservation_key: "{{ trigger.event.data.reservation_key }}"
        response_variable: acces
      - action: notify.notify
        data:
          message: >-
            Bienvenue ! Adresse : {{ acces.location.address }}.
            Code du Keypad : {{ acces.code }}.
            Itinéraire : {{ acces.location.links.google_maps }}
            (Waze : {{ acces.location.links.waze }}).
```
{% endraw %}

Le dépôt propose aussi le blueprint **Message d’accueil**, qui fait la même chose sans écrire de YAML, et qui prévient l’agent d’entretien entre deux séjours. Les blueprints ne s’installent pas avec HACS : on les importe par leur adresse, depuis les boutons du [README](https://github.com/XAV59213/nuki_accesxa#blueprints).

<div class="ha-note">
<p>🔒 Ce message contient le code du Keypad : choisis un service de notification qui arrive vraiment à la bonne personne. Dans Home Assistant, les états, les attributs, les événements et les journaux de l’intégration ne contiennent jamais un code ; seul un administrateur peut le lire, à la demande.</p>
</div>

## Confidentialité et sécurité

D’après la documentation du dépôt :

- Les codes créés chez Nuki s’appellent `NA-<TYPE>-<8 caractères>` : **aucun nom, libellé ou adresse ne quitte Home Assistant**.
- Seuls les codes dont le nom commence par `NA-` sont gérés. Les autres sont **affichés mais jamais modifiés ni supprimés**, sauf si tu l’autorises dans les options, avec confirmation à chaque action.
- Les codes sont **masqués par défaut** ; un administrateur peut les révéler 30 secondes avec le bouton « œil » (option activée par défaut, que l’on peut couper).
- Les diagnostics masquent le jeton, les adresses, les coordonnées et les personnes.

## Les limites, dites franchement

L’intégration est « quasiment terminée », et le dépôt le dit lui-même avec honnêteté. Xavier l’utilise sur sa propre Smart Lock Pro.

- **Les tests automatiques du dépôt** (353 tests Python et 124 tests avec un vrai Home Assistant et un serveur Nuki simulé) passent, et la couverture mesurée est de 84 %, d’après le README. Dans ces tests, les actions sur la serrure restent simulées.
- **Elle dépend du cloud** : l’intégration passe par l’API Nuki Web (`cloud_polling`). Sans connexion à Internet, elle ne fonctionne pas.
- **Elle interroge Nuki à intervalles réguliers.** Les webhooks (mise à jour en temps réel) sont en option et exigent une intégration « Nuki Advanced API » validée par Nuki : un simple jeton d’API ne suffit pas. Sans eux, l’intégration continue par sondage. Les changements faits dans l’application Nuki n’arrivent qu’à la synchronisation quotidienne.
- **Un code n’apparaît pas instantanément** sur le Keypad : l’API est asynchrone (environ 15 à 20 secondes).
- **Pas de code à usage unique chez Nuki** : « usage unique » signifie ici une fenêtre courte et la suppression au premier passage lu dans le journal.
- **Limite logicielle de 190 codes** par serrure (le Keypad en accepte 200). Le Keypad ne donne pas de pourcentage de batterie dans l’API, seulement un indicateur « critique ».
- **Projet indépendant**, non affilié à Nuki Home Solutions. Le dépôt indique aussi que son échelle de qualité est une auto-évaluation, pas une certification.

## Et les autres intégrations Nuki ou de location ?

Il en existe déjà, et certaines sont très bien. Voici ce que disent leurs propres pages (consultées le 6 décembre 2026), sans classement :

| Projet | Ce qu’il fait, d’après sa page |
| --- | --- |
| [Nuki Pro](https://github.com/msdevio/nuki_pro) (dans la liste par défaut de HACS) | Smart Lock 5<sup>e</sup> génération : API Nuki Web et MQTT local en option ; serrure, accessoires (Door Sensor, Keypad, Fob), activité ; un interrupteur par code Keypad ; un service pour créer un code Keypad. |
| [hass_nuki_ng](https://github.com/kvj/hass_nuki_ng) (dépôt personnalisé) | Mode Bridge, API Web ou hybride ; capteurs détaillés ; contrôle des autorisations (codes Keypad, comptes) si la serrure le permet. |
| [Rental Control](https://github.com/tykeal/homeassistant-rental-control) | Calendriers de location (iCal) et codes de porte, avec Keymaster en option. Son README ne mentionne pas Nuki. |

Nuki Accès XA ne cherche pas à les remplacer pour l’état de la serrure : son entité `lock` est facultative. Ce qu’elle ajoute, c’est la **vie complète d’un accès** : réservations, profils, planning, famille, suppression automatique, cartes et blueprints, au même endroit.

## Participer au projet

C’est l’invitation de Xavier : l’intégration avance vite, et elle sera meilleure avec vos retours.

- **Un bug, une idée, une demande de fonction ?** [Ouvre une issue](https://github.com/XAV59213/nuki_accesxa/issues/new/choose) (des modèles sont fournis, en français ou en anglais). Avant de créer une issue, regarde la FAQ et le dépannage du README, et les [issues existantes](https://github.com/XAV59213/nuki_accesxa/issues).
- **Tu codes ?** Propose une [pull request](https://github.com/XAV59213/nuki_accesxa/pulls) : le guide [CONTRIBUTING](https://github.com/XAV59213/nuki_accesxa/blob/main/CONTRIBUTING.md) demande une fonction ou un correctif par demande, avec ses tests et le `CHANGELOG.md` à jour.
- **Une question d’usage ?** Le sujet [Nuki Accès XA : le Keypad, enfin géré par Home Assistant](https://forumdomotique.com/forums/topic/4117-nuki-acc%C3%A8s-xa-le-keypad-enfin-g%C3%A9r%C3%A9-par-home-assistant/) sur le Forum Domotique est plus adapté qu’une issue.

<div class="ha-note">
<p>🔒 <strong>Dans une issue, n’écris jamais</strong> : ton jeton d’API Nuki, un code PIN, un nom de personne, une adresse réelle ou l’identifiant d’une serrure. Utilise plutôt le téléchargement des <strong>diagnostics</strong> de l’intégration, dont les valeurs sont masquées.</p>
</div>

{% include cas-usage.html %}

{% include faq.html %}

## Pour aller plus loin

Ce texte présente Nuki Accès XA dans Mes intégrations. Un second volet du test de la Nuki Smart Lock Pro, déjà annoncé, racontera comment l’intégrer via l’API Nuki Web ; il sera publié à part.

- Le [test de la Nuki Smart Lock Pro 5<sup>e</sup> génération](https://xav59213.github.io/forumdomotique/contenus/tests/test-nuki-smart-lock-pro-5-installation-usages/article.html) : installation et usages au quotidien, avec le Keypad 2 NFC, le Door Sensor et le Fob.
- Le [code promo lecteurs `forumdomotique15`](https://forumdomotique.com/forums/topic/4108-code-promo-nuki-%E2%88%9215-pour-les-lecteurs-de-forum-domotique-jusquau-31-d%C3%A9cembre-2026/) (−15 % sur la boutique Nuki, jusqu’au 31 décembre 2026). Voir aussi les [mentions légales]({{ '/mentions-legales/' | relative_url }}) du site.
- Le [sujet sur Forum Domotique](https://forumdomotique.com/forums/topic/4117-nuki-acc%C3%A8s-xa-le-keypad-enfin-g%C3%A9r%C3%A9-par-home-assistant/) : présentation de Nuki Accès XA, pour en discuter.
- Le dépôt : [github.com/XAV59213/nuki_accesxa](https://github.com/XAV59213/nuki_accesxa), le [journal des versions](https://github.com/XAV59213/nuki_accesxa/blob/main/CHANGELOG.md) et le [README en anglais](https://github.com/XAV59213/nuki_accesxa/blob/main/README.en.md).

<p class="forum-cta"><a href="https://forumdomotique.com/forums/topic/4117-nuki-acc%C3%A8s-xa-le-keypad-enfin-g%C3%A9r%C3%A9-par-home-assistant/">Lire et commenter sur Forum Domotique</a></p>

<p class="ha-signature">Un retour d’expérience avec Nuki Accès XA ? Racontez-le sur le <a href="https://forumdomotique.com/forums/topic/4117-nuki-acc%C3%A8s-xa-le-keypad-enfin-g%C3%A9r%C3%A9-par-home-assistant/">Forum Domotique</a>.</p>
