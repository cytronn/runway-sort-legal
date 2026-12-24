---
layout: default
title: Runway Sort, politique de confidentialité / privacy policy
---

# Runway Sort: politique de confidentialité / privacy policy

[Français](#francais) · [English](#english)

<a id="francais"></a>

## Politique de confidentialité de Runway Sort

Dernière mise à jour : 23 décembre 2026

Ce qui change : les statistiques que vous acceptez sont traitées par PostHog, hébergé dans l'Union européenne, à la place de GameAnalytics. Le jeu envoie maintenant aussi la langue de l'appareil, la taille de son écran, son modèle et son heure, et le serveur reçoit l'adresse IP de l'appareil, qu'il ne conserve pas. Rien ne change pour les publicités (Google AdMob) ni pour les achats (Google Play).

### 1. Qui nous sommes

Runway Sort est un jeu pour Android édité par Arnaud Villani. Adresse postale : sur demande. Pour toute question sur vos données : arnaud.villani@gmail.com. Nous sommes responsables du traitement des statistiques décrites à la section 4. Pour les publicités (section 6), Google est responsable de ses propres traitements.

### 2. Ce que le jeu ne fait pas

- Pas de compte, pas de connexion : nous ne vous demandons ni nom, ni e-mail, ni mot de passe.
- Pas de vente de vos données. Google traite lui-même, pour son propre compte, les données de ses publicités (section 6).
- Pas de profil de joueur, pas d'enregistrement de votre écran ni de vos touchers, pas de publicité ciblée à partir des statistiques.
- Pas d'accès à vos contacts, vos photos, vos fichiers, votre micro, votre caméra ni votre position précise.
- Pas de numéro de carte bancaire : le paiement est traité par Google Play (section 7).

### 3. Ce qui reste sur votre appareil

Le jeu enregistre sur votre appareil votre progression (niveaux débloqués), vos meilleurs résultats, vos étoiles et vos rénovations. Il garde aussi vos pièces et le journal de leurs mouvements (gains, dépenses, achats, avec la date), vos vies et l'heure de leur recharge, le nombre de vidéos de pièces vues le jour même, votre réglage du son, le nombre de parties de mini-jeu, les écrans d'aide déjà vus et un groupe d'essai pour les publicités plein écran (« ads » ou « control »), tiré au hasard et gardé sur l'appareil, le numéro du jour de votre dernier lancement (un simple numéro de jour, pour savoir si vous revenez) et, seulement si vous avez accepté les statistiques, la tranche de difficulté du niveau en cours (un mot) tant que vous ne l'avez ni terminé ni quitté pour la carte. Pendant un achat, le jeu garde le jeton d'achat remis par Google Play, le temps de finir l'achat auprès de Google, puis l'efface.

Ces enregistrements restent sur votre appareil, mais si vous avez accepté les statistiques, les événements de la section 4 en reprennent une partie (nombre de niveaux débloqués, coups et durée de chaque partie, mouvements de pièces et de vies). Votre solde de pièces n'est pas envoyé comme un chiffre, mais ses mouvements le sont : il peut être retrouvé en retranchant les dépenses des gains. Les pièces ne servent que dans le jeu ; si vous effacez les données du jeu ou si vous le désinstallez, vous les perdez, même achetées.

Les données locales sont effacées quand vous désinstallez le jeu ou effacez ses données dans les réglages d'Android ; cela n'efface pas ce qui a déjà été envoyé à PostHog (section 8).

### 4. Les statistiques d'usage (avec votre accord)

Au premier lancement, le jeu vous demande si vous acceptez d'envoyer des statistiques d'usage. Tant que vous n'avez pas accepté, rien n'est envoyé. Si vous refusez, le jeu fonctionne de la même façon.

Si vous acceptez, le jeu envoie les informations suivantes à notre prestataire PostHog :

- des événements de jeu : début de session (avec le nombre de niveaux débloqués, un mot qui dit si c'est votre premier lancement ou un retour et, pour un retour après au moins un jour, une tranche du nombre de jours depuis votre dernier lancement : 1, 2 à 3, 4 à 7 ou 8 et plus), niveau commencé, niveau gagné ou perdu (numéro du niveau, tranche de difficulté du niveau, nombre de coups, durée, aides utilisées ; pour une défaite, la façon dont elle est arrivée : plateau bloqué, nouvel essai ou retour à la carte en cours de niveau), niveau quitté en cours de partie (tranche de difficulté, nouvel essai ou retour à la carte, nombre de coups joués), niveau laissé ouvert quand le jeu a été fermé en cours de partie (envoyé au lancement suivant, avec sa tranche de difficulté), étapes du tutoriel, numéro de la tentative, étapes avant le premier niveau (avec, pour chacune, le temps écoulé depuis l'étape précédente et depuis le lancement du jeu, en millisecondes), écrans d'aide ouverts et conseils affichés (avec le temps écoulé depuis le lancement du jeu, en millisecondes) ; chaque événement porte l'heure de votre appareil et un identifiant de session tiré au hasard ;
- un résumé chaque fois que le jeu passe en arrière-plan : le nombre de secondes passées au premier plan depuis le lancement ou le dernier retour, le nombre de niveaux gagnés pendant ce temps (aucun, un, deux ou trois, quatre ou plus) et l'écran affiché (la carte, un niveau, la victoire, la défaite ou la page d'une pièce de la boutique). Il n'est compté qu'en mémoire et n'est pas gardé sur l'appareil ;
- des mesures de fluidité, à la fin de chaque tentative, réussie ou non : le numéro du niveau (le même que dans les autres événements), le temps médian d'affichage d'une image, le temps des images les plus lentes (95e centile), le nombre d'images lentes et l'indication que c'était la première tentative de la session ou non. Elles nous servent à repérer les appareils sur lesquels le jeu ne tourne pas bien. Ce sont des chiffres sur le jeu, pas sur vous : ils ne sont envoyés qu'avec votre consentement, comme les autres statistiques, et ils portent le même identifiant aléatoire ;
- des événements de la boutique : à chaque rénovation achetée, la pièce (1 à 4), le numéro de la tâche (1 à 20), le prix en étoiles (2 à 7), le nombre de niveaux gagnés à ce moment, le nombre d'étoiles qui vous restent et le nombre de pièces payées ; au moment où la boutique est terminée, ce qui l'a terminée (un achat ou une victoire) et le nombre total d'étoiles gagnées. Un achat fait avant votre accord n'est jamais envoyé après coup ;
- des événements sur les pièces et les vies : chaque gain ou dépense de pièces (l'origine ou la raison : victoire, porte du niveau 14, rénovation, vie, annulation, vidéo récompensée, achat d'un paquet de pièces avec le nom du paquet ; le montant ; le numéro et la tranche de difficulté du niveau en cours, quand il y en a un), chaque fois que vous n'avez pas assez de pièces pour une dépense (laquelle, et le nombre de pièces qui manquent), chaque vie perdue (vies restantes) et chaque vie gagnée (avec des pièces ou avec une vidéo, vies après le gain) ;
- des événements sur les publicités : pour la vidéo qui double les pièces après une victoire et pour la vidéo de pièces, l'offre affichée (avec le rang du niveau dans la session : premier, deuxième, troisième ou plus), l'offre acceptée, l'échec d'une vidéo, et le fait qu'une publicité a été retenue par la règle « aucune publicité avant le niveau 14 » (au plus une fois par session et par emplacement) ; une fois par lancement, votre groupe d'essai pour les publicités plein écran (« ads » ou « control »). Aucun montant de revenu n'est envoyé ;
- un identifiant aléatoire (de la forme A1B2-C3D4-E5F6) que le jeu crée lui-même et garde sur votre appareil ; il ne vient ni de votre appareil, ni de votre compte, ni d'un identifiant publicitaire. C'est celui qu'affiche le menu « Confidentialité ». PostHog le reçoit comme identifiant de l'appareil, sous deux noms techniques qui portent la même valeur. Tant que vous n'avez pas accepté, il reste sur l'appareil et rien n'est envoyé. Il n'est jamais envoyé à Google, et l'identifiant publicitaire d'Android n'est jamais envoyé à PostHog ;
- des informations techniques sur votre appareil, que la bibliothèque PostHog ajoute à chaque événement : le système et sa version (Android), le navigateur et sa version (ceux du composant WebView qui affiche le jeu), le type d'appareil et son modèle tels que l'indique le navigateur (ils peuvent être réduits à une valeur générique), la langue du navigateur, la largeur et la hauteur de l'écran et de la zone où le jeu s'affiche (valeurs exactes), l'heure de l'appareil, un identifiant de session et un identifiant de fenêtre tirés au hasard, un numéro tiré au hasard pour chaque événement, et la version de la bibliothèque. Le jeu ajoute lui-même à chaque événement un code court qui désigne la version du jeu installée (le même pour tous les joueurs de cette version). Le jeu retire de ces envois l'adresse de la page, le fuseau horaire et la chaîne complète d'identification du navigateur. Un événement distinct, envoyé seulement après votre acceptation, ajoute des dimensions d'affichage arrondies : la hauteur de l'écran, deux hauteurs de la zone où s'affiche le jeu (celle de l'élément qui contient le jeu et celle de la fenêtre), un seul nombre pour les marges de sécurité que l'appareil signale en haut et en bas de l'écran (zéro s'il n'en signale pas), additionnées, et un classement de la version du composant WebView : inférieure à 140, supérieure ou égale à 140, ou inconnue. Chaque nombre est arrondi à la dizaine de points la plus proche. Cet événement est envoyé aussitôt après votre premier accord, puis une fois à chaque démarrage du jeu après votre acceptation, et de nouveau si vous retirez puis redonnez votre accord. Ces informations, rapprochées de l'identifiant aléatoire, peuvent suffire à distinguer un appareil parmi d'autres ; nous ne les utilisons pas pour identifier une personne. Les envois ne comportent ni nom, ni e-mail, ni identifiant publicitaire, ni identifiant matériel ;
- votre pays et votre continent, que PostHog déduit de l'adresse IP de votre appareil. Le jeu ne met pas votre adresse IP dans le contenu des envois ; le serveur de PostHog la reçoit avec chaque requête, comme tout serveur reçoit l'adresse de celui qui le contacte, avec les en-têtes techniques de la requête (navigateur et langue). Dans notre projet PostHog, l'adresse IP n'est pas conservée (réglage « Discard client IP data » activé le 23/12/2026), et une règle retire des événements la ville, les coordonnées, le code postal, les subdivisions, le fuseau horaire et le rayon de précision que PostHog déduit de l'adresse : nous ne conservons aucune position précise. Nous conservons le pays et le continent, qui sont des informations grossières.

