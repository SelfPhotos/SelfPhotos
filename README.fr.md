<h1 align="center">
  <img src="https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/logo.webp?raw=true" height="80" alt="Self Photos Logo" />
  <p>Self Photos</p>
</h1>

<p align="center"><a href="./README.md">English</a> | <a href="./README.zh.md">中文</a> | <a href="./README.de.md">Deutsch</a> | <a href="./README.es.md">Español</a> | Français | <a href="./README.hi.md">हिन्दी</a> | <a href="./README.it.md">Italiano</a> | <a href="./README.ja.md">日本語</a> | <a href="./README.pt.md">Português</a> | <a href="./README.ru.md">Русский</a></p>

**Self Photos** est une **application de bureau multiplateforme de gestion de photos et de vidéos**, développée avec Rust. Elle prend en charge Windows, macOS et Linux (bientôt disponible), et propose des applications Android et iOS pour sauvegarder les albums du téléphone sur votre ordinateur. Ses principales fonctions sont les suivantes :

**Toutes vos photos, enfin au même endroit — laissez votre agent IA photo personnel les organiser pour vous.**

<p align="center">
  <a href="https://github.com/SelfPhotos/SelfPhotos/releases/latest/"><b>⬇️ Télécharger l’application de bureau (Windows / macOS)</b></a>
  &nbsp;|&nbsp;
  <a href="https://selfphotos.com/download"><b>⬇️ Télécharger l’application de bureau et Android/iOS</b></a>
</p>

