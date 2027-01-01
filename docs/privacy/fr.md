---
title: Wird – Politique de confidentialité
permalink: /privacy/fr/
lang: fr
---

# Politique de confidentialité

[English](../) · **Français** · [العربية](../ar/)

_Dernière mise à jour : 22 décembre 2026_

Wird (« وِرد », anciennement Hifz Planner, « l'application ») est un compagnon quotidien pour
les musulmans : mémorisation et révision du Coran, horaires de prière, adhkar, mushaf, Ramadan,
khatm en groupe, et des points avec des classements facultatifs entre personnes de votre choix. Elle est développée par beyapps (« nous »). Cette politique explique
quelles données l'application utilise, pourquoi, où elles sont stockées, qui peut les voir et
comment les supprimer.

**En bref :** vous n'avez pas à donner votre nom ni votre e-mail. L'application crée un compte
anonyme pour sauvegarder votre progression. Pas de publicité, pas de vente de données. Des
statistiques anonymes et des rapports de plantage (Firebase) nous aident à améliorer l'application ;
vous pouvez les désactiver dans les Réglages.

## 1. Données utilisées

### Stockées sur notre serveur (Supabase)

| Donnée                                      | Ce que c'est                                                                                                                                                                                                                                                                                | Pourquoi                                                                                       |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Identifiant de compte                       | Un identifiant aléatoire créé au premier lancement (compte anonyme), sans information personnelle                                                                                                                                                                                           | Sauvegarder et synchroniser votre progression                                                  |
| Compte Google (seulement si vous le liez)   | Votre adresse e-mail, le profil de base fourni par Google (nom, lien de la photo) et l'identifiant du compte Google                                                                                                                                                                         | Vous connecter sur un autre téléphone ; l'application n'affiche que l'e-mail                   |
| Progression                                 | Pour chaque page : mémorisée ou non, depuis quand, son calendrier de révision et votre dernière note                                                                                                                                                                                        | Planifier vos révisions quotidiennes                                                           |
| Historique des révisions                    | La page, la date, le type et la note (Bien / Difficile / Oublié) de chaque révision                                                                                                                                                                                                         | Calendrier, série et statistiques                                                              |
| Réglages                                    | Objectifs quotidiens, sens de mémorisation, série, la prière ou l'heure choisie pour le rappel, et les rappels d'adhkar activés                                                                                                                                                             | Retrouver vos réglages sur un nouveau téléphone                                                |
| Jours d'activité                            | Les jours d'utilisation, le nombre de révisions, si le programme du jour a été terminé et les parties de l'application utilisées ce jour-là (hifz, Coran, prières, adhkar, Ramadan, khatm en groupe), jamais ce que vous avez lu ou prié                                                    | Série sur plusieurs téléphones ; mesurer, de façon agrégée, si l'application aide à persévérer |
| Nom affiché (facultatif)                    | Un nom que vous pouvez choisir pour vos enseignants, partenaires, khatms en groupe et cercles de classement (40 caractères au plus)                                                                                                                                                         | Visible uniquement par les personnes liées ou avec qui vous partagez un groupe ou un cercle    |
| Liens enseignant et partenaire (facultatif) | Avec qui vous êtes lié, codes d'invitation, objectifs de la semaine (pages et une note de 140 caractères au plus)                                                                                                                                                                           | Mode enseignant et partenaire de motivation                                                    |
| Khatm en groupe (facultatif)                | Les groupes que vous créez ou rejoignez (un nom de groupe de 40 caractères au plus, son code, la date de fin souhaitée, son organisateur), et les juz pris et lus, avec leur date                                                                                                           | Lire le Coran ensemble                                                                         |
| Points                                      | Pour chaque jour : combien de fois vous avez fait chaque type d'action comptée (par exemple pages révisées, séries d'adhkar terminées, tours de tasbih), et un identifiant aléatoire par téléphone pour que deux téléphones ne comptent jamais deux fois. Jamais ce que vous lisez ou dites | Garder vos points, votre niveau et vos badges sur tous vos téléphones                          |
| Classements et cercles (facultatif)         | Si vous partagez vos points, les cercles que vous créez ou rejoignez (un nom de 40 caractères au plus et son code), et si le résumé de la semaine est activé                                                                                                                                | Classer votre semaine parmi les personnes que vous avez choisies                               |
| Jeton de notification (facultatif)          | Si vous êtes dans un khatm en groupe ou partagez vos points, et autorisez les notifications : le jeton Firebase de ce téléphone, la langue de l'application et le décalage du téléphone par rapport à UTC (par exemple +1 heure), jamais sa position                                        | Les nouvelles du khatm en groupe, et le résumé de la semaine le samedi matin à votre heure     |