Ces envois passent par une connexion chiffrée (HTTPS) vers un seul serveur, eu.i.posthog.com. Les statistiques ne vont à aucun autre serveur, et la bibliothèque PostHog n'enregistre ni votre écran, ni vos touchers, ni de profil, et ne charge aucun script d'un autre serveur. Les publicités (section 6) et les achats (section 7) passent par Google, séparément.

Nous utilisons ces informations pour une seule finalité : comprendre comment le jeu est utilisé, corriger les niveaux trop difficiles ou injustes, régler l'économie du jeu (pièces, vies, offres) et améliorer le jeu. Nous ne les utilisons pas pour vous identifier, vous contacter ou vous faire de la publicité, et nous ne les envoyons pas à Google.

Base légale : votre consentement (article 6, paragraphe 1, point a, du RGPD). Vous pouvez le retirer à tout moment dans le menu « Confidentialité » du jeu ; l'envoi s'arrête aussitôt et ce que PostHog avait gardé sur l'appareil est effacé. Deux limites. D'abord, la bibliothèque peut réécrire son identifiant aléatoire sur l'appareil jusqu'au lancement suivant du jeu ; il est alors effacé, sans que vous ayez à accepter quoi que ce soit. Ensuite, si le réseau a refusé un envoi juste avant votre retrait, une file de reprise peut le rejouer : quelques reprises, de plus en plus espacées, gardées en mémoire seulement et perdues quand le jeu est fermé ; ce sont des événements déjà capturés avec votre accord. Ce choix est séparé de celui des publicités (section 6).

