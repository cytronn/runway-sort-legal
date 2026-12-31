---
layout: default
title: Runway Sort, politique de confidentialité / privacy policy
---

# Runway Sort: politique de confidentialité / privacy policy

[Français](#francais) · [English](#english)

<a id="francais"></a>

## Politique de confidentialité de Runway Sort

Dernière mise à jour : 30 décembre 2026

Ce qui change : les statistiques d'usage sont activées par défaut, sans question au premier lancement ; vous pouvez les désactiver à tout moment dans le menu « Confidentialité » du jeu, et un refus déjà donné est conservé. Le jeu affiche maintenant des publicités plein écran entre deux niveaux, à partir du niveau 5 (section 6). Il peut aussi vous prévenir quand la caisse de vos boutiques est pleine, si vous l'acceptez (section 3). Quelques événements de jeu partent aussi à Google Firebase Analytics, pour mesurer et mieux diffuser nos annonces ; le même interrupteur les arrête (section 5). Le jeu lit aussi auprès de Google Play d'où vient son installation (publicité Google, recherche ou autre) et n'envoie que ce mot à PostHog (section 4). Les statistiques disent aussi un peu plus sur la partie en cours et sur la fin des publicités (section 4). Les données de Firebase Analytics sont maintenant reliées à AdMob, avec les revenus publicitaires (section 5). Un achat unique s'ajoute : retirer les publicités plein écran (section 7).

### 1. Qui nous sommes

Runway Sort est un jeu pour Android édité par Arnaud Villani. Adresse postale : sur demande. Pour toute question sur vos données : arnaud.villani@gmail.com. Nous sommes responsables du traitement des statistiques décrites à la section 4. Pour les publicités (section 6), Google est responsable de ses propres traitements.

### 2. Ce que le jeu ne fait pas

- Pas de compte, pas de connexion : nous ne vous demandons ni nom, ni e-mail, ni mot de passe.
- Pas de vente de vos données. Google traite lui-même, pour son propre compte, les données de ses publicités (section 6).
- Pas de profil de joueur, pas d'enregistrement de votre écran ni de vos touchers, pas de publicité ciblée à partir des statistiques.
- Pas d'accès à vos contacts, vos photos, vos fichiers, votre micro, votre caméra ni votre position précise.
- Pas de numéro de carte bancaire : le paiement est traité par Google Play (section 7).

### 3. Ce qui reste sur votre appareil

Le jeu enregistre sur votre appareil votre progression (niveaux débloqués), vos meilleurs résultats, vos étoiles et vos rénovations. Il garde aussi vos pièces et le journal de leurs mouvements (gains, dépenses, achats, avec la date), vos vies et l'heure de leur recharge, vos aides en réserve (annulations et portants), la caisse de vos boutiques, le nombre de vidéos de pièces vues le jour même, vos réglages (musique, effets, vibration, langue), votre choix sur les statistiques, votre réponse à la question des notifications et l'heure de la dernière prévue, le nombre de parties de mini-jeu, les écrans d'aide déjà vus et un groupe d'essai pour les publicités plein écran (« ads » ou « control »), tiré au hasard et gardé sur l'appareil, le nombre de victoires depuis la dernière de ces publicités, le numéro du jour de votre dernier lancement (un simple numéro de jour, pour savoir si vous revenez), tant que les statistiques sont activées, un mot qui dit d'où vient l'installation (section 4) et, seulement tant que les statistiques sont activées, le niveau en cours (son numéro, sa tranche de difficulté, le nombre de coups et la durée) tant que vous ne l'avez ni terminé ni quitté pour la carte. Pendant un achat, le jeu garde le jeton d'achat remis par Google Play, le temps de finir l'achat auprès de Google, puis l'efface.

**Notifications.** Le jeu peut vous prévenir quand la caisse de vos boutiques est pleine. Il vous le demande d'abord, et rien n'est prévu tant que vous n'avez pas dit oui ; vous pouvez changer d'avis dans les réglages du jeu ou dans ceux d'Android. Ces notifications sont créées par votre téléphone : elles ne passent par aucun serveur.

Ces enregistrements restent sur votre appareil, mais tant que les statistiques sont activées, les événements de la section 4 en reprennent une partie (nombre de niveaux débloqués, coups et durée de chaque partie, mouvements de pièces et de vies). Votre solde de pièces n'est pas envoyé comme un chiffre (au début de chaque niveau, seul part un mot qui dit dans quelle tranche il se trouve), mais ses mouvements le sont : il peut être retrouvé en retranchant les dépenses des gains. Les pièces ne servent que dans le jeu ; si vous effacez les données du jeu ou si vous le désinstallez, vous les perdez, même achetées.

Les données locales sont effacées quand vous désinstallez le jeu ou effacez ses données dans les réglages d'Android ; cela n'efface pas ce qui a déjà été envoyé à PostHog (section 8).

### 4. Les statistiques d'usage (activées par défaut)

Les statistiques d'usage sont activées par défaut : le jeu ne vous pose pas de question au premier lancement. Vous pouvez les désactiver à tout moment avec l'interrupteur « Envoyer des statistiques d'usage » du menu « Confidentialité ». Une fois désactivées, plus aucune statistique n'est enregistrée ni envoyée, et le jeu fonctionne de la même façon. Si vous les aviez refusées avec une version précédente du jeu, elles restent désactivées.

Tant que les statistiques sont activées, le jeu envoie les informations suivantes à notre prestataire PostHog :

- des événements de jeu : début de session (avec le nombre de niveaux débloqués, un mot qui dit si c'est votre premier lancement ou un retour et, pour un retour après au moins un jour, une tranche du nombre de jours depuis votre dernier lancement : 1, 2 à 3, 4 à 7 ou 8 et plus), niveau commencé, niveau gagné ou perdu (numéro du niveau, tranche de difficulté du niveau, nombre de coups, durée, aides utilisées ; au début du niveau, la tranche de votre solde de pièces : aucune, moins de 50, de 50 à 199, ou 200 et plus ; pour une défaite, le nombre de portants terminés et restants et la façon dont elle est arrivée : plateau bloqué, nouvel essai ou retour à la carte en cours de niveau), niveau quitté en cours de partie (numéro du niveau, tranche de difficulté, nouvel essai ou retour à la carte, nombre de coups joués, durée), niveau laissé ouvert quand le jeu a été fermé en cours de partie (envoyé au lancement suivant, avec son numéro, sa tranche de difficulté, le nombre de coups et la durée), étapes du tutoriel, numéro de la tentative, étapes avant le premier niveau (avec, pour chacune, le temps écoulé depuis l'étape précédente et depuis le lancement du jeu, en millisecondes, et, si vous quittez le jeu avant la fin de ces étapes, la dernière étape et l'écran affiché), réglages modifiés (musique, effets ou vibration, avec la nouvelle valeur), écrans d'aide ouverts et conseils affichés (avec le temps écoulé depuis le lancement du jeu, en millisecondes) ; chaque événement porte l'heure de votre appareil et un identifiant de session tiré au hasard ;
- un résumé chaque fois que le jeu passe en arrière-plan : le nombre de secondes passées au premier plan depuis le lancement ou le dernier retour, le nombre de niveaux gagnés pendant ce temps (aucun, un, deux ou trois, quatre ou plus) et l'écran affiché (l'introduction, la carte, un niveau, la victoire, la défaite ou la page d'une pièce de la boutique) ; si un niveau est en cours, son numéro, le nombre de coups joués et le nombre de portants terminés et restants ; et les mesures de fluidité de cette période (temps médian d'une image, temps des images les plus lentes, nombre d'images lentes). Il n'est compté qu'en mémoire et n'est pas gardé sur l'appareil ;
- des mesures de fluidité, à la fin de chaque tentative, réussie ou non : le numéro du niveau (le même que dans les autres événements), le temps médian d'affichage d'une image, le temps des images les plus lentes (95e centile), le nombre d'images lentes et l'indication que c'était la première tentative de la session ou non. Elles nous servent à repérer les appareils sur lesquels le jeu ne tourne pas bien. Ce sont des chiffres sur le jeu, pas sur vous : ils ne sont envoyés que tant que les statistiques sont activées, comme les autres, et ils portent le même identifiant aléatoire ;
- des événements de la boutique : à chaque rénovation achetée, la pièce (1 à 8), le numéro de la tâche (1 à 40), le prix en étoiles (2 à 7), le nombre de niveaux gagnés à ce moment, le nombre d'étoiles qui vous restent et le nombre de pièces payées ; au moment où la boutique est terminée, ce qui l'a terminée (un achat ou une victoire) et le nombre total d'étoiles gagnées. Une rénovation achetée pendant que les statistiques sont désactivées n'est jamais envoyée après coup ;
- des événements sur les pièces, les vies et les portants : chaque gain ou dépense de pièces (l'origine ou la raison : victoire, caisse des boutiques, rénovation, vie, annulation, portant, vidéo récompensée, achat d'un paquet de pièces avec le nom du paquet ; le montant ; le numéro et la tranche de difficulté du niveau en cours, quand il y en a un), chaque fois que vous n'avez pas assez de pièces pour une dépense (laquelle, et le nombre de pièces qui manquent), chaque vie perdue (vies restantes) et chaque vie gagnée (avec des pièces ou avec une vidéo, vies après le gain), chaque portant gagné (l'origine et le nombre en réserve) et chaque portant utilisé (le niveau, sa tranche de difficulté, le numéro de la tentative et le nombre restant) ;
- des événements sur les publicités : pour les vidéos récompensées (section 6), l'emplacement de l'offre affichée (avec le rang du niveau ou de cet affichage dans la session : premier, deuxième, troisième ou plus), l'offre acceptée, l'échec d'une vidéo ou d'une publicité plein écran, l'affichage d'une publicité plein écran (avec le numéro du niveau gagné juste avant), et le fait qu'une vidéo a été retenue parce qu'elle n'est pas encore ouverte (au plus une fois par session et par emplacement) ; une fois par lancement, votre groupe d'essai pour les publicités plein écran (« ads » ou « control »). La fin d'une vidéo récompensée (regardée jusqu'à la récompense ou fermée avant), avec son emplacement et le numéro du niveau affiché. Quand une publicité s'affiche, le montant qu'elle nous rapporte, estimé par Google, avec sa devise, la précision de l'estimation, son emplacement et le numéro du niveau ;
- des événements sur la notification de caisse pleine (section 3) : votre réponse (oui, non, ou oui mais refusée par Android) et l'endroit où vous l'avez donnée (la question sur la carte ou les réglages) ; quand vous quittez le jeu avec une notification prévue, dans combien de minutes elle est prévue ; à votre retour après l'heure prévue, le nombre de minutes écoulées depuis cette heure ; si vous avez ouvert le jeu en touchant la notification, ce même nombre de minutes ;
- un identifiant aléatoire (de la forme A1B2-C3D4-E5F6) que le jeu crée lui-même et garde sur votre appareil ; il ne vient ni de votre appareil, ni de votre compte, ni d'un identifiant publicitaire. C'est celui qu'affiche le menu « Confidentialité ». PostHog le reçoit comme identifiant de l'appareil, sous deux noms techniques qui portent la même valeur. Si vous désactivez les statistiques, il reste sur l'appareil et n'est plus envoyé. Il n'est jamais envoyé à Google, et l'identifiant publicitaire d'Android n'est jamais envoyé à PostHog ;
- des informations techniques sur votre appareil, que la bibliothèque PostHog ajoute à chaque événement : le système et sa version (Android), le navigateur et sa version (ceux du composant WebView qui affiche le jeu), le type d'appareil et son modèle tels que l'indique le navigateur (ils peuvent être réduits à une valeur générique), la langue du navigateur, la largeur et la hauteur de l'écran et de la zone où le jeu s'affiche (valeurs exactes), l'heure de l'appareil, un identifiant de session et un identifiant de fenêtre tirés au hasard, un numéro tiré au hasard pour chaque événement, et la version de la bibliothèque. Le jeu ajoute lui-même à chaque événement un code court et le numéro de la version du jeu installée (les mêmes pour tous les joueurs de cette version), votre groupe d'essai pour les publicités plein écran (« ads » ou « control ») et la source de l'installation (ci-dessous). Le jeu retire de ces envois l'adresse de la page, le fuseau horaire et la chaîne complète d'identification du navigateur. Un événement distinct, envoyé seulement tant que les statistiques sont activées, ajoute des dimensions d'affichage arrondies : la hauteur de l'écran, deux hauteurs de la zone où s'affiche le jeu (celle de l'élément qui contient le jeu et celle de la fenêtre), un seul nombre pour les marges de sécurité que l'appareil signale en haut et en bas de l'écran (zéro s'il n'en signale pas), additionnées, et un classement de la version du composant WebView : inférieure à 140, supérieure ou égale à 140, ou inconnue. Chaque nombre est arrondi à la dizaine de points la plus proche. Cet événement est envoyé une fois à chaque démarrage du jeu tant que les statistiques sont activées, et de nouveau si vous les désactivez puis les réactivez. Ces informations, rapprochées de l'identifiant aléatoire, peuvent suffire à distinguer un appareil parmi d'autres ; nous ne les utilisons pas pour identifier une personne. Les envois ne comportent ni nom, ni e-mail, ni identifiant publicitaire, ni identifiant matériel ;
- votre pays et votre continent, que PostHog déduit de l'adresse IP de votre appareil. Le jeu ne met pas votre adresse IP dans le contenu des envois ; le serveur de PostHog la reçoit avec chaque requête, comme tout serveur reçoit l'adresse de celui qui le contacte, avec les en-têtes techniques de la requête (navigateur et langue). Dans notre projet PostHog, l'adresse IP n'est pas conservée (réglage « Discard client IP data » activé le 23/12/2026), et une règle retire des événements la ville, les coordonnées, le code postal, les subdivisions, le fuseau horaire et le rayon de précision que PostHog déduit de l'adresse : nous ne conservons aucune position précise. Nous conservons le pays et le continent, qui sont des informations grossières.