**Restent uniquement sur votre téléphone :** la ville ou les coordonnées choisies pour les
horaires de prière et les rappels, la langue, le thème et les options d'affichage, vos compteurs d'adhkar, les scores de vos 20 dernières vérifications de tajwid (ce qui a été lu et
les remarques par règle, jamais de son), la page atteinte dans le juz d'un groupe et son rappel, l'invitation de groupe depuis laquelle l'application a été installée (lue une fois auprès de Google Play), votre khatm, votre journal des jeûnes et vos rappels du Ramadan, les fichiers de
sauvegarde que vous exportez et les notifications programmées. Les heures de prière sont calculées
sur le téléphone.

**Votre position (facultatif) :** si vous touchez « Utiliser ma position », l'application demande
une fois à Android votre position approximative, sur le téléphone, pour calculer les heures de prière
là où vous êtes. Seules des coordonnées arrondies à environ un kilomètre, et le nom de la ville de la
liste la plus proche, sont conservés, sur le téléphone ; votre position n'est jamais envoyée, ni à nous ni à
personne. L'application ne peut lire ni votre position précise ni votre position en arrière-plan.

**Données techniques :** comme tout service en ligne, notre hébergeur traite votre adresse IP et
les journaux de requêtes pour fournir et protéger le service. Nous ne les utilisons ni pour vous
identifier ni pour déterminer votre position ; elles sont conservées pour une durée limitée fixée
par l'hébergeur.

### Achats (Google Play et RevenueCat)

Les paiements sont entièrement gérés par **Google Play** ; nous ne voyons jamais vos données
bancaires. Nous utilisons **RevenueCat** pour vérifier vos achats. Il reçoit votre identifiant de
compte aléatoire et votre historique d'achats (produit, dates, prix, pays/devise). Votre soutien à l'application est
enregistré sur votre téléphone et chez eux, pas sur notre serveur. Politique de
RevenueCat : <https://www.revenuecat.com/privacy>.

### Pages du mushaf (Tarteel et GitHub)

Les pages du mushaf (leurs polices) sont téléchargées depuis la Quranic Universal Library de
**Tarteel** (`static-cdn.tarteel.ai`), quand vous choisissez de les télécharger ou la première fois
que vous ouvrez une page. Comme tout site web, Tarteel reçoit votre adresse IP et le nom du fichier
demandé. L'application n'envoie rien d'autre : ni identifiant de compte, ni donnée personnelle.
Politique de confidentialité de Tarteel : <https://tarteel.ai/privacy>.