### 5. Notre prestataire PostHog

PostHog est le prestataire qui héberge ces données pour nous. Son avis de confidentialité : <https://posthog.com/privacy>. Notre projet PostHog est hébergé dans l'Union européenne.

PostHog est une société américaine : des transferts hors de l'Espace économique européen ne sont pas exclus, par exemple pour son support. Pour en savoir plus, voyez l'avis de confidentialité de PostHog.

### 6. Les publicités (Google AdMob)

Le jeu affiche des publicités fournies par Google AdMob. Ce sont aujourd'hui des vidéos que vous choisissez de lancer, contre une récompense : doubler les pièces gagnées après une victoire, regagner une vie, gagner des pièces. Le jeu ne contient pas de publicité plein écran imposée dans cette version ; si nous en ajoutons, nous mettrons cette page à jour avant.

**Quand.** Aucune publicité n'est demandée avant que vous ayez gagné le niveau 14 et vu l'écran de la porte, qui donne des vies et des pièces. Le composant publicitaire de Google (Google Mobile Ads) n'est pas démarré avant ce moment, ni sans que votre choix le permette.

**Votre choix.**

- Au lancement, le jeu demande à Google, par son composant de consentement (User Messaging Platform), si un formulaire de choix est requis pour vous. Cette demande contacte Google à chaque lancement, même si vous n'avez pas encore vu de publicité.
- Si Google exige ce formulaire (c'est le cas, selon Google, dans l'Espace économique européen, au Royaume-Uni et en Suisse), le jeu l'affiche une fois lancé, avant toute publicité. Rien n'est coché d'avance, et ce choix est séparé de celui des statistiques.
- Si vous refusez, le jeu ne demande aucune publicité et n'affiche pas les boutons de vidéo ; il reste jouable. Si vous acceptez que Google stocke ou lise des informations sur votre appareil sans accepter la personnalisation, les publicités que vous voyez ne sont pas personnalisées ; elles ne reposent pas sur ce que vous avez fait avant. Ce que Google permet exactement selon vos réponses est décrit dans son formulaire.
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