**La source de l'installation.** Sur Android, tant que les statistiques sont activées, le jeu demande à Google Play, par son service « Install Referrer », d'où vient l'installation, et en tire un seul mot : publicité Google, recherche dans Google Play, autre ou inconnue. La réponse de Google Play peut contenir un identifiant du clic sur une annonce : le jeu ne le garde pas et ne l'envoie pas. Seul le mot est gardé sur l'appareil et envoyé à PostHog, pas à Firebase. Si vous désactivez les statistiques, il est effacé de l'appareil.

Ces envois passent par une connexion chiffrée (HTTPS) vers un seul serveur, eu.i.posthog.com. Les statistiques décrites dans cette section ne vont qu'à ce serveur ; un petit nombre d'événements part aussi à Google (section 5). La bibliothèque PostHog n'enregistre ni votre écran, ni vos touchers, ni de profil, et ne charge aucun script d'un autre serveur. Les publicités (section 6) et les achats (section 7) passent par Google, séparément.

Nous utilisons ces informations pour une seule finalité : comprendre comment le jeu est utilisé, corriger les niveaux trop difficiles ou injustes, régler l'économie du jeu (pièces, vies, offres), améliorer le jeu et savoir si nos propres annonces amènent des joueurs. Nous ne les utilisons pas pour vous identifier, vous contacter ou vous montrer des publicités ciblées. Ce qui part à Google, et pourquoi, est décrit à la section 5.