Les pages du mushaf de Warsh viennent, de la même façon, de **GitHub** (`github.com`, la publication
de l'application). Déclaration de confidentialité de GitHub :
<https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>.

### Récitations du Coran (Tarteel, QuranicAudio, mp3quran.net et EveryAyah)

Quand vous écoutez une récitation dans le lecteur, ou que vous la téléchargez pour l'écouter hors
ligne, l'audio provient des serveurs qui la publient : **Tarteel** (`audio-cdn.tarteel.ai`, pour
Mahmoud Khalil Al-Husary et Mishary Rashid Alafasy), **QuranicAudio**
(`download.quranicaudio.com`, pour Maher Al-Muaiqly), **mp3quran.net** (`cdn.mp3quran.net`, pour les
autres récitants) et **EveryAyah** (`everyayah.com`, pour la récitation en Warsh d'Ibrahim
Al-Dosary). Comme tout site web, ils reçoivent votre
adresse IP et le nom du fichier demandé. L'application n'envoie rien d'autre : ni identifiant de
compte, ni donnée personnelle. Les récitations téléchargées restent sur votre téléphone et ne font
pas partie de vos sauvegardes ; vous pouvez les supprimer dans Paramètres > Récitations hors ligne.
Politiques de confidentialité : Tarteel <https://tarteel.ai/privacy>, QuranicAudio
<https://quranicaudio.com/privacy.html>, mp3quran.net <https://www.mp3quran.net/eng/privacy> ;
EveryAyah n'en publie pas.

### Audio des adhkar (OpenDua et Tarteel)

Quand vous écoutez un dhikr, l'enregistrement est téléchargé depuis **OpenDua**
(`audio.opendua.org`), ou depuis **Tarteel** (`audio-cdn.tarteel.ai`) pour un passage du Coran. Comme
tout site web, ils reçoivent votre adresse IP et le nom du fichier demandé. L'application n'envoie
rien d'autre : ni identifiant de compte, ni donnée personnelle. Les fichiers restent dans le cache de
votre téléphone. Politique de confidentialité d'OpenDua : <https://opendua.org/privacy>.

### Tafsir (jsDelivr)

Quand vous ouvrez un tafsir dans le lecteur, son texte est téléchargé depuis **jsDelivr**
(`cdn.jsdelivr.net`), un réseau public de fichiers, un passage à la fois (celui que vous ouvrez, et le
suivant à l'avance). Comme tout site web, jsDelivr reçoit votre adresse IP et le nom du fichier
demandé, qui indique le tafsir et le verset. L'application n'envoie rien d'autre : ni identifiant de
compte, ni donnée personnelle. Les fichiers restent dans le cache de votre téléphone. Politique de
confidentialité de jsDelivr : <https://www.jsdelivr.com/terms/privacy-policy-jsdelivr-net>.

### Vérification de la récitation (micro, sur votre téléphone)

Dans le lecteur (Hafs ou Warsh), vous pouvez réciter des versets sélectionnés et laisser l'application
relever les fautes de tajwid. Seulement alors, et après votre accord, l'application utilise le
**micro** : l'enregistrement reste dans la mémoire du téléphone le temps de la vérification, est
analysé **sur votre téléphone** par un modèle d'IA, puis effacé. Il n'est jamais conservé, jamais
envoyé, ni à nous ni à personne, et ne quitte jamais votre téléphone. Le modèle (environ 26 Mo) est
téléchargé une fois depuis **GitHub** (`github.com`, la publication de l'application) ; comme tout
site web, GitHub reçoit votre adresse IP et le nom du fichier. Déclaration de confidentialité de
GitHub : <https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>.
Vous pouvez refuser ou retirer l'autorisation du micro à tout moment dans les réglages du
téléphone ; seuls la vérification et le Tasmee'a en ont besoin.

Le **Tasmee'a** (sur l'écran Hifz, Android) fonctionne de la même façon : pendant que vous récitez
de mémoire, le son du micro est analysé **sur votre téléphone** par le même modèle, quelques
secondes à la fois, pour suivre où vous en êtes et relever les mots oubliés ou dits autrement. Le
son est effacé au fur et à mesure : il n'est jamais conservé, jamais envoyé, et ne quitte jamais
votre téléphone. L'écran reste allumé pendant l'écoute. Si vous partagez un rapport de test, il
contient des durées et les lettres phonétiques du modèle, jamais de son, et ne va que là où vous
l'envoyez.

L'**entraînement au tajwid** (lui aussi sur l'écran Hifz, Android) fonctionne exactement comme le
Tasmee'a, pendant que vous lisez un passage choisi : le son est analysé sur votre téléphone au fur
et à mesure et n'est jamais conservé.