### 7. Les achats de pièces (Google Play)

Vous pouvez acheter des paquets de pièces, dont une offre de premier achat, avec la facturation Google Play. Aucun paquet n'est proposé avant l'écran de la porte du niveau 14. Le paiement est traité par Google Play : nous ne recevons ni votre numéro de carte, ni vos moyens de paiement. Le prix est celui qu'affiche Google Play dans votre devise.

Ce que le jeu lit auprès de Google Play : la liste et les prix des produits, l'issue de votre achat et vos achats non terminés (pour les créditer après une panne, une reprise ou une réinstallation) ; le jeu interroge Google Play à chaque lancement, puis au retour au premier plan à intervalle espacé. Le jeu garde sur l'appareil le jeton d'achat le temps de finir l'achat (voir la section 3) et le journal de vos mouvements de pièces. Le jeu n'a pas de serveur : nous ne recevons de l'achat que les informations de commande que Google Play met à la disposition de l'éditeur. Si vous avez accepté les statistiques, le jeu envoie à PostHog le nom du paquet acheté et le nombre de pièces (section 4).

Les remboursements sont traités par Google Play selon sa politique. Google Play garde les données de vos achats selon les règles de confidentialité de Google (<https://policies.google.com/privacy>). Les vies et les aides se paient en pièces ; le jeu ne vend rien d'autre que des paquets de pièces.

### 8. Durée de conservation

Les événements envoyés à PostHog ne sont pas conservés au-delà de ce qui est nécessaire à l'analyse du jeu. L'adresse IP n'est pas conservée dans notre projet (section 4). Les événements sur les pièces, les vies et les publicités suivent la même durée. Pour les données de Google (publicités et achats), voir les sections 6 et 7. Sur votre appareil, les données restent jusqu'à ce que vous les effaciez ou désinstalliez le jeu.

### 9. Vos droits

Vous pouvez demander l'accès à vos données, leur rectification, leur effacement, la limitation ou l'opposition au traitement, et la portabilité. Vous pouvez retirer votre consentement à tout moment, sans effet sur ce qui a été fait avant.

Pour exercer vos droits sur les statistiques, écrivez-nous à arnaud.villani@gmail.com en indiquant l'identifiant affiché dans le menu « Confidentialité » du jeu : sans lui, nous ne pouvons pas retrouver vos données, car nous ne connaissons ni votre nom ni votre e-mail. Nous répondons dans un délai d'un mois. Avec cet identifiant, nous retrouvons et supprimons les événements qui le portent dans notre projet PostHog.

Pour les publicités, nous ne connaissons pas votre identifiant publicitaire et nous ne pouvons pas retrouver vos données chez Google. Vous pouvez réinitialiser ou supprimer cet identifiant dans les réglages d'Android, et changer votre choix dans le jeu (section 6). Pour exercer vos droits auprès de Google, pour les publicités comme pour les achats faits avec Google Play : <https://myaccount.google.com> et <https://policies.google.com/privacy>.

Vous pouvez aussi saisir l'autorité de protection des données de votre pays ; en France, la CNIL (<https://www.cnil.fr>).

### 10. Âge

Runway Sort s'adresse aux personnes de 18 ans et plus. Le jeu ne demande pas votre âge et ne pose aucune étiquette d'âge sur les publicités. Nous ne collectons pas sciemment de données sur les personnes de moins de 18 ans. Si vous pensez qu'un mineur a accepté l'envoi de statistiques ou de publicités personnalisées, écrivez-nous : nous supprimerons ses événements ou transmettrons la demande à Google et nous vous répondrons.

### 11. Modifications

Si nous changeons les données collectées ou leur usage, nous mettons cette page à jour, nous modifions la date ci-dessus et nous redemandons votre accord dans le jeu si la loi l'exige.

Ce texte décrit nos pratiques ; il ne constitue pas un conseil juridique.

---

<a id="english"></a>

## Runway Sort privacy policy

Last updated: 23 December 2026

What changes: the statistics you accept are processed by PostHog, hosted in the European Union, instead of GameAnalytics. The game now also sends the device language, its screen size, its model and its clock time, and the server receives the device's IP address, which it does not keep. Nothing changes for ads (Google AdMob) or purchases (Google Play).

### 1. Who we are

Runway Sort is an Android game published by Arnaud Villani. Postal address: on request. For any question about your data: arnaud.villani@gmail.com. We are the controller of the statistics described in section 4. For ads (section 6), Google is responsible for its own processing.

### 2. What the game does not do

- No account, no sign-in: we do not ask for your name, e-mail or a password.
- No sale of your data. Google itself processes, for its own account, the data of its ads (section 6).
- No profile of you, no recording of your screen or of your taps, no targeted advertising based on the statistics.
- No access to your contacts, photos, files, microphone, camera or precise location.
- No card number: payment is handled by Google Play (section 7).

### 3. What stays on your device

The game stores your progress (unlocked levels), your best results, your stars and your renovations on your device. It also keeps your coins and the log of their movements (earnings, spending, purchases, with the date), your lives and the time they refill, the number of coin videos watched that day, your sound setting, the number of mini-game plays, the help screens already seen and a test group for full-screen ads ("ads" or "control"), drawn at random and kept on the device, the number of the day of your last launch (a plain day number, to know whether you come back) and, only if you accepted statistics, the difficulty band of the level in progress (one word) until you have finished it or left it for the map. During a purchase, the game keeps the purchase token given by Google Play, long enough to finish the purchase with Google, then erases it.

These records stay on your device, but if you accepted statistics, the events of section 4 repeat part of them (number of unlocked levels, moves and duration of each game, coin and life movements). Your coin balance is not sent as a number, but its movements are: it can be found by subtracting spending from earnings. Coins are only used in the game; if you clear the game's data or uninstall it, you lose them, even bought ones.

Local data is erased when you uninstall the game or clear its data in Android settings; this does not erase what was already sent to PostHog (section 8).

### 4. Usage statistics (with your consent)

On first launch, the game asks whether you accept to send usage statistics. Nothing is sent until you accept. If you refuse, the game works the same way.

If you accept, the game sends the following to our provider PostHog:

- game events: session start (with the number of unlocked levels, a word saying whether it is your first launch or a return and, for a return on another day, a range of the number of days since your last launch: 1, 2 to 3, 4 to 7 or 8 and more), level started, level won or lost (level number, difficulty band of the level, number of moves, duration, help used; for a loss, how it happened: board blocked, retry, or back to the map in the middle of the level), level left in the middle of a game (difficulty band, retry or back to the map, number of moves played), level left open when the game was closed in the middle of a game (sent at the next launch, with its difficulty band), tutorial steps, attempt number, steps before the first level (with, for each, the time since the previous step and since the game was launched, in milliseconds), help screens opened and tips shown (with the time since the game was launched, in milliseconds); each event carries your device's clock time and a randomly drawn session identifier;
- a summary each time the game goes to the background: the number of seconds spent in the foreground since the launch or the last return, the number of levels won in that time (none, one, two or three, four or more) and the screen shown (the map, a level, the win, the loss or a boutique room page). It is only counted in memory and is not kept on the device;
- smoothness measures, at the end of each attempt, won or lost: the level number (the same as in the other events), the median time to draw a frame, the time of the slowest frames (95th percentile), the number of slow frames, and whether it was the first attempt of the session or not. They help us spot devices on which the game does not run well. They are figures about the game, not about you: they are sent only with your consent, like the other statistics, and they carry the same random identifier;
- boutique events: for each renovation bought, the room (1 to 4), the task number (1 to 20), the price in stars (2 to 7), the number of levels won at that moment, the number of stars you have left and the number of coins paid; when the boutique is finished, what finished it (a purchase or a win) and the total number of stars earned. A purchase made before you accepted is never sent afterwards;
- coin and life events: each coin earning or spending (the source or reason: win, level 14 door, renovation, life, undo, rewarded video, purchase of a coin pack with the pack name; the amount; the number and difficulty band of the current level, when there is one), each time you do not have enough coins for a spend (which one, and how many coins are missing), each life lost (lives left) and each life gained (with coins or with a video, lives after the gain);
- ad events: for the video that doubles coins after a win and for the coin video, the offer shown (with the rank of the level in the session: first, second, third or more), the offer accepted, a video that failed, and the fact that an ad was held back by the rule "no ads before level 14" (at most once per session and slot); once per launch, your test group for full-screen ads ("ads" or "control"). No revenue amount is sent;
- a random identifier (of the form A1B2-C3D4-E5F6) that the game creates itself and keeps on your device; it comes neither from your device, nor from an account, nor from an advertising identifier. It is the one shown in the "Privacy" menu. PostHog receives it as the device identifier, under two technical names that carry the same value. Until you accept, it stays on the device and nothing is sent. It is never sent to Google, and Android's advertising identifier is never sent to PostHog;
- technical information about your device, which the PostHog library adds to every event: the system and its version (Android), the browser and its version (those of the WebView component that displays the game), the device type and its model as the browser reports them (they may be reduced to a generic value), the browser language, the width and height of the screen and of the area where the game is displayed (exact values), the device's clock time, a session identifier and a window identifier drawn at random, a number drawn at random for each event, and the library version. The game itself adds to every event a short code that names the installed version of the game (the same for every player of that version). The game removes from these requests the page address, the time zone and the full identification string of the browser. A separate event, sent only after you accept, adds rounded display dimensions: the height of the screen, two heights of the area where the game is displayed (that of the element that holds the game and that of the window), one single number for the safe-area margins the device reports at the top and bottom of the screen (zero if it reports none), added together, and a bucket for the version of the WebView component: below 140, 140 or above, or unknown. Each number is rounded to the nearest ten points. This event is sent right after you first accept, then once at each start of the game after you accept, and again if you withdraw and then accept again. This information, taken together with the random identifier, may be enough to tell one device apart from others; we do not use it to identify a person. The requests hold no name, no e-mail, no advertising identifier and no hardware identifier;
- your country and continent, which PostHog infers from your device's IP address. The game does not put your IP address in the content of its requests; PostHog's server receives it with every request, as any server receives the address of whoever contacts it, together with the technical headers of the request (browser and language). In our PostHog project, the IP address is not kept ("Discard client IP data" setting switched on on 23 December 2026), and a rule removes from the events the city, the coordinates, the postal code, the subdivisions, the time zone and the accuracy radius that PostHog infers from the address: we keep no precise location. We keep the country and the continent, which are coarse information.

Data is sent over an encrypted connection (HTTPS) to a single server, eu.i.posthog.com. The statistics go to no other server, and the PostHog library records neither your screen, nor your taps, nor a profile, and loads no script from another server. Ads (section 6) and purchases (section 7) go through Google, separately.

We use this information for one purpose: to understand how the game is used, fix levels that are too hard or unfair, tune the game's economy (coins, lives, offers) and improve the game. We do not use it to identify you, contact you or show you ads, and we do not send it to Google.

Legal basis: your consent (Article 6(1)(a) GDPR). You can withdraw it at any time in the game's "Privacy" menu; sending stops immediately and what PostHog had kept on the device is erased. Two limits. First, the library may write its random identifier back on the device until the game is next launched; it is then erased, without you having to accept anything. Second, if the network refused a request just before you withdrew, a replay queue may replay it: a few retries, more and more spaced out, kept in memory only and lost when the game is closed; these are events already captured with your consent. This choice is separate from the one about ads (section 6).

### 5. Our provider PostHog

PostHog is the provider that hosts this data for us. Its privacy notice: <https://posthog.com/privacy>. Our PostHog project is hosted in the European Union.

PostHog is a US company: transfers outside the European Economic Area are not ruled out, for example for its support. To learn more, see PostHog's privacy notice.

### 6. Ads (Google AdMob)

The game shows ads provided by Google AdMob. Today they are videos that you choose to start, in exchange for a reward: doubling the coins won after a win, getting a life back, earning coins. This version of the game has no forced full-screen ad; if we add some, we will update this page first.

**When.** No ad is requested before you have won level 14 and seen the door screen, which gives lives and coins. Google's ad component (Google Mobile Ads) is not started before then, nor unless your choice allows it.

**Your choice.**

- At launch, the game asks Google, through its consent component (User Messaging Platform), whether a choice form is required for you. This request contacts Google at every launch, even if you have not yet seen an ad.
- If Google requires that form (according to Google, this is the case in the European Economic Area, the United Kingdom and Switzerland), the game shows it once it has started, before any ad. Nothing is pre-ticked, and this choice is separate from the one about statistics.
- If you refuse, the game requests no ad and does not show the video buttons; it stays playable. If you allow Google to store or read information on your device without accepting personalisation, the ads you see are not personalised; they are not based on what you did before. What Google allows exactly depending on your answers is described in its form.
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

### 7. Coin purchases (Google Play)

You can buy coin packs, including a first-purchase offer, with Google Play Billing. No pack is offered before the level 14 door screen. Payment is handled by Google Play: we receive neither your card number nor your payment methods. The price is the one Google Play shows in your currency.

What the game reads from Google Play: the list and prices of the products, the outcome of your purchase and your unfinished purchases (to credit them after a crash, a resume or a reinstall); the game queries Google Play at every launch, then on returning to the foreground at spaced intervals. The game keeps the purchase token on the device while the purchase is finished (see section 3), and the log of your coin movements. The game has no server: we receive from a purchase only the order information that Google Play makes available to the publisher. If you accepted statistics, the game sends PostHog the name of the pack bought and the number of coins (section 4).

Refunds are handled by Google Play under its policy. Google Play keeps your purchase data under Google's privacy policy (<https://policies.google.com/privacy>). Lives and help items are paid for in coins; the game sells nothing but coin packs.

### 8. How long data is kept

Events sent to PostHog are not kept beyond what is needed to analyse the game. The IP address is not kept in our project (section 4). The coin, life and ad events follow the same period. For Google's data (ads and purchases), see sections 6 and 7. On your device, data stays until you clear it or uninstall the game.

### 9. Your rights

You can ask for access to your data, its correction or erasure, restriction of or objection to its processing, and portability. You can withdraw your consent at any time, without affecting what was done before.

To exercise your rights over the statistics, write to arnaud.villani@gmail.com and include the identifier shown in the game's "Privacy" menu: without it we cannot find your data, because we know neither your name nor your e-mail. We answer within one month. With that identifier, we find and delete the events that carry it in our PostHog project.

For ads, we do not know your advertising identifier and cannot find your data at Google. You can reset or delete that identifier in Android settings, and change your choice in the game (section 6). To exercise your rights with Google, for ads as for purchases made with Google Play: <https://myaccount.google.com> and <https://policies.google.com/privacy>.

You can also lodge a complaint with the data protection authority of your country; in France, the CNIL (<https://www.cnil.fr>).

### 10. Age

Runway Sort is for people aged 18 and over. The game does not ask your age and sets no age label on ads. We do not knowingly collect data about people under 18. If you think a minor accepted statistics or personalised ads, write to us: we will delete their events or pass the request on to Google and answer you.

### 11. Changes

If we change the data we collect or how we use it, we update this page, change the date above and, where the law requires it, ask for your consent again in the game.

This text describes our practices; it is not legal advice.
