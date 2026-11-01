# TheGang-Online

Prototype d'application bureau pour **The Gang**, avec une logique de jeu indépendante de l'interface WPF.

## Ce qui fonctionne aujourd'hui

Le moteur peut exécuter une partie complète du **jeu de base**, du premier braquage jusqu'à la victoire ou la défaite. Les tests couvrent aussi le cas d'une partie qui dure cinq braquages. L'application WPF propose un menu, un lobby et une table de jeu pour 3 à 6 joueurs au départ ; si un départ volontaire ou une relève laisse moins de trois joueurs, la partie est arrêtée et les joueurs restants reviennent au lobby. Les modes Standard, Avancé, Pro et Gangster ainsi que les 20 cartes Effraction et Complice du livret français sont jouables. Consultez le bouton Difficulté du salon et Cartes & effets pendant la partie.

## État du moteur

Le projet `Model` couvre le jeu de base pour 3 à 6 joueurs : paquet standard de 52 cartes, distribution de deux cartes privées, révélation du flop, du turn et de la river, jetons des quatre couleurs, classement des mains de Texas Hold'em et résolution des braquages. Une main à égalité avec la précédente est acceptée. La partie se termine après trois braquages réussis ou trois échecs.

Les jetons peuvent être pris au centre ou repris à un autre joueur uniquement si l’on n’en possède pas déjà. Un jeton pris ne peut plus être rendu ni remplacé : il faut attendre qu’un autre joueur le prenne. La confirmation ne commence que lorsque `AllPlayersHaveTokens` est vrai. Chaque joueur confirme alors son choix avec `ConfirmChoice`. Si un jeton change de propriétaire, toutes les confirmations sont annulées. Un joueur peut aussi retirer sa confirmation pour suspendre le passage au tour suivant. Les jetons des tours précédents restent visibles par joueur dans `Player.Signals` et `PlayerViewModel.Signals`. `Game` est la seule classe qui modifie les mains, les cartes communes et l'attribution des jetons.


## Lobby local

`LobbyManager` crée un lobby avec un code aléatoire de six caractères et une capacité choisie entre 3 et 6 joueurs, hôte compris. `JoinLobby` inscrit un joueur à partir de ce code, `LeaveLobby` libère une place et `StartGame` lance la partie uniquement à la demande de l'hôte et avec au moins trois joueurs. L'hôte peut fermer le lobby avec `CloseLobby`. Les noms sont uniques dans chaque lobby.

Ce registre reste dans **le processus de l'hôte**. La couche réseau y accède via un serveur HTTP local dont les commandes sont liées à l'identité du joueur connecté.

## Jouer depuis différents réseaux

Chaque joueur saisit un pseudo. L'hôte choisit une capacité de 3 à 6 joueurs et clique sur **Créer un lobby**. Tant que la partie n'a pas commencé, il peut modifier ce nombre directement dans le salon, sans changer l'invitation ni exclure les joueurs déjà présents. Le jeu démarre un serveur HTTP sur `127.0.0.1` et lance `cloudflared.exe`, qui crée un tunnel HTTPS sortant sans ouverture de port ni compte utilisateur. Les invités collent le code d'invitation affiché par l'hôte puis choisissent leur pseudo. Le serveur refuse les pseudos vides, trop longs ou déjà pris dans ce lobby. La liste des joueurs est actualisée automatiquement toutes les deux secondes.

L'invitation à copier-coller a la forme `ABC234@nom-du-tunnel#SECRET`. Elle contient le code aléatoire à six caractères du lobby, le sous-domaine temporaire Cloudflare et un secret aléatoire de 128 bits. **Le code local seul ne suffit pas à rejoindre un hôte distant** : un annuaire public serait nécessaire pour le traduire en adresse de tunnel. L'invitation complète fonctionne sans annuaire.

Un invité qui quitte le lobby avant le démarrage libère immédiatement sa place et son pseudo, sans délai de reprise ni réservation, même après une relève. Son nom est retiré de la liste des joueurs attendus pour que les autres puissent continuer.

Pour essayer l'ajout d'une place, créez un lobby de trois joueurs et faites rejoindre deux invités. Dans le salon, l'hôte sélectionne **4** sous **Places à la table** ; un troisième invité peut alors utiliser la même invitation. La capacité choisie apparaît chez tous les joueurs. Une fois la partie lancée, la taille de la table reste fixe.