[![Regarder la vidéo de présentation de Self Photos](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-introduction-poster.jpg?raw=true)](https://selfphotos.com)

## ✨ Fonctionnalités principales

### 💽 Bibliothèque multimédia unifiée

Analysez les photos et vidéos de votre ordinateur, de vos téléphones, disques externes, WebDAV et NAS (via SMB) et réunissez-les dans une bibliothèque locale unique ; chemins d’analyse flexibles, règles d’exclusion, seuils de taille de fichier, surveillance des fichiers en temps réel et nouvel analyse manuelle des sources réseau.

### 📱 Sauvegarde automatique du téléphone

Associez l’application mobile à l’application de bureau sur le même réseau local pour sauvegarder automatiquement les photos et vidéos originales d’Android et d’iOS sur votre ordinateur.

### 📱 Sauvegarde flexible du téléphone

Sauvegardez par album, plage de dates ou type (photos / vidéos) ; conservez la qualité d’origine sans compression ; synchronisez favoris et albums ; utilisez les noms d’albums pour les dossiers de sauvegarde ; personnalisez les répertoires, les règles de sous-dossiers et de noms de fichiers ; gérez plusieurs appareils indépendamment ; sauvegardez les Live Photos ; migrez éventuellement les anciennes données lorsque vous changez de chemin ou de règles.

### ⌨️ Navigation de type bureau

Dispositions en grille, cascade, carrousel et rotation ; vignettes redimensionnables ; glisser pour sélectionner plusieurs photos ; sélection par glisser entre groupes ; grille adaptative ; regrouper les photos par jour ; navigation fluide dans les grandes bibliothèques.

### 🗓️ Navigation par chronologie

Organisation automatique par heure de prise de vue, déduction des dates lorsqu’il manque des métadonnées, saut rapide vers des dates et des années, et affichage d’un calendrier au survol.

### 👀 Aperçu au survol et lecture vidéo

Survolez pour prévisualiser rapidement photos et vidéos, lisez les vidéos directement dans l’application et survolez une vidéo pour voir sa progression.

### 😀 Reconnaissance faciale

Regroupe automatiquement une même personne, avec nommage, épinglage, couvertures personnalisées, masquage de personnes, recherche par personne, recherche de photos de groupe, nombre de photos par personne et réinitialisation du regroupement si nécessaire.

### 🔍 Recherche d’images par IA

Décrivez le contenu en langage naturel pour trouver précisément photos et vidéos, recherchez des vidéos, lisez le texte des images par OCR ou recherchez par nom de fichier.

### 🔎 Recherche et filtres avancés

Point d’entrée de recherche unifié dans la barre supérieure, filtres combinés sur plusieurs pages : date de prise de vue, personnes, ville, note, statut Live Photo, moment de la journée, forme de la photo, taille de fichier, format de fichier, dimensions de l’image, marque de téléphone et plus.

### 🗂️ Catégories intelligentes

L’IA reconnaît les scènes des photos et vidéos et regroupe les moments similaires en environ 90 étiquettes réparties dans des groupes comme animaux, nourriture et boissons, paysages naturels, avec filtrage, tri et recherche.

### ✨ Organisation assistée par agent

Utilisez l’agent dédié à la gestion de photothèque dans la barre latérale pour des recherches approfondies et l’organisation d’albums ; il peut comprendre les images, trouver les bonnes photos, créer des dossiers, interroger les informations de chemin, lister les répertoires, copier ou déplacer des fichiers, et utiliser l’OCR et les catégories intelligentes.

### 🔗 Prise en charge MCP

Connectez Self Photos à des agents IA généralistes comme ChatGPT Desktop, Claude Desktop, WorkBuddy, Codex Desktop, Cursor, GitHub Copilot et Cline pour rechercher, comprendre et organiser votre photothèque via MCP.

### 🧹 Nettoyage des doublons

Détectez les fichiers en double entre disques locaux et NAS ; regroupez par répertoire ; triez et sélectionnez en lot ; ne conservez que les fichiers d’un dossier ; déplacez les fichiers sélectionnés vers la corbeille en un clic, ou supprimez-les directement sur les partages SMB après confirmation.

### 📁 Conservation de l’arborescence

Affichez les médias selon l’arborescence locale, parcourez en vue plate ou en arbre, liste de dossiers en mosaïque, mémorisez l’état de l’arborescence dépliée et déplacez, copiez, supprimez et renommez fichiers ou dossiers directement.

### 🗂️ Organisation complète

Notez par étoiles photos et vidéos synchronisées avec XMP ; modifiez les métadonnées EXIF, l’heure de prise de vue et le lieu ; pages dédiées aux vidéos et captures d’écran ; trouvez et gérez les photos sans heure de prise de vue ou sans lieu.

### 🗺️ Souvenirs sur une carte

Consultez les photos sur une carte par lieu, parcourez par ville, affichez une chronologie dans le panneau de carte et redimensionnez la barre latérale de la carte ; les informations de localisation restent uniquement en local.

### 📚 Albums thématiques

Rassemblez des photos de différentes sources dans des albums pour les organiser sans déplacer les fichiers originaux ; les albums mémorisent les appareils sources et prennent en charge les notes, filtres et actions par lot.

### 🧰 Outils productifs

Centre des tâches et file de tâches, centre de notifications, import et gestion des appareils, migration des sauvegardes, gestion et nettoyage du cache, localiser dans le dossier, copier des fichiers dans le presse-papiers, glisser des dossiers dans l’application pour ajouter des chemins d’analyse, raccourcis clavier, comportement en barre système / barre de menus, mises à jour automatiques, nouveaux thèmes et guide de premier démarrage.

### 🔒 Engagement de confidentialité

Les photos restent toujours en local et ne sont jamais envoyées dans le cloud. Conservez les originaux sur votre propre stockage et parcourez votre bibliothèque hors ligne.

### 🖥️ Application de bureau multiplateforme

Développée avec Rust pour Windows et macOS, Linux bientôt disponible ; comprend les mises à jour automatiques, la prise en charge de plusieurs langues et l’intégration native au système.

> 👏 Rejoignez [Discord](https://discord.gg/VCqXcAz6Js) | Suivez-nous sur [X(Twitter)](https://x.com/wikkefly)

## 1. Analyser les disques PC/Mac/Linux, les téléphones, WebDAV et les photos du NAS pour tout réunir

Self Photos peut analyser les photos et vidéos de votre ordinateur, de disques externes et d’un NAS, et indexer les souvenirs dispersés dans une seule bibliothèque multimédia locale. Parcourez les photos d’ordinateurs, de téléphones, de disques externes et de stockage réseau au même endroit.

- **Créer une bibliothèque locale unifiée** : extrayez automatiquement l’heure de prise de vue, le lieu et d’autres informations des métadonnées EXIF, et affichez-les sur les pages chronologie et carte
- **Analyser les disques locaux** : ajoutez des photos depuis les dossiers de votre ordinateur
- **Sauvegarder votre téléphone** : sauvegardez les photos Android ou iPhone sur votre ordinateur
- **Analyser les disques externes** : parcourez les photos et vidéos des disques portables
- **Analyser les médias du NAS** : analysez et indexez directement les photos et vidéos d’un NAS via SMB, sans copier d’abord les fichiers sur votre ordinateur
- **Connecter un stockage WebDAV** : intégrez à votre bibliothèque les photos d’un stockage compatible WebDAV
- **Règles d’analyse flexibles** : spécifiez les chemins d’analyse, excluez des dossiers et configurez des règles de chemins imbriqués ; définissez un seuil de taille de fichier pour filtrer les icônes, images en cache et autres petits fichiers
- **Surveillance des fichiers et analyse manuelle** : surveillez en temps réel les modifications des disques locaux (ajouts, suppressions, déplacements) et mettez à jour la bibliothèque automatiquement ; les sources non locales comme le NAS peuvent être actualisées par un clic
- **Détection des Live Photos** : lorsqu’une photo et une vidéo portant le même nom de fichier se trouvent dans le même répertoire, elles sont automatiquement associées en Live Photo

![Screenshot: scan select](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/scan-screenshot.webp?raw=true)

## 2. Sauvegarder les albums mobiles sur votre ordinateur

Installez l’application mobile Self Photos et associez-la à l’application de bureau sur le même réseau local pour sauvegarder les photos et vidéos des appareils Android et iOS sur votre ordinateur ou un disque externe.

- **Sauvegarde automatique** : après avoir sélectionné des albums mobiles, les nouvelles photos et vidéos se synchronisent automatiquement sur votre ordinateur
- **Sauvegarde par plage de dates** : sauvegardez uniquement les photos et vidéos d’une période récente, ou choisissez toute la plage
- **Sauvegarde par type** : choisissez par défaut de sauvegarder uniquement les photos, uniquement les vidéos, ou les deux
- **Qualité d’origine** : enregistrez les photos et vidéos originales sans compression ni perte de qualité
- **Gestion indépendante de plusieurs appareils** : définissez des dossiers de sauvegarde distincts pour différents téléphones, avec des règles pour les sous-dossiers et noms de fichiers générés, par exemple `E:/Backup/iPhone 16 Pro Max/2025/2025-12/2025.12.01_IMG_1234.jpg`
- **Transfert par réseau local** : les sauvegardes n’utilisent pas les données mobiles ; la vitesse dépend de votre réseau local et des performances du disque

![Screenshot: mobile app](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/screenshot-mobile.webp?raw=true)

## 3. Revivre ses souvenirs grâce à la chronologie

Self Photos organise automatiquement votre bibliothèque selon l’heure réelle de prise de vue des photos et vidéos, en analysant les métadonnées EXIF pour extraire des heures précises.

- **Saut rapide entre dates** : accédez rapidement à une année, un mois ou un jour donné grâce à la chronologie et à la navigation par dates
- **Navigation fluide dans les grandes bibliothèques** : expérience de bureau optimisée qui reste fluide même avec des millions de photos
- **Aperçu au survol** : survolez pour prévisualiser rapidement photos et vidéos, ce qui accélère beaucoup la navigation et le filtrage
- **Lecteur vidéo intégré** : lisez des vidéos directement dans l’application, la prise en charge des formats dépendant des codecs du système

![Screenshot: timeline](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/timeline.webp?raw=true)

## 4. Reconnaissance faciale

Self Photos reconnaît intelligemment les visages dans les photos et vidéos, regroupe automatiquement une même personne en une personne gérable et la rend disponible dans la chronologie, les dossiers et d’autres pages.

- **Regroupement automatique des visages** : reconnaît intelligemment les visages dans les photos et vidéos et fusionne automatiquement plusieurs visages d’une même personne en une seule pour un affichage centralisé
- **Nommer et épingler des personnes** : nommez les personnes reconnues et épinglez-les pour retrouver rapidement les personnes importantes
- **Recherche par personne** : recherchez photos et vidéos par personne dans n’importe quelle liste de photos
- **Trouver des photos de groupe** : sélectionnez plusieurs personnes à la fois pour trouver rapidement les photos qui les contiennent toutes
- **Masquer les personnes que vous ne voulez pas voir** : masquez n’importe quelle personne en un clic si vous ne voulez pas qu’elle apparaisse pendant la navigation
- **Couverture personnalisée** : changez la photo de couverture de chaque personne et choisissez la plus représentative

![Screenshot: face recognition](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/face-recognition.webp?raw=true)

## 5. Reconnaissance d’images par IA, recherche avancée et catégories intelligentes

Self Photos intègre des modèles d’IA qui comprennent le contenu des photos et vidéos, et permettent de rechercher directement dans votre bibliothèque en langage naturel.

- **Reconnaissance de contenu par IA** : les modèles d’IA reconnaissent intelligemment les sujets, scènes et détails des photos et vidéos, ce qui permet la recherche par texte
- **Recherche en langage naturel** : saisissez du langage naturel pour trouver les photos et vidéos correspondantes, sans étiquetage manuel
- **Requêtes longues précises** : recherchez sans crainte avec de longues phrases, comme « un enfant jouant avec un ballon bleu pendant que ses parents s’embrassent en arrière-plan », et l’IA trouvera précisément la photo cible et la classera en premier
- **Catégories intelligentes** : les thèmes courants sont catégorisés par défaut, vous voyez donc les résultats dès l’ouverture
- **Recherche avancée** : décrivez une scène, trouvez une vidéo, lisez le texte des images par OCR ou recherchez par nom de fichier.
- **Trouver des images par description** : décrivez ce que vous cherchez en langage naturel
- **Rechercher des vidéos** : trouvez les vidéos de votre bibliothèque par contenu
- **Rechercher du texte dans les images (OCR)** : localisez les photos contenant du texte
- **Rechercher des noms de fichiers** : trouvez directement des fichiers par nom
- **Combiner des dizaines de filtres** : empilez des conditions comme date de prise de vue, personnes et lieu. Par exemple, trouvez une Live Photo avec un ami, prise de nuit dans une ville donnée l’année dernière. Filtrez par date de prise de vue, personnes, ville, note, statut Live Photo, moment de la journée, forme de la photo, taille de fichier, format de fichier, dimensions de l’image, marque de téléphone et plus.

![Screenshot: advanced search](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-advanced-search.webp?raw=true)

- **Catégories intelligentes** : l’IA reconnaît les scènes de vos photos et regroupe les moments similaires pour que vous puissiez retrouver les souvenirs qui vous tiennent à cœur. Les scènes courantes sont organisées automatiquement, notamment repas ensemble, anniversaires, mariages, camping, randonnée, couchers de soleil, plages, fleurs, chats, chiens, musées, fondue chinoise, vélo, ski, feux d’artifice, natation, châteaux, ruines, documents, cartes, reçus, billets, gâteaux, fruits, desserts, barbecue, pain, lacs, forêts, rivières, neige, cascades, arbres, feuilles, chevaux, lapins, oiseaux et océan.

![Screenshot: smart categories](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-smart-catalog.webp?raw=true)

## 6. Un agent qui organise votre photothèque

Dites à votre agent IA comment vous voulez que vos photos soient organisées. Il peut comprendre les images, trouver les bonnes photos et créer des dossiers ou des albums pour mener le travail de la recherche au classement.

- **Lire et comprendre les images** : les agents IA peuvent comprendre le contenu de vos photos
- **Trouver des photos** : demandez les photos que vous avez en tête et laissez l’agent les trouver
- **Créer des dossiers** : laissez l’agent organiser les photos en dossiers
- **Créer des albums** : laissez l’agent rassembler les photos en albums

![Screenshot: agent organizing a photo library](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-agent-case.webp?raw=true)

## 7. Connectez votre bibliothèque aux agents IA que vous utilisez

Via MCP, les agents IA généralistes compatibles peuvent utiliser Self Photos comme couche média partagée pour rechercher, comprendre et organiser les photos dans leurs propres flux de travail.

Compatible avec des clients tels que Claude, Codex Desktop, WorkBuddy, OpenClaw, Hermes, Cursor, GitHub Copilot et Cline.

Consultez le [guide de connexion MCP](https://selfphotos.com/en/third-party-app-mcp-access) pour les étapes de configuration de l’application de bureau.

![Screenshot: connect to Self Photos via MCP](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/connect-to-selfphotos-via-mcp.webp?raw=true)

## 8. Détection des doublons et nettoyage en un clic

- **Détection des doublons** : identifie intelligemment les photos et vidéos en double, y compris les doublons entre disques locaux et NAS
- **Regrouper par répertoire** : regroupe automatiquement les doublons par le nom du répertoire où ils se trouvent, pour les examiner et les nettoyer répertoire par répertoire ; cela correspond aux schémas réels de doublons, où les fichiers en double apparaissent souvent dans deux répertoires similaires
- **Sélection manuelle ou automatique** : dans chaque groupe de doublons, choisissez manuellement quelles photos supprimer, ou triez par nom de fichier, chemin, taille ou nombre de doublons et choisissez de conserver la première, la dernière ou les fichiers du répertoire courant
- **Nettoyage en un clic** : après la sélection par lot, déplacez les photos sélectionnées vers la corbeille. Pour les fichiers sur SMB, où il n’y a pas de corbeille, l’application demande confirmation avant suppression définitive afin que vous ne perdiez pas la possibilité de les récupérer.

![Screenshot: duplicate detection](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/duplicate.webp?raw=true)

## 9. Parcourir et gérer selon l’arborescence locale

Des services comme Google Photos et Immich mettent l’arborescence des dossiers au second plan. En tant que gestionnaire de photos local, Self Photos respecte l’arborescence que vous avez déjà, car elle peut porter l’historique de votre organisation, comme le regroupement en dossiers et le nommage des fichiers. Lors de l’analyse de vos photos, Self Photos conserve intactes l’arborescence et les noms de fichiers.

- **Parcourir par dossier dans les sources de données** : la page des sources de données affiche les fichiers dans une hiérarchie de dossiers par défaut, présentant clairement leur emplacement
- **Vue plate ou en arbre** : parcourez vos dossiers en vue plate ou en arbre, dans l’esprit des applications photo classiques comme Picasa
- **Gérer comme l’Explorateur de fichiers ou le Finder** : parcourez et organisez les photos comme dans l’Explorateur Windows ou le Finder sur Mac, et déplacez, copiez, supprimez et renommez des fichiers directement dans l’application, sans passer à l’Explorateur ou au Finder
- **Les agents comprennent la hiérarchie des dossiers** : l’agent de gestion photo utilise la hiérarchie des dossiers comme contexte pour mieux reconnaître les photos et vous aider à les organiser

![Screenshot: folder view](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-folder-view.webp?raw=true)

## 10. Revivre ses souvenirs sur une carte

Si vos photos contiennent des informations de localisation, Self Photos peut les afficher sur une carte.

- **Consulter les photos par lieu** : trouvez rapidement sur la carte les photos et vidéos prises à un endroit
- **Confidentialité d’abord** : Self Photos est local-first et priorise la confidentialité. Vos ressources photo restent toujours en local et ne sont jamais envoyées dans le cloud, y compris les métadonnées.

![Screenshot: map](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/map-screenshot.webp?raw=true)

## 11. Notre engagement fort en faveur de la confidentialité

- **Confidentialité d’abord** : Self Photos est local-first et priorise la confidentialité. Vos ressources photo restent toujours en local et ne sont jamais envoyées dans le cloud, y compris les métadonnées.
- **Conserver les originaux sur votre stockage** : choisissez un ordinateur, un disque dur ou un NAS. Vous pouvez réunir et parcourir des photos locales sans envoyer les originaux.
- **Parcourir votre bibliothèque hors ligne** : les photos stockées sur votre ordinateur restent consultables et organisables hors ligne.
- **Garantie de sécurité** : nous ne modifions ni ne supprimons jamais vos photos sauf si vous choisissez de le faire lors de l’organisation dans l’application. Par défaut, les suppressions ne déplacent les fichiers que vers la corbeille, vous laissant la possibilité de corriger une erreur.

# ⬇️ Télécharger

- GitHub (bureau uniquement) : [https://github.com/SelfPhotos/SelfPhotos/releases/latest](https://github.com/SelfPhotos/SelfPhotos/releases/latest)
- Site officiel (application de bureau et Android/iOS) : [https://selfphotos.com/download](https://selfphotos.com/download)