### Statistiques d'utilisation et rapports de plantage (Firebase, Android)

Pour corriger les plantages et voir quelles fonctions sont utilisées, l'application envoie des
statistiques anonymes à **Google Firebase Analytics** et les rapports de plantage à **Firebase
Crashlytics**. Vous pouvez désactiver les deux à tout moment dans Réglages > « Partager des
statistiques anonymes et les rapports de plantage » ; plus rien n'est envoyé ensuite.

- **Statistiques d'utilisation :** les écrans ouverts (par leur nom, comme « lecteur » ou
  « adhkar », jamais une page, un groupe ou un code), et des actions comme la fin de l'accueil,
  une page lue ou mémorisée, la note d'une révision, le temps d'ouverture de l'application, une récitation écoutée ou vérifiée, un verset
  ou un dhikr partagé, une série d'adhkar ou un tour de tasbih terminé, une invitation partagée, un juz pris ou lu, un khatm en groupe recommencé, créé ou
  rejoint, un niveau atteint ou un badge obtenu, le partage des points activé ou désactivé, un
  cercle créé ou rejoint, un téléchargement lancé, l'écran de soutien consulté ou un achat. Chacune n'est
  accompagnée que de courtes étiquettes (riwaya, récitateur, couleur, nombre de versets) et de
  votre configuration (langue, riwaya, thème, taille du texte, couleur de l'application,
  tajweed ou mémorisation activés, et si vous avez soutenu l'application). Firebase ajoute un identifiant aléatoire d'installation, la version de l'application,
  le modèle du téléphone, la version d'Android et un pays approximatif déduit de l'adresse IP.
- **Rapports de plantage :** quand l'application plante ou qu'un écran échoue, l'erreur, sa trace,
  les derniers écrans ouverts, votre configuration (comme ci-dessus), le modèle du téléphone, la
  version d'Android et la mémoire libre.
- **Jamais envoyés :** le Coran ou les adhkar que vous lisez ou récitez, vos notes, noms, e-mail,
  identifiant de compte, codes de groupe, lieu, ni aucun identifiant publicitaire (l'identifiant
  publicitaire Android, l'Android ID et la personnalisation publicitaire sont désactivés).

Google traite ces données pour nous en tant que prestataire. Firebase conserve les statistiques
14 mois et les rapports de plantage 90 jours. Politique de confidentialité de Google :
<https://policies.google.com/privacy> ; Firebase : <https://firebase.google.com/support/privacy>.

## 2. Qui peut voir vos données

- **Vous.** Vos données sont protégées par votre compte : aucun autre utilisateur ne peut les lire.
- **Votre enseignant**, seulement si vous le rejoignez avec un code et acceptez l'écran de
  consentement : les pages mémorisées, la date et la note de chaque révision, votre série et vos
  jours actifs, et votre nom affiché. Jamais vos réglages, votre e-mail ni votre compte Google.
  Vous pouvez arrêter le partage à tout moment (Réglages > Compte et partage > Enseignant et
  partenaire) ; l'accès cesse immédiatement.
- **Votre partenaire de motivation**, seulement si vous vous liez : votre nom affiché, votre série,
  si la journée est faite et votre dernier jour actif. Jamais vos pages, révisions ni e-mail.
- **Les membres d'un khatm en groupe**, seulement pour les groupes que vous créez ou rejoignez : le
  groupe, qui a pris et lu chaque juz, et le nom affiché des membres. Rien d'autre. Quitter le
  groupe vous en retire.
- **Vos classements**, seulement si vous activez le partage de vos points : les membres de vos
  cercles (rejoints avec un code privé), de vos khatms en groupe et votre partenaire voient votre
  nom affiché, vos points de la semaine et votre total de points (qui donne votre niveau). Jamais
  les actions qui les ont rapportés. Désactiver le partage vous retire aussitôt de tous les
  classements ; quitter un cercle vous en retire.
- **Les prestataires** qui traitent les données pour nous : Supabase (base de données et
  connexion, serveurs en Irlande, Union européenne), RevenueCat (statut des achats) et Google
  (connexion, paiements, Firebase Cloud Messaging, qui transmet les notifications du khatm en
  groupe et le résumé de la semaine, et Firebase Analytics et Crashlytics, voir plus haut). Ils ne peuvent les utiliser que pour nous fournir leur service.
- Les autorités, uniquement si la loi l'exige.

Nous ne **vendons pas** vos données, ne les partageons pas à des fins publicitaires et ne créons
pas de profils publicitaires.

## 3. Ce que nous ne faisons pas

- Pas de publicité ni d'identifiant publicitaire.
- Pas de suivi à travers d'autres applications ou sites, ni de profil publicitaire. Les
  statistiques d'utilisation et les rapports de plantage sont anonymes et peuvent être désactivés
  (voir plus haut).
- Pas d'accès à vos contacts, photos ni à votre position précise, et aucun enregistrement : le micro
  ne sert que pendant une vérification de la récitation, un Tasmee'a ou un entraînement au tajwid que vous lancez, sur votre
  téléphone (voir plus haut).
- Pas de profils publics, pas de classements publics (seulement les cercles rejoints avec un code,
  vos khatms en groupe et votre partenaire) et pas de messagerie entre utilisateurs (seulement la
  courte note hebdomadaire de l'enseignant).

## 4. Sécurité

Toutes les données circulent par des connexions chiffrées (HTTPS). Chaque table du serveur est
protégée par une sécurité au niveau des lignes : un utilisateur n'accède qu'à ses propres données
et à ce que d'autres ont explicitement partagé avec lui. Aucune clé secrète n'est incluse dans
l'application.

## 5. Durée de conservation

Nous conservons vos données tant que votre compte existe. Les tentatives de codes d'invitation
sont supprimées après un jour. Quand vous supprimez votre compte, tout ce qui figure à la
section 1 est supprimé de notre serveur immédiatement et définitivement.

## 6. Vos choix et vos droits

- **Tout supprimer :** Réglages > Compte et sauvegarde > **Supprimer mon compte et mes données**.
  Sans l'application : <https://slimredtech.github.io/hifz-docs/delete-account/>.
- **Exporter vos données :** Réglages > Compte et sauvegarde > Exporter une sauvegarde (un fichier
  JSON que vous conservez).
- **Arrêter le partage** avec un enseignant ou un partenaire, ou le partage de vos points dans les
  classements (Vos points > Classements), à tout moment.
- **Notifications :** désactivez chaque type dans l'application (révision, prières, adhkar,
  Ramadan, khatm en groupe, résumé de la semaine) ou dans les paramètres Android, où chacun a son propre canal.
- Selon votre lieu de résidence (par exemple le RGPD dans l'UE), vous pouvez avoir le droit
  d'accéder à vos données, de les rectifier, de les supprimer ou de les récupérer, et de
  saisir votre autorité de protection des données (en France, la CNIL). Écrivez-nous pour exercer
  ces droits.

Achats : s'il vous reste un abonnement Premium d'une ancienne version, supprimer votre compte ne
l'annule pas. Annulez-le dans Google Play >
Paiements et abonnements.

## 7. Enfants

L'application n'est pas destinée aux enfants de moins de 13 ans et nous ne collectons pas
sciemment leurs données. Si vous pensez qu'un enfant de moins de 13 ans a créé un compte,
contactez-nous et nous le supprimerons.

## 8. Modifications

Si cette politique change, nous mettrons à jour la date ci-dessus et, pour les changements
importants, vous en informerons dans l'application.

## 9. Contact

beyapps – [nacer.bey7@gmail.com](mailto:nacer.bey7@gmail.com) (questions, demandes sur vos données, remarques)