Si le tunnel cesse temporairement de répondre, le jeu conserve l'identité du joueur, affiche un panneau de reconnexion et réessaie automatiquement pendant 30 secondes. Le joueur peut aussi relancer une tentative immédiatement. Si un invité ferme son application pendant une partie et qu'au moins trois autres joueurs restent présents, sa place et sa main restent réservées pendant deux minutes. Si son départ laisse moins de trois joueurs, la partie est arrêtée et les autres retrouvent le lobby ouvert, avec la même invitation et sans conserver la progression de la partie interrompue. Les autres voient son pseudo, un décompte et une partie en pause ; les actions de jeu sont bloquées jusqu'à son retour. Au prochain lancement, **Reprendre ma partie** retrouve automatiquement le lobby et la même place, sans saisir de code ni de pseudo. Le jeton de reprise est chiffré pour le compte Windows courant. Si le délai expire, le lobby est fermé.

Quand l'hôte choisit de quitter, le jeu propose au **premier invité qui a rejoint le lobby** de prendre la relève. Celui-ci accepte ou refuse. S'il accepte, son application lance son propre serveur et son propre Quick Tunnel, puis les autres joueurs rejoignent automatiquement sa nouvelle invitation. L'ancien serveur attend leurs accusés de réception avant de fermer. Les braquages déjà gagnés ou perdus restent comptabilisés ; le braquage en cours est redistribué pour adapter les mains et les jetons au nouvel effectif. La reprise automatique exige au moins trois joueurs. À deux, les joueurs restent au lobby et peuvent inviter un troisième joueur ; la prochaine partie démarre de zéro. S'il ne reste que le nouvel hôte, son lobby reste ouvert aux invitations sans attendre l'ancien hôte. Le refus ou l'expiration de l'offre laisse l'ancienne table ouverte ; l'hôte peut aussi choisir explicitement de fermer sans relève. La migration nécessite un départ volontaire : un arrêt brutal du processus hôte coupe toujours son serveur et son tunnel.

Pour vérifier la reprise, lancez une partie à trois joueurs sur deux ou trois ordinateurs, puis fermez le jeu d'un invité. Le plateau des autres doit afficher son nom et le compte à rebours. Relancez `TheGang.exe` avec le même compte Windows avant la fin des deux minutes et cliquez sur **Reprendre ma partie** : les mêmes cartes et jetons doivent réapparaître, et le plateau des autres doit se débloquer. Si vous attendez la fin du délai, le lobby se ferme pour tous.

Pour vérifier la relève, lancez **toutes** les applications depuis `TheGang/artifacts/win-x64/TheGang.exe` après une nouvelle publication ; un ancien dossier d'essai conserve l'ancien comportement. Commencez une partie à quatre. Faites quitter l'hôte par le menu ou par la croix de sa fenêtre, puis choisissez **Proposer la relève**. Le deuxième joueur arrivé doit accepter **Devenir hôte** ; les deux autres doivent rejoindre sa table automatiquement. Vérifiez que le braquage courant repart à trois avec de nouvelles cartes et que les cartes d'or et d'alarme obtenues auparavant sont conservées. Refaites l'essai avec trois joueurs : les deux joueurs restants doivent revenir au lobby, sans erreur ni table vide. Le nouvel hôte doit pouvoir inviter un troisième joueur, puis lancer une nouvelle partie. La connexion à travers Quick Tunnel reste nécessaire pendant le transfert.

## Revanche en fin de partie

Après une victoire ou une défaite, le débrief propose **Revanche** ou **Retour au lobby** à chaque joueur. La table dispose de **60 secondes** pour se décider ; le panneau affiche le compte à rebours et les joueurs ayant accepté. Le débrief peut être fermé puis rouvert avec **Revanche / Débrief**, sans interrompre le délai.

La nouvelle partie démarre automatiquement dès que tous les joueurs ont accepté, hôte compris. Les joueurs, leurs identités et l’invitation restent les mêmes ; les scores repartent de zéro, les cartes sont redistribuées et les jetons sont remis au centre. Un joueur ayant accepté peut encore choisir le retour au lobby tant que la revanche n’a pas commencé.

Un refus, un départ volontaire ou l’expiration du délai ramène toute la table au même lobby ouvert. Les places des joueurs absents sont libérées à ce moment-là ; les joueurs présents peuvent inviter d’autres personnes ou laisser l’hôte lancer une nouvelle partie. Le vote et le délai sont gérés par le serveur, et une réponse périmée ne peut pas relancer ou annuler une autre partie.