Base légale : notre intérêt légitime à comprendre comment le jeu est utilisé et à l'améliorer (article 6, paragraphe 1, point f, du RGPD). Vous pouvez vous y opposer à tout moment, sans vous justifier, en désactivant les statistiques dans le menu « Confidentialité » du jeu ; l'envoi s'arrête aussitôt et ce que PostHog avait gardé sur l'appareil est effacé. Deux limites. D'abord, la bibliothèque peut réécrire son identifiant aléatoire sur l'appareil jusqu'au lancement suivant du jeu ; il est alors effacé, sans que vous ayez à faire quoi que ce soit. Ensuite, si le réseau a refusé un envoi juste avant la désactivation, une file de reprise peut le rejouer : quelques reprises, de plus en plus espacées, gardées en mémoire seulement et perdues quand le jeu est fermé ; ce sont des événements déjà capturés pendant que les statistiques étaient activées. Ce choix est séparé de celui des publicités (section 6).

### 5. PostHog et Google Firebase Analytics

PostHog est le prestataire qui héberge ces données pour nous. Son avis de confidentialité : <https://posthog.com/privacy>. Notre projet PostHog est hébergé dans l'Union européenne.

PostHog est une société américaine : des transferts hors de l'Espace économique européen ne sont pas exclus, par exemple pour son support. Pour en savoir plus, voyez l'avis de confidentialité de PostHog.

**Google Firebase Analytics.** Tant que les statistiques sont activées, le jeu envoie aussi quelques événements à Google Firebase Analytics : niveau commencé, niveau gagné ou perdu (numéro du niveau, tranche de difficulté, numéro de la tentative et, à la fin, nombre de coups, durée, aides utilisées et façon dont la défaite est arrivée), et victoire du niveau 2. Google y ajoute de lui-même la première ouverture du jeu, les sessions, les écrans vus, les achats faits dans le jeu (produit et prix), des informations techniques sur l'appareil et sur l'application, une zone approximative et un identifiant propre à l'installation. L'identifiant aléatoire affiché dans le menu « Confidentialité » n'est pas envoyé à Firebase.