## Tutoriel jouable en solo

Le menu propose **Tutoriel jouable · En solo** : une initiation hors ligne de 17 étapes,
avec Mila et Noé, deux complices scénarisés. Le parcours utilise le véritable moteur
pour jouer un braquage complet : prise au centre, reprise d'un jeton adverse,
confirmations et retrait de confirmation, flop, turn, river et résolution des mains.
Le tutoriel se déroule directement dans le plateau principal : mêmes cartes,
jetons, glisser-déposer, roues de confirmation et de révélation, distribution,
retournements et débrief animés que les parties en ligne. Un panneau de mentor
dans la colonne de droite affiche la progression, les explications et le geste
attendu. Les mauvais choix donnent un conseil sans pénalité. Les réglages
d'animations habituels restent respectés.

Le mentor indique explicitement les choix imposés et l'aide utilisant les mains
cachées à la river ; ces aides sont réservées au tutoriel. Les cartes adverses
restent masquées jusqu'à la révélation. Le dernier écran explique comment inviter
des amis pour une vraie partie. Le parcours peut être quitté ou recommencé à tout
moment et ne crée aucune session réseau, réservation de place ou donnée de reprise.
Il s'agit d'un exercice guidé, pas d'un mode solo avec intelligence artificielle.

## Parcours et ateliers du tutoriel

Le bouton du menu ouvre **L’École du braquage** : initiation Standard en 17 étapes,
parcours Avancé de 20 ateliers, parcours Pro de 19 ateliers et parcours Gangster de
9 ateliers. Il est aussi possible de lancer directement une carte dans les ateliers
à la carte. Chaque exercice emploie le vrai moteur, les jetons, les commandes et les
animations du plateau ; les deux complices simulés jouent leurs choix et leurs votes.
Les scénarios imposent leurs cartes et fournissent des conseils réservés à l’entraînement.
L’Informateur montre au joueur une information privée ; Conductrice s’utilise après
le flop ; les choix, défausses et estimations se font dans **Cartes & effets**.

Les Effractions et Complices ont maintenant vingt dessins vectoriels originaux dans
le style du jeu (`SpecialCardVisuals.cs`). Les familles et leur rôle sont expliqués
dans les difficultés, le catalogue et le menu des tutoriels. La règle est défilante,
avec des exemples de mains proportionnés et des textes espacés des cartes.

## Notes de mise à jour dans le jeu

Le cartouche en bas du menu principal met en avant la dernière version. **Notes de
mise à jour** ouvre le journal : choisissez une version dans la liste, de la plus
récente à la plus ancienne, pour lire les nouveautés, améliorations et corrections.
Les listes et notes défilent, les flèches du clavier changent de version et Échap
ferme le journal. L'historique reste disponible hors connexion.

Les fichiers `docs/releases/vX.Y.Z.md` sont automatiquement embarqués dans le jeu
et utilisés par GitHub Actions pour les releases : ajouter le fichier de notes
avant de créer le tag de la nouvelle version. Il n'y a pas de second historique à
maintenir dans le code de l'interface.

## Interface de jeu

Le menu permet d'héberger, de rejoindre, de consulter les **Règles du jeu** ou de quitter. La carte de règles explique la mission, les quatre tours de jetons, les confirmations, la révélation, la victoire et les combinaisons de poker illustrées ; elle reste aussi accessible près de la main pendant une partie. Le panneau **Paramètres** propose le mode fenêtré ou plein écran ainsi que l'activation des animations du plateau. **F11** change aussi le mode d'affichage ; **Échap** ferme les paramètres ou quitte le plein écran. Une confirmation dans le style du jeu précède désormais le départ d'un lobby, l'abandon d'une partie ou la fermeture complète de l'application, y compris par la croix de la fenêtre ou Alt+F4. Elle précise si le lobby sera fermé pour tous ou si la place de l'invité restera réservée. L'hôte choisit la capacité du lobby avec les boutons 3 à 6 joueurs à la création et dans le salon, puis lance la partie quand au moins trois joueurs sont présents. Les confirmations et erreurs s'affichent dans un bandeau visible en haut de l'écran.

Pendant la partie, le joueur local est en bas du tapis et les autres joueurs sont répartis autour de la table. Leurs cartes restent face cachée jusqu'à la révélation autorisée par le serveur. Pour prendre un jeton, glissez-le depuis le centre vers votre main ; pour reprendre un jeton, glissez celui d'un autre joueur. Vous ne pouvez prendre un jeton que si vous n’en avez pas. Votre jeton ne peut plus être rendu ni remplacé, mais un joueur sans jeton peut vous le prendre. Les jetons sont recadrés sur leur cercle et leur chiffre est centré dans un médaillon sombre bordé d'or. Une plaque sous chaque main indique le choix ou la confirmation ; quatre points colorés rappellent les tours dont les jetons sont déjà connus. Le tableau latéral indique les valeurs exactes des jetons par joueur et peut être masqué pour agrandir le tapis. Une petite carte **Aide de jeu** reste près de votre main : cliquez dessus pour consulter les quatre tours et les dix combinaisons de poker dans un panneau défilant et lisible. Les faces des cartes sont dessinées en vecteurs avec leurs indices, les enseignes répétées des cartes numérotées et des figures doubles pour le valet, la dame et le roi.

Pendant qu'un joueur glisse un jeton, les autres voient sa position et son pseudo sur le tapis. Le client envoie des positions temporaires à l'hôte ; seul le dépôt sur la main applique la prise ou la reprise au moteur. Chaque prise, reprise et révélation est ordonnée par l'hôte et inscrite dans le journal des actions. Le plateau est actualisé toutes les 500 ms pendant une partie, et toutes les 200 ms lorsqu'un glissement distant est en cours. Les délais du réseau peuvent décaler légèrement ce mouvement. À chaque passage au flop, au turn, à la river ou à la révélation finale, une annonce colorée apparaît sur le tapis ; les nouvelles cartes communes se retournent dans l'ordre et les jetons du nouveau tour apparaissent. La place du prochain joueur à révéler est mise en évidence. En haut, six cartes sont face cachée : chaque braquage réussi retourne une carte d'or et chaque échec une carte d'alarme. Une alarme rouge scintille après un échec ; le coffre ne s'ouvre qu'à la troisième carte d'or. Le panneau de résultat se ferme avec **Continuer** ou **Échap** ; il disparaît automatiquement après huit secondes pour un braquage intermédiaire, mais reste visible en fin de partie. Les cartes de score se retournent après sa fermeture. Les commandes de l'hôte et des invités occupent la même hauteur de pied de page. La désactivation des animations conserve les annonces et les images finales, sans mouvements. Le curseur du jeu utilise un gant en laine noir.

**Quitter la partie** propose une relève si l'hôte dispose d'un successeur ; **Quitter sans relève** ferme explicitement l'ancien lobby. Si un invité quitte, la partie se met en pause et il peut revenir pendant deux minutes tant qu'au moins trois joueurs restent présents ; sinon, les joueurs restants retournent au lobby. Les images du tapis, du dos des cartes, des jetons, des deux états du coffre, des cartes d'or et d'alarme, du logo de la boîte et du gant sont intégrées comme ressources dans `View/Assets`.

```mermaid
flowchart LR
    I[Jeu d'un invité] --> T[Tunnel HTTPS Cloudflare]
    T --> H[Serveur local du jeu de l'hôte]
    H --> L[LobbyManager]
    H --> G[Game]
```

À l'inscription, le serveur crée un jeton de session opaque propre au joueur. Toutes les commandes suivantes exigent ce jeton ; le client ne peut pas choisir l'identifiant du joueur au nom duquel il agit. Seul l'hôte peut démarrer la partie et déclencher les révélations. Chaque réponse de jeu est reconstruite pour le destinataire : sa main privée est visible, les mains adverses restent cachées jusqu'à leur révélation, les jetons actuels et précédents sont publics.

Cette version utilise les **Quick Tunnels**, que Cloudflare destine aux essais et au développement. L'adresse change à chaque création et leur disponibilité n'est pas garantie. Une coupure temporaire peut être reprise tant que le processus hôte, son serveur et le même tunnel restent actifs. La relève volontaire crée un nouveau tunnel et redistribue le braquage courant ; elle ne protège pas d'une fermeture brutale de l'ancien hôte. Les sessions et les cartes du braquage en cours restent en mémoire et ne peuvent pas être récupérées après un tel arrêt. Une diffusion durable demandera une solution de tunnel ou de relais avec garanties adaptées.

## Préparer un exécutable Windows autonome

Depuis la racine du dépôt :

```powershell
./TheGang/publish-windows.ps1
```