Nous faisons de la publicité pour le jeu avec Google Ads. Ces événements nous disent si nos annonces amènent des joueurs qui jouent vraiment, et aident Google à mieux diffuser ces annonces. Google ne peut les utiliser pour cela, avec l'identifiant publicitaire d'Android, que si vous l'avez accepté dans le formulaire sur les publicités (section 6), là où il est requis : si vous refusez, ou tant que vous n'avez pas répondu, cet usage reste fermé. Nous n'autorisons pas Google à s'en servir pour personnaliser des publicités.

Base légale : pour comprendre l'usage du jeu, la même que pour les autres statistiques (section 4) ; pour mesurer et diffuser nos annonces, votre consentement, là où le formulaire est requis.

**AdMob et Firebase.** Le jeu est relié à Firebase dans AdMob. Google partage donc les données Firebase Analytics du jeu avec AdMob et les rapproche des revenus des publicités (section 6). Nous nous en servons pour mesurer et améliorer ce que rapporte le jeu.

L'interrupteur « Envoyer des statistiques d'usage » arrête PostHog et Firebase ensemble. Google traite les données de Firebase selon ses règles (<https://policies.google.com/privacy>) et peut le faire hors de l'Espace économique européen.

### 6. Les publicités (Google AdMob)

Le jeu affiche des publicités fournies par Google AdMob, de deux sortes :

- des vidéos récompensées, que vous choisissez de lancer : doubler les pièces gagnées après une victoire ou celles de la caisse de vos boutiques, regagner une vie, gagner des pièces ou un portant ;
- des publicités plein écran, qui s'affichent d'elles-mêmes entre deux niveaux, sans récompense.

**Quand.**

- Les vidéos qui donnent ou doublent des pièces sont proposées après votre première rénovation. Les autres vidéos récompensées (une vie, un portant) ne sont proposées qu'après avoir gagné le niveau 14 et vu l'écran de la porte.
- Les publicités plein écran peuvent s'afficher à partir du niveau 5 : quand vous quittez l'écran de victoire de votre première victoire à partir de ce niveau, puis toutes les trois victoires. Elles ne s'affichent ni pendant un niveau, ni après une défaite, ni juste après une vidéo de doublement. Une partie des joueurs, tirée au hasard à l'installation (groupe « control », environ un sur cinq), n'en voit aucune.
- Pour les préparer, le composant publicitaire de Google (Google Mobile Ads) peut démarrer et charger une publicité dès le lancement du jeu, avant le niveau 5. Là où un formulaire de choix est requis, il ne démarre jamais avant votre réponse.

**Votre choix.**

- Au lancement, le jeu demande à Google, par son composant de consentement (User Messaging Platform), si un formulaire de choix est requis pour vous. Cette demande contacte Google à chaque lancement, même si vous n'avez pas encore vu de publicité.
- Si Google exige ce formulaire (c'est le cas, selon Google, dans l'Espace économique européen, au Royaume-Uni et en Suisse), le jeu l'affiche une fois lancé, avant toute publicité. Rien n'est coché d'avance, et ce choix est séparé de celui des statistiques.
- Si vous refusez, le jeu reste jouable et transmet votre refus à Google. Le jeu peut encore demander des publicités : Google n'en fournit alors que si ses règles le permettent après un refus (Google les appelle « annonces limitées »), et elles ne sont pas personnalisées. Vous pouvez donc encore voir des publicités plein écran et des boutons de vidéo. Si vous acceptez que Google stocke ou lise des informations sur votre appareil sans accepter la personnalisation, les publicités que vous voyez ne sont pas personnalisées ; elles ne reposent pas sur ce que vous avez fait avant. Ce que Google permet exactement selon vos réponses est décrit dans son formulaire.
- Là où Google n'exige pas de formulaire, aucun formulaire n'est affiché et les publicités peuvent être personnalisées, selon les règles de Google.
- Vous pouvez changer ce choix dans le menu « Confidentialité » du jeu, avec le bouton « Gérer mes choix de confidentialité » ; il n'apparaît que si vous avez répondu à un formulaire. Vous pouvez aussi réinitialiser ou supprimer l'identifiant publicitaire dans les réglages d'Android.
- Base légale : là où le formulaire est requis, votre consentement, donné séparément de celui des statistiques.

**Ce que Google collecte par son composant.**

| Donnée | Ce que c'est |
|---|---|
| Adresse IP | Elle peut servir à estimer la zone générale de votre appareil |
| Interactions avec le produit | Lancement du jeu, touchers, vues de vidéos |
| Diagnostics | Journaux de plantage, temps de lancement, consommation d'énergie |
| Identifiants | Identifiant publicitaire Android, identifiant d'ensemble d'applications (app set ID) |

Source : page de Google « Google Play data disclosure » du composant (version 25.5.0), lue le 30/11/2026. Selon cette page, les finalités sont la publicité, l'analyse et la prévention de la fraude, et les données sont chiffrées pendant leur transport. Le jeu déclare l'autorisation d'accès à l'identifiant publicitaire (Android 13 et plus) pour que ce composant puisse le lire.

Pour l'affichage des publicités, Google est un responsable de traitement distinct de nous, pas notre sous-traitant : ses conditions sont ici, <https://business.safety.google/adscontrollerterms/>. Nous ne recevons ni ne gardons les données que ce composant envoie à Google. Le jeu n'ajoute aucune information à la demande de publicité : ni identifiant du jeu, ni profil, ni ciblage de notre part.

**Combien de temps Google garde ces données.** Selon la page « AdMob » de Google (<https://support.google.com/admob/answer/7665968>), les adresses IP des journaux sont anonymisées au bout de 9 mois et l'identifiant publicitaire ou les cookies au bout de 18 mois ; les données de prévention de la fraude peuvent être gardées plus longtemps. Google peut traiter ces données hors de l'Espace économique européen, selon ses règles de confidentialité (<https://policies.google.com/privacy>).

### 7. Les achats (Google Play)

Vous pouvez acheter des paquets de pièces, dont une offre de premier achat, avec la facturation Google Play. Aucun paquet n'est proposé avant l'écran de la porte du niveau 14. Le jeu peut aussi proposer, en un seul achat, de retirer les publicités plein écran ; les vidéos que vous choisissez contre une récompense restent. Le jeu garde alors ce droit sur l'appareil et le retrouve auprès de Google Play après une réinstallation. Le paiement est traité par Google Play : nous ne recevons ni votre numéro de carte, ni vos moyens de paiement. Le prix est celui qu'affiche Google Play dans votre devise.

Ce que le jeu lit auprès de Google Play : la liste et les prix des produits, l'issue de votre achat et vos achats non terminés (pour les créditer après une panne, une reprise ou une réinstallation) ; le jeu interroge Google Play à chaque lancement, puis au retour au premier plan à intervalle espacé. Le jeu garde sur l'appareil le jeton d'achat le temps de finir l'achat (voir la section 3) et le journal de vos mouvements de pièces. Le jeu n'a pas de serveur : nous ne recevons de l'achat que les informations de commande que Google Play met à la disposition de l'éditeur. Tant que les statistiques sont activées, le jeu envoie à PostHog le nom du paquet acheté et le nombre de pièces (section 4), et, pour le retrait des publicités, le fait qu'il a été acheté.

Les remboursements sont traités par Google Play selon sa politique. Google Play garde les données de vos achats selon les règles de confidentialité de Google (<https://policies.google.com/privacy>). Les vies et les aides se paient en pièces ; le jeu ne vend que des paquets de pièces et le retrait des publicités plein écran.

### 8. Durée de conservation

Les événements envoyés à PostHog ne sont pas conservés au-delà de ce qui est nécessaire à l'analyse du jeu. L'adresse IP n'est pas conservée dans notre projet (section 4). Les événements sur les pièces, les vies et les publicités suivent la même durée. Les événements envoyés à Firebase sont gardés 2 mois dans Google Analytics, et les données rattachées à l'identifiant de votre installation 14 mois après votre dernière activité ; des totaux qui ne désignent personne peuvent être gardés plus longtemps. Pour les autres données de Google (publicités et achats), voir les sections 6 et 7. Sur votre appareil, les données restent jusqu'à ce que vous les effaciez ou désinstalliez le jeu.

### 9. Vos droits

Vous pouvez demander l'accès à vos données, leur rectification, leur effacement, la limitation ou l'opposition au traitement, et la portabilité. Vous pouvez désactiver les statistiques à tout moment dans le jeu, et retirer votre consentement aux publicités (section 6), sans effet sur ce qui a été fait avant.

Pour exercer vos droits sur les statistiques, écrivez-nous à arnaud.villani@gmail.com en indiquant l'identifiant affiché dans le menu « Confidentialité » du jeu : sans lui, nous ne pouvons pas retrouver vos données, car nous ne connaissons ni votre nom ni votre e-mail. Nous répondons dans un délai d'un mois. Avec cet identifiant, nous retrouvons et supprimons les événements qui le portent dans notre projet PostHog. Il ne permet pas de retrouver ceux envoyés à Firebase, qui ne le portent pas : pour arrêter cet envoi, désactivez les statistiques.

Pour les publicités, nous ne connaissons pas votre identifiant publicitaire et nous ne pouvons pas retrouver vos données chez Google. Vous pouvez réinitialiser ou supprimer cet identifiant dans les réglages d'Android, et changer votre choix dans le jeu (section 6). Pour exercer vos droits auprès de Google, pour les publicités comme pour les achats faits avec Google Play : <https://myaccount.google.com> et <https://policies.google.com/privacy>.

Vous pouvez aussi saisir l'autorité de protection des données de votre pays ; en France, la CNIL (<https://www.cnil.fr>).

### 10. Âge

Runway Sort s'adresse aux personnes de 18 ans et plus. Le jeu ne demande pas votre âge et ne pose aucune étiquette d'âge sur les publicités. Nous ne collectons pas sciemment de données sur les personnes de moins de 18 ans. Si vous pensez que les statistiques d'un mineur ont été envoyées ou qu'un mineur a accepté des publicités personnalisées, écrivez-nous : nous supprimerons ses événements ou transmettrons la demande à Google et nous vous répondrons.

### 11. Modifications

Si nous changeons les données collectées ou leur usage, nous mettons cette page à jour, nous modifions la date ci-dessus et nous redemandons votre accord dans le jeu si la loi l'exige.

Ce texte décrit nos pratiques ; il ne constitue pas un conseil juridique.

---

<a id="english"></a>

## Runway Sort privacy policy

Last updated: 30 December 2026

What changes: usage statistics are on by default, with no question on first launch; you can turn them off at any time in the game's "Privacy" menu, and a refusal already given is kept. The game now shows full-screen ads between levels, from level 5 (section 6). It can also tell you when the till of your boutiques is full, if you accept (section 3). A few game events also go to Google Firebase Analytics, to measure and better deliver our ads; the same switch stops them (section 5). The game also reads from Google Play where its installation comes from (Google ad, search or other) and sends only that word to PostHog (section 4). The statistics also say a little more about the level in play and the end of ads (section 4). Firebase Analytics data is now linked to AdMob, with ad revenue (section 5). One one-time purchase is added: removing the full-screen ads (section 7).

### 1. Who we are

Runway Sort is an Android game published by Arnaud Villani. Postal address: on request. For any question about your data: arnaud.villani@gmail.com. We are the controller of the statistics described in section 4. For ads (section 6), Google is responsible for its own processing.

### 2. What the game does not do

- No account, no sign-in: we do not ask for your name, e-mail or a password.
- No sale of your data. Google itself processes, for its own account, the data of its ads (section 6).
- No profile of you, no recording of your screen or of your taps, no targeted advertising based on the statistics.
- No access to your contacts, photos, files, microphone, camera or precise location.
- No card number: payment is handled by Google Play (section 7).

### 3. What stays on your device

The game stores your progress (unlocked levels), your best results, your stars and your renovations on your device. It also keeps your coins and the log of their movements (earnings, spending, purchases, with the date), your lives and the time they refill, your help items in stock (undos and racks), the till of your boutiques, the number of coin videos watched that day, your settings (music, effects, vibration, language), your choice about statistics, your answer to the notification question and the time of the last one planned, the number of mini-game plays, the help screens already seen and a test group for full-screen ads ("ads" or "control"), drawn at random and kept on the device, the number of wins since the last of these ads, the number of the day of your last launch (a plain day number, to know whether you come back), while statistics are on, a word saying where the installation comes from (section 4) and, only while statistics are on, the level in progress (its number, its difficulty band, the number of moves and the duration) until you have finished it or left it for the map. During a purchase, the game keeps the purchase token given by Google Play, long enough to finish the purchase with Google, then erases it.

**Notifications.** The game can tell you when the till of your boutiques is full. It asks you first, and nothing is planned until you say yes; you can change your mind in the game settings or in those of Android. These notifications are created by your phone: they go through no server.

These records stay on your device, but while statistics are on, the events of section 4 repeat part of them (number of unlocked levels, moves and duration of each game, coin and life movements). Your coin balance is not sent as a number (at the start of each level, only a word saying which range it is in is sent), but its movements are: it can be found by subtracting spending from earnings. Coins are only used in the game; if you clear the game's data or uninstall it, you lose them, even bought ones.

Local data is erased when you uninstall the game or clear its data in Android settings; this does not erase what was already sent to PostHog (section 8).

### 4. Usage statistics (on by default)

Usage statistics are on by default: the game does not ask you a question on first launch. You can turn them off at any time with the "Send usage statistics" switch in the "Privacy" menu. Once they are off, no statistics are recorded or sent, and the game works the same way. If you refused them in an earlier version of the game, they stay off.

While statistics are on, the game sends the following to our provider PostHog:

- game events: session start (with the number of unlocked levels, a word saying whether it is your first launch or a return and, for a return on another day, a range of the number of days since your last launch: 1, 2 to 3, 4 to 7 or 8 and more), level started, level won or lost (level number, difficulty band of the level, number of moves, duration, help used; at the start of the level, the range of your coin balance: none, under 50, 50 to 199, or 200 and more; for a loss, the number of racks finished and left, and how it happened: board blocked, retry, or back to the map in the middle of the level), level left in the middle of a game (level number, difficulty band, retry or back to the map, number of moves played, duration), level left open when the game was closed in the middle of a game (sent at the next launch, with its number, its difficulty band, the number of moves and the duration), tutorial steps, attempt number, steps before the first level (with, for each, the time since the previous step and since the game was launched, in milliseconds, and, if you leave the game before the end of these steps, the last step and the screen shown), settings changed (music, effects or vibration, with the new value), help screens opened and tips shown (with the time since the game was launched, in milliseconds); each event carries your device's clock time and a randomly drawn session identifier;
- a summary each time the game goes to the background: the number of seconds spent in the foreground since the launch or the last return, the number of levels won in that time (none, one, two or three, four or more) and the screen shown (the introduction, the map, a level, the win, the loss or a boutique room page); if a level is in progress, its number, the number of moves played and the number of racks finished and left; and the smoothness measures of that stretch (median time to draw a frame, time of the slowest frames, number of slow frames). It is only counted in memory and is not kept on the device;
- smoothness measures, at the end of each attempt, won or lost: the level number (the same as in the other events), the median time to draw a frame, the time of the slowest frames (95th percentile), the number of slow frames, and whether it was the first attempt of the session or not. They help us spot devices on which the game does not run well. They are figures about the game, not about you: they are sent only while statistics are on, like the other statistics, and they carry the same random identifier;
- boutique events: for each renovation bought, the room (1 to 8), the task number (1 to 40), the price in stars (2 to 7), the number of levels won at that moment, the number of stars you have left and the number of coins paid; when the boutique is finished, what finished it (a purchase or a win) and the total number of stars earned. A renovation bought while statistics are off is never sent afterwards;
- coin, life and rack events: each coin earning or spending (the source or reason: win, till of the boutiques, renovation, life, undo, rack, rewarded video, purchase of a coin pack with the pack name; the amount; the number and difficulty band of the current level, when there is one), each time you do not have enough coins for a spend (which one, and how many coins are missing), each life lost (lives left) and each life gained (with coins or with a video, lives after the gain), each rack gained (the source and the number in stock) and each rack used (the level, its difficulty band, the attempt number and the number left);
- ad events: for the rewarded videos (section 6), the place of the offer shown (with the rank of the level or of that display in the session: first, second, third or more), the offer accepted, a video or a full-screen ad that failed, a full-screen ad shown (with the number of the level won just before), and the fact that a video was held back because it is not open yet (at most once per session and slot); once per launch, your test group for full-screen ads ("ads" or "control"). The end of a rewarded video (watched to the reward or closed before), with its place and the number of the level on screen. When an ad is shown, the amount it earns us, as estimated by Google, with its currency, the precision of the estimate, its place and the level number;
- events about the full till notification (section 3): your answer (yes, no, or yes but refused by Android) and where you gave it (the question on the map or the settings); when you leave the game with a notification planned, in how many minutes it is planned; when you come back after the planned time, the number of minutes since that time; if you opened the game by tapping the notification, that same number of minutes;
- a random identifier (of the form A1B2-C3D4-E5F6) that the game creates itself and keeps on your device; it comes neither from your device, nor from an account, nor from an advertising identifier. It is the one shown in the "Privacy" menu. PostHog receives it as the device identifier, under two technical names that carry the same value. If you turn statistics off, it stays on the device and is no longer sent. It is never sent to Google, and Android's advertising identifier is never sent to PostHog;
- technical information about your device, which the PostHog library adds to every event: the system and its version (Android), the browser and its version (those of the WebView component that displays the game), the device type and its model as the browser reports them (they may be reduced to a generic value), the browser language, the width and height of the screen and of the area where the game is displayed (exact values), the device's clock time, a session identifier and a window identifier drawn at random, a number drawn at random for each event, and the library version. The game itself adds to every event a short code and the version number of the installed game (the same for every player of that version), your test group for full-screen ads ("ads" or "control") and the source of the installation (below). The game removes from these requests the page address, the time zone and the full identification string of the browser. A separate event, sent only while statistics are on, adds rounded display dimensions: the height of the screen, two heights of the area where the game is displayed (that of the element that holds the game and that of the window), one single number for the safe-area margins the device reports at the top and bottom of the screen (zero if it reports none), added together, and a bucket for the version of the WebView component: below 140, 140 or above, or unknown. Each number is rounded to the nearest ten points. This event is sent once at each start of the game while statistics are on, and again if you turn them off and then on again. This information, taken together with the random identifier, may be enough to tell one device apart from others; we do not use it to identify a person. The requests hold no name, no e-mail, no advertising identifier and no hardware identifier;
- your country and continent, which PostHog infers from your device's IP address. The game does not put your IP address in the content of its requests; PostHog's server receives it with every request, as any server receives the address of whoever contacts it, together with the technical headers of the request (browser and language). In our PostHog project, the IP address is not kept ("Discard client IP data" setting switched on on 23 December 2026), and a rule removes from the events the city, the coordinates, the postal code, the subdivisions, the time zone and the accuracy radius that PostHog infers from the address: we keep no precise location. We keep the country and the continent, which are coarse information.

**Source of the installation.** On Android, while statistics are on, the game asks Google Play, through its "Install Referrer" service, where the installation comes from, and turns the answer into a single word: Google ad, search on Google Play, other or unknown. Google Play's answer may contain an identifier of the click on an ad: the game neither keeps nor sends it. Only the word is kept on the device and sent to PostHog, not to Firebase. If you turn statistics off, it is erased from the device.

Data is sent over an encrypted connection (HTTPS) to a single server, eu.i.posthog.com. The statistics described in this section go only to this server; a small number of events also goes to Google (section 5). The PostHog library records neither your screen, nor your taps, nor a profile, and loads no script from another server. Ads (section 6) and purchases (section 7) go through Google, separately.

We use this information for one purpose: to understand how the game is used, fix levels that are too hard or unfair, tune the game's economy (coins, lives, offers), improve the game and know whether our own ads bring players. We do not use it to identify you, contact you or show you targeted ads. What goes to Google, and why, is described in section 5.

Legal basis: our legitimate interest in understanding how the game is used and improving it (Article 6(1)(f) GDPR). You can object at any time, without giving a reason, by turning statistics off in the game's "Privacy" menu; sending stops immediately and what PostHog had kept on the device is erased. Two limits. First, the library may write its random identifier back on the device until the game is next launched; it is then erased, without you having to do anything. Second, if the network refused a request just before you turned statistics off, a replay queue may replay it: a few retries, more and more spaced out, kept in memory only and lost when the game is closed; these are events already captured while statistics were on. This choice is separate from the one about ads (section 6).

### 5. PostHog and Google Firebase Analytics

PostHog is the provider that hosts this data for us. Its privacy notice: <https://posthog.com/privacy>. Our PostHog project is hosted in the European Union.

PostHog is a US company: transfers outside the European Economic Area are not ruled out, for example for its support. To learn more, see PostHog's privacy notice.

**Google Firebase Analytics.** While statistics are on, the game also sends a few events to Google Firebase Analytics: level started, level won or lost (level number, difficulty band, attempt number and, at the end, number of moves, duration, aids used and how the loss happened), and the win of level 2. Google adds by itself the first opening of the game, sessions, screens viewed, purchases made in the game (product and price), technical information about the device and the app, an approximate area and an identifier specific to the installation. The random identifier shown in the "Privacy" menu is not sent to Firebase.

We advertise the game with Google Ads. These events tell us whether our ads bring players who really play, and help Google deliver those ads better. Google can use them for this, with Android's advertising identifier, only if you agreed to it in the ads form (section 6), where that form is required: if you refuse, or until you have answered, this use stays closed. We do not allow Google to use them to personalise ads.

Legal basis: to understand how the game is used, the same as for the other statistics (section 4); to measure and deliver our ads, your consent, where the form is required.

**AdMob and Firebase.** The game is linked to Firebase in AdMob. Google therefore shares the game's Firebase Analytics data with AdMob and brings it together with ad revenue (section 6). We use this to measure and improve what the game earns.

The "Send usage statistics" switch stops PostHog and Firebase together. Google handles Firebase data under its own rules (<https://policies.google.com/privacy>) and may do so outside the European Economic Area.

### 6. Ads (Google AdMob)

The game shows ads provided by Google AdMob, of two kinds:

- rewarded videos, which you choose to start: doubling the coins won after a win or those of the till of your boutiques, getting a life back, earning coins or a rack;
- full-screen ads, which appear by themselves between levels, with no reward.

**When.**

- The videos that give or double coins are offered after your first renovation. The other rewarded videos (a life, a rack) are offered only after you have won level 14 and seen the door screen.
- Full-screen ads can appear from level 5: when you leave the win screen of your first win from that level on, then every three wins. They do not appear during a level, after a loss, or right after a doubling video. Some players, drawn at random at install ("control" group, about one in five), see none.
- To prepare them, Google's ad component (Google Mobile Ads) may start and load an ad as soon as the game is launched, before level 5. Where a choice form is required, it never starts before you have answered.

**Your choice.**

- At launch, the game asks Google, through its consent component (User Messaging Platform), whether a choice form is required for you. This request contacts Google at every launch, even if you have not yet seen an ad.
- If Google requires that form (according to Google, this is the case in the European Economic Area, the United Kingdom and Switzerland), the game shows it once it has started, before any ad. Nothing is pre-ticked, and this choice is separate from the one about statistics.
- If you refuse, the game stays playable and passes your refusal to Google. The game may still request ads: Google then provides some only if its rules allow it after a refusal (Google calls them "limited ads"), and they are not personalised. You may therefore still see full-screen ads and video buttons. If you allow Google to store or read information on your device without accepting personalisation, the ads you see are not personalised; they are not based on what you did before. What Google allows exactly depending on your answers is described in its form.
- Where Google does not require a form, no form is shown and ads may be personalised, under Google's rules.
- You can change this choice in the game's "Privacy" menu, with the "Manage my privacy choices" button; it appears only if you have answered a form. You can also reset or delete the advertising identifier in Android settings.
- Legal basis: where the form is required, your consent, given separately from the one for statistics.

**What Google collects through its component.**

| Data | What it is |
|---|---|
| IP address | It may be used to estimate the general area of your device |
| Product interactions | Game launch, taps, video views |
| Diagnostics | Crash logs, launch time, power consumption |
| Identifiers | Android advertising ID, app set ID |

Source: Google's "Google Play data disclosure" page for the component (version 25.5.0), read on 30 November 2026. According to that page, the purposes are advertising, analytics and fraud prevention, and the data is encrypted in transit. The game declares the permission to access the advertising identifier (Android 13 and up) so that this component can read it.

For displaying ads, Google is a controller separate from us, not our processor: its terms are here, <https://business.safety.google/adscontrollerterms/>. We neither receive nor keep the data this component sends to Google. The game adds no information to the ad request: no game identifier, no profile and no targeting from us.

**How long Google keeps this data.** According to Google's "AdMob" page (<https://support.google.com/admob/answer/7665968>), IP addresses in logs are anonymised after 9 months and the advertising identifier or cookies after 18 months; fraud-prevention data may be kept longer. Google may process this data outside the European Economic Area, under its privacy policy (<https://policies.google.com/privacy>).

### 7. Purchases (Google Play)

You can buy coin packs, including a first-purchase offer, with Google Play Billing. No pack is offered before the level 14 door screen. The game may also offer, as a single purchase, to remove the full-screen ads; the videos you choose for a reward stay. The game then keeps this right on the device and finds it again with Google Play after a reinstall. Payment is handled by Google Play: we receive neither your card number nor your payment methods. The price is the one Google Play shows in your currency.

What the game reads from Google Play: the list and prices of the products, the outcome of your purchase and your unfinished purchases (to credit them after a crash, a resume or a reinstall); the game queries Google Play at every launch, then on returning to the foreground at spaced intervals. The game keeps the purchase token on the device while the purchase is finished (see section 3), and the log of your coin movements. The game has no server: we receive from a purchase only the order information that Google Play makes available to the publisher. While statistics are on, the game sends PostHog the name of the pack bought and the number of coins (section 4), and, for the removal of ads, the fact that it was bought.

Refunds are handled by Google Play under its policy. Google Play keeps your purchase data under Google's privacy policy (<https://policies.google.com/privacy>). Lives and help items are paid for in coins; the game sells only coin packs and the removal of full-screen ads.

### 8. How long data is kept

Events sent to PostHog are not kept beyond what is needed to analyse the game. The IP address is not kept in our project (section 4). The coin, life and ad events follow the same period. Events sent to Firebase are kept for 2 months in Google Analytics, and the data tied to your installation's identifier for 14 months after your last activity; totals that identify no one may be kept longer. For Google's other data (ads and purchases), see sections 6 and 7. On your device, data stays until you clear it or uninstall the game.

### 9. Your rights

You can ask for access to your data, its correction or erasure, restriction of or objection to its processing, and portability. You can turn statistics off at any time in the game, and withdraw your consent to ads (section 6), without affecting what was done before.

To exercise your rights over the statistics, write to arnaud.villani@gmail.com and include the identifier shown in the game's "Privacy" menu: without it we cannot find your data, because we know neither your name nor your e-mail. We answer within one month. With that identifier, we find and delete the events that carry it in our PostHog project. It cannot be used to find those sent to Firebase, which do not carry it: to stop that sending, turn statistics off.

For ads, we do not know your advertising identifier and cannot find your data at Google. You can reset or delete that identifier in Android settings, and change your choice in the game (section 6). To exercise your rights with Google, for ads as for purchases made with Google Play: <https://myaccount.google.com> and <https://policies.google.com/privacy>.

You can also lodge a complaint with the data protection authority of your country; in France, the CNIL (<https://www.cnil.fr>).

### 10. Age

Runway Sort is for people aged 18 and over. The game does not ask your age and sets no age label on ads. We do not knowingly collect data about people under 18. If you think a minor's statistics were sent or a minor accepted personalised ads, write to us: we will delete their events or pass the request on to Google and answer you.

### 11. Changes

If we change the data we collect or how we use it, we update this page, change the date above and, where the law requires it, ask for your consent again in the game.

This text describes our practices; it is not legal advice.