Le script publie l'application avec le runtime .NET, télécharge la version épinglée de `cloudflared.exe`, vérifie sa somme SHA-256 et place les deux exécutables dans `TheGang/artifacts/win-x64`. Distribuer **tout le dossier** : les joueurs lancent `TheGang.exe` sans installer le tunnel séparément. En développement depuis Visual Studio, placer `cloudflared.exe` à côté de `TheGang.exe` ou sur le `PATH` si l'on veut créer un lobby.

## Utilisation du modèle

Créer un `Game`, ajouter 3 à 6 joueurs avec `AddPlayer`, puis appeler `StartGame`. Pour chaque tour, utiliser `TakeToken(playerId, value)` jusqu'à ce que chaque joueur possède un jeton, puis recueillir les confirmations avec `ConfirmChoice(playerId)`. `AllChoicesConfirmed` doit être vrai pour avancer avec `RevealFlop`, `RevealTurn`, `RevealRiver` ou `GoToShowdown`.

Pendant le showdown, `NextPlayerToRevealId` désigne le prochain joueur dans l'ordre des jetons rouges. Chaque appel à `RevealNextHand` dévoile exactement cette main et l'ajoute à `RevealedHands`. Une fois toutes les mains dévoilées, `ResolveHeist` retourne le succès du braquage et met à jour le score. Si `Phase` vaut `HeistComplete`, `StartNextHeist` démarre le suivant. Si elle vaut `Finished`, `Result` indique la victoire ou la défaite.

`GameViewModel` expose ces opérations pour les usages locaux. Il peut recevoir l'identifiant du joueur local à sa création : sa main lui est visible, tandis que celles des autres joueurs ne deviennent visibles qu'après `RevealNextHand`. Le modèle `Game` reste l'état de confiance qui contient toutes les cartes ; la couche `Network` crée ses propres DTO pour ne jamais sérialiser directement ce modèle vers les invités.

## Vérification

```powershell
dotnet test TheGang/TheGang.sln
dotnet build TheGang/View/View.csproj
```

La solution inclut aussi ViewTests, un test WPF sous Windows qui couvre le retour au lobby après une relève à deux, le redémarrage à trois et la reconstruction des places.

Pour tester en plus le tunnel public réel (nécessite l'accès à Cloudflare) :

```powershell
$env:THEGANG_CLOUDFLARED = (Resolve-Path 'TheGang/artifacts/win-x64/cloudflared.exe').Path
dotnet test TheGang/UnitTests/UnitTests.csproj --filter FullyQualifiedName~QuickTunnelAllowsJoiningFromItsPublicAddress
```

## Mises à jour automatiques

Les distributions Windows intègrent désormais la vérification GitHub Releases au démarrage, un téléchargement vérifié et une installation avec restauration. Les joueurs continuent d'ouvrir `TheGang.exe`. Voir [le guide de compilation, publication et récupération](docs/mises-a-jour.md). Le dossier de sortie de `publish-windows.ps1` doit être vide ; utilisez `-Version 1.0.0 -OutputDirectory ./TheGang/artifacts/release-1.0.0` pour préparer la première distribution.

## Installateur pour les joueurs

Le jeu peut être distribué dans un seul fichier `TheGang-Setup-<version>-win-x64.exe`, avec un assistant en français, un raccourci Démarrer, un raccourci Bureau optionnel et une désinstallation Windows. L'installation se fait dans le profil du joueur pour permettre les mises à jour automatiques sans droits administrateur. Voir [le guide de création et de validation de l'installateur](docs/installateur-windows.md).

## Version 0.1.0

Quatre difficultés, vingt cartes spéciales et des ateliers jouables par difficulté.
Les décisions des effets s’affichent sous le plateau ; les cartes actives restent
sur le tapis et une radio permet de coordonner les choix de la bande.
Voir [les difficultés et les cartes](docs/difficultes.md) et
[les notes complètes de la 0.1.0](docs/releases/v0.1.0.md).
Les paquets publiés sont archivés dans `TheGang/artifacts/release_vX.Y.Z` ;
`gametest` contient la version de test courante, selon les consignes d’AGENTS.md.

## Bots et jeu hors ligne

Disponibles depuis la **v0.2.0** : voir [les notes de mise à jour](docs/releases/v0.2.0.md).

Le menu **Jouer hors ligne · Avec des bots** permet de jouer sans Internet ni tunnel.
Au salon, l’hôte choisit les bots avant le départ, en local comme en ligne.
Voir [le fonctionnement et l’architecture des bots](docs/bots.md).
