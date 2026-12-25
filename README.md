<p align="center">
  <img src="logo.png" alt="Logo de Remote Max" width="128">
</p>

<h1 align="center">Remote Max</h1>

<p align="center">
  Pilote ta <b>PS3</b> depuis ton PC : températures, jeux, manette, fichiers, notifications et captures,<br> à travers
  <b>webMAN MOD</b>, sur ton réseau local.
</p>

<p align="center">
  <a href="https://github.com/INF3CONxR7/Remote_Max/releases/latest"><img src="https://img.shields.io/github/v/release/INF3CONxR7/Remote_Max?label=t%C3%A9l%C3%A9charger&color=1E7BFF" alt="Télécharger"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6" alt="Windows 10 et 11">
  <a href="https://discord.gg/TbFYvqsh5z"><img src="https://img.shields.io/badge/Discord-rejoindre-5865F2?logo=discord&logoColor=white" alt="Serveur Discord"></a>
</p>

---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Aperçu](#aperçu)
- [Ce qu’il te faut](#ce-quil-te-faut)
- [Installation](#installation)
- [Connecter ta PS3](#connecter-ta-ps3)
- [Jouer](#jouer)
- [Échanger des fichiers](#échanger-des-fichiers)
- [Éteindre et surveiller](#éteindre-et-surveiller)
- [Raccourcis clavier](#raccourcis-clavier)
- [Mises à jour](#mises-à-jour)
- [Activité Discord](#activité-discord)
- [Confidentialité](#confidentialité)
- [En cas de problème](#en-cas-de-problème)
- [Désinstaller](#désinstaller)
- [Crédits et licences](#crédits-et-licences)
- [Support](#support)
- [English](#english)

## Fonctionnalités

- **Console** : les températures du processeur (CPU) et de la puce graphique (RSX) en direct, avec leur courbe, en °C ou en
  °F ; le ventilateur, automatique ou réglé à la main ; le jeu en cours, le firmware et la place libre sur le disque.

- **Jeux** : la liste des jeux de ta PS3, avec leurs icônes, une recherche et un filtre (PS3, PS2, PS1, Homebrew). Monte un
  jeu, lance-le ou démonte-le d’un clic.

- **Temps de jeu** : Remote Max compte le temps passé sur chaque jeu, même quand sa fenêtre est réduite, et le montre jour
  par jour. Les jeux PS1 et PS2 ne sont pas comptés : webMAN MOD ne dit pas qu’ils tournent.

- **Manette** : une manette virtuelle à l’écran, ou ton clavier, pour te promener dans le menu de la PS3 depuis le PC.

- **Fichiers** : ton PC à gauche, ta PS3 à droite ; un double-clic ou un glisser-déposer copie de l’autre côté. Une
  réception coupée reprend là où elle s’était arrêtée ; un envoi coupé recommence du début.

- **Notifications** : écris un message, il s’affiche en haut de l’écran de la télé.

- **Captures** : prends une capture du menu de la PS3, elle arrive tout de suite sur ton PC, en PNG ou en JPG.

- **Minuteur d’arrêt** : la PS3 s’éteint toute seule dans 30 minutes, dans 2 heures ou à 23 h 30, après un message sur la
  télé.

- **Alertes** : Remote Max te prévient quand la PS3 chauffe trop, sur le PC et sur la télé.

- **Interface en trois langues** : français, anglais et espagnol ; thème **Clair**, **Sombre** ou **Système** (qui suit
  Windows).

- **Mises à jour signées**, recherchées au démarrage et installées quand tu le demandes.

- **Au clavier aussi** : Tab passe d’un contrôle à l’autre, entouré d’un contour bleu. Les lecteurs d’écran, comme le
  Narrateur de Windows, reçoivent le nom des boutons et des champs, et les annonces importantes.

## Aperçu

<p align="center">
  <img src="Aper%C3%A7u/apercu-console.png" alt="Console : températures, ventilateur et jeu en cours" width="49%">
  <img src="Aper%C3%A7u/apercu-jeux.png" alt="Jeux : la bibliothèque de la PS3" width="49%">
  <img src="Aper%C3%A7u/apercu-fichiers.png" alt="Fichiers : le PC à gauche, la PS3 à droite" width="49%">
  <img src="Aper%C3%A7u/apercu-notifications.png" alt="Notifications : un message et son aperçu sur la télé" width="49%">
</p>

<p align="center"><i>Captures faites avec des données d’exemple.</i></p>

## Ce qu’il te faut

- **Un PC sous Windows 10 ou 11 (64 bits).** Rien d’autre à installer : le runtime .NET est inclus dans les exécutables, et
  aucun droit d’administrateur n’est nécessaire.

- **Une PS3 avec [webMAN MOD](https://github.com/aldostools/webMAN-MOD)**, un module gratuit pour les consoles qui ont un
  firmware modifié (CFW) ou PS3HEN. Remote Max ne le contient pas et ne l’installe pas : il lui parle.

- **Le même réseau pour les deux** : la PS3 et le PC sur la même box, par câble ou en Wi-Fi.

webMAN MOD existe en plusieurs éditions, qui ne savent pas toutes la même chose :

| Édition | Avec Remote Max |
|---|---|
| **Full** | Tout marche. |
| **Standard**, celle qui s’installe d’origine | Tout, sauf les captures. |
| **nonCobra** | Ni captures, ni jeux en ISO, ni raccourcis vers le menu de webMAN et sa liste des jeux. |
| **Lite** | Ni captures, ni manette, ni notifications : seulement la console, les jeux et les fichiers. |

Quand la tienne ne sait pas faire ce que tu demandes, Remote Max te le dit.

## Installation

1. Ouvre la [dernière version](../../releases/latest) et télécharge **`RemoteMax-win-x64.zip`**. L’autre fichier de la
   version, `RemoteMax-win-x64.zip.sig`, sert au programme de mise à jour : inutile de le télécharger. Les archives **Source
   code**, que GitHub ajoute à chaque version, ne contiennent que cette page.

2. **Extrais toute l’archive** (clic droit, **Extraire tout…**) dans un dossier où tu peux écrire, par exemple Documents ou
   le Bureau : tu obtiens le dossier **`RemoteMax-win-x64`**. Garde-le tel quel, sans renommer ses fichiers ni ses dossiers.

   ```
   RemoteMax-win-x64\
   ├─ Remote Max.exe               l’application
   ├─ LICENSE                      licence de Remote Max
   ├─ data\                        tes données : consoles connues, temps de jeu, messages récents, tailles des jeux
   └─ Tools\
      └─ Remote Max Update.exe     programme de mise à jour
   ```

3. Lance **`Remote Max.exe`** depuis ce dossier. L’application s’ouvre en français : pour changer de langue, clique sur la
   roue dentée en haut à droite (**Paramètres**), puis sur **Général** ; choisis ta langue dans la liste **Langue** et clique
   sur **Enregistrer**.

> **Où ranger le dossier** : Remote Max garde tes consoles et ton temps de jeu **dans son propre dossier**, il doit donc
> pouvoir y écrire. **Évite `C:\Program Files`** : il ne peut pas y écrire, et range alors tes données dans
> `Documents\Remote Max` (une carte te le dit au démarrage). Même chose dans tout dossier où Windows lui refuse l’écriture,
> et si tu le lances **depuis l’intérieur du `.zip`**, sans l’avoir extrait. Une fois au bon endroit, il les reprend tout
> seul.

> **Windows SmartScreen** : les exécutables ne sont pas signés Authenticode, Windows peut donc afficher « Windows a protégé
> votre ordinateur ». Clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.

## Connecter ta PS3

1. Allume la PS3. webMAN MOD démarre avec elle (avec PS3HEN, active d’abord HEN).

2. Tant qu’aucune console n’est connectée, Remote Max cherche ta PS3 sur ton réseau dès qu’il s’ouvre ; **Rechercher**
   recommence. Quand elle apparaît, clique sur **Connecter**.

3. Elle n’apparaît pas ? Entre toi-même son **adresse IP**, puis clique sur **Se connecter**. Tu la trouves sur la PS3, dans
   **Paramètres › Paramètres réseau › Liste des paramètres et de l’état de la connexion**. Laisse le port à 80, sauf si tu
   l’as changé dans webMAN.

Avec **Se souvenir de cette console**, tu la retrouves d’un clic la fois suivante. Un clic droit sur une console permet de la
**renommer**. Dans **Paramètres › Connexion**, Remote Max peut aussi se connecter tout seul au démarrage, et retrouver la PS3
après un redémarrage ou une coupure du Wi-Fi.

Remote Max reconnaît ta PS3 à son adresse. Si ta box le permet, réserve-lui toujours la même : tu la retrouveras à coup sûr,
avec son nom et son temps de jeu.

Si Windows te pose une question sur le pare-feu, autorise Remote Max sur les réseaux privés.

## Jouer

- **Monter un jeu** : dans **Jeux**, clique sur **Monter** à côté du jeu, puis sur **Lancer le jeu**. **Démonter** le retire.
  Si un jeu est déjà en route, Remote Max te demande s’il peut le quitter. Ce sont les jeux que webMAN MOD a trouvés sur le
  disque dur et sur les clés USB de la console.

- **Éjecter le disque**, dans **Console** : si un jeu est monté, ce bouton le démonte ; sinon, la PS3 rend le disque de son
  lecteur.

- **Pendant un transfert de fichiers**, aucun jeu ne se monte, ne se lance ni ne se démonte : webMAN MOD couperait la copie.
  Attends la fin, ou arrête le transfert dans **Fichiers**.

- **Un jeu ajouté n’apparaît pas ?** Dans **Console**, clique sur **Rafraîchir le XMB** : webMAN MOD refait sa liste.

- **Jeu PS2** : pendant qu’il tourne, webMAN MOD est arrêté et la PS3 ne répond plus. C’est normal : Remote Max la retrouve
  quand tu quittes le jeu.

- **Manette** : clique sur les boutons de la manette dessinée, ou utilise ton clavier ([touches](#raccourcis-clavier)). Trois
  boutons font les raccourcis de webMAN : son menu, sa liste des jeux et quitter le jeu. Elle sert surtout à te promener dans
  le menu de la console : elle passe par le réseau, elle n’est pas faite pour jouer.

- **Notifications** : 100 caractères au plus, avec une icône (Info, Succès ou Attention). Des messages tout prêts s’envoient
  en deux clics, et les derniers envoyés se reprennent d’un clic.

- **Captures** : le bouton **Prendre une capture**, ou **F12** n’importe où dans Remote Max. Elles vont dans
  `Images\Remote Max`, sauf si tu choisis un autre dossier dans **Paramètres › Captures**. webMAN MOD ne sait photographier
  que le menu de la PS3 (le XMB), pas un jeu en cours.

## Échanger des fichiers

L’écran **Fichiers** montre ton PC à gauche et ta PS3 à droite.

- Un **double-clic** sur un dossier l’ouvre ; sur un fichier, il le copie de l’autre côté. Tu peux aussi le sélectionner et
  appuyer sur Entrée, ou le glisser.
- Un **clic droit** ouvre le menu d’un élément : **Copier de l’autre côté**, **Supprimer**, et **Ouvrir** pour un dossier.
- Un transfert coupé reste dans la liste, avec la raison, tant que Remote Max est ouvert. **Réessayer** reprend une réception
  là où elle s’était arrêtée ; un envoi repart du début, car webMAN MOD efface le fichier incomplet. Il attend d’abord que ce
  soit fait, deux minutes au plus.
- Une clé USB en FAT32, le format que lit la PS3, n’accepte pas un fichier de **4 Go ou plus** : Remote Max te prévient avant
  de l’envoyer.
- **Supprimer** demande toujours une confirmation. Un fichier supprimé de la PS3 ne va dans aucune corbeille : il est perdu.
- Le système de la console (`/dev_flash`) est en **lecture seule** : Remote Max n’y change jamais rien.

## Éteindre et surveiller

- **Éteindre** et **Redémarrer** sont en bas de l’écran **Console**, et demandent une confirmation. Sauvegarde d’abord ta
  partie : le jeu en cours est fermé.

- **Minuteur d’arrêt** : dans 15 min, 30 min, 1 h, 2 h, ou à une heure précise. La télé peut te prévenir 5 minutes avant,
  avec un message. C’est Remote Max qui compte : si tu le fermes, le minuteur est annulé, et il te prévient. Réduit, il
  continue.

- **Alertes** : dans **Paramètres › Alertes**, choisis la température à ne pas dépasser (70, 75 ou 80 °C). Remote Max te
  prévient par une notification de Windows (sauf si l’écran **Console** est devant toi : tu y vois déjà la température), et
  peut aussi l’afficher sur la télé.

- **Zone de notification** : avec **Paramètres › Général › Réduire dans la zone de notification**, Remote Max continue de
  surveiller la PS3 et de compter ton temps de jeu, fenêtre fermée. Son icône, près de l’horloge de Windows, permet de le
  rouvrir, de prendre une capture, d’éteindre la PS3 ou de quitter.

## Raccourcis clavier

| Touche | Action |
|---|---|
| `Ctrl+1` à `Ctrl+6` | Ouvre un onglet : Console, Jeux, Manette, Fichiers, Notifications, Captures. |
| `F12` | Prend une capture, depuis n’importe quel écran. |
| `Entrée` | Action principale de l’écran. Sur un bouton, appuie sur ce bouton. |
| `Échap` | Dans les **Paramètres**, revient à l’écran d’avant ; pendant une attente de connexion, arrête d’attendre. Dans une carte (question, mise à jour…), la ferme sans rien faire. |
| `Tab` / `Maj+Tab` | Passe au contrôle suivant / précédent, entouré d’un contour bleu. |
| Flèches | Passent d’un choix à l’autre : lignes, options, sections des paramètres. |
| `Espace` | Appuie sur le bouton, coche la case, allume ou éteint l’interrupteur, ouvre une liste. |
| `Suppr` | Supprime le fichier choisi ou oublie la console (après une question), met la capture à la Corbeille, enlève un message de la liste, arrête un transfert. |
| Touche Menu ou `Maj+F10` | Ouvre le menu de l’élément choisi dans une liste, celui du clic droit. |
| `F5` | Relit la liste des jeux, ou les dossiers du PC et de la PS3. |
| `Ctrl+F` | Dans **Jeux**, va à la recherche. |
| `Retour arrière` | Dans **Fichiers**, remonte au dossier parent. |
| `Ctrl+Entrée` | Dans **Fichiers**, copie l’élément choisi de l’autre côté. |
| `F2` | Dans **Connexion**, renomme la console choisie. |
| `Ctrl+C` | Dans **Captures**, copie l’image choisie. |

Sur l’écran **Manette**, et là seulement, le clavier pilote la PS3 :

| Touche | Bouton de la PS3 | Touche | Bouton de la PS3 |
|---|---|---|---|
| Flèches | Croix directionnelle | `A` / `E` | L1 / R1 |
| `Entrée` | Croix | `Q` / `D` | L2 / R2 |
| `Échap` | Rond | `S` / `Espace` | SELECT / START |
| `T` / `C` | Triangle / Carré | `P` | Bouton PS |

Une lettre est celle que ton clavier écrit, quelle que soit sa disposition : sur un clavier QWERTY, `A` et `Q` ne sont donc
pas à la même place que sur un AZERTY.

## Mises à jour

- Au démarrage (réglage **Vérifier au démarrage**, activé par défaut) ou avec **Vérifier maintenant**, dans Paramètres ›
  Mises à jour, Remote Max regarde sur GitHub si une nouvelle version est publiée. Le canal **Stable** (par défaut) ne
  propose que les versions finales ; le canal **Bêta** propose aussi les préversions.

- Si une nouvelle version est trouvée, une **flèche ambre** apparaît en haut à droite, avec « Mise à jour X.Y.Z disponible »
  si la fenêtre est assez large. Un clic, puis **Installer maintenant** : Remote Max se ferme, le programme de mise à jour
  télécharge la version, l’installe en gardant une copie pour revenir en arrière en cas d’erreur, puis relance l’application.

- Une mise à jour ne touche **jamais** à tes données (dossier `data`), à tes réglages ni à tes captures.

- Chaque version est **signée** : une version dont la signature est absente ou invalide est refusée.

## Activité Discord

Quand l’application Discord est ouverte sur le PC, Remote Max peut montrer sur ton profil le **jeu PS3** auquel tu joues, sa
pochette et le temps de la partie, avec un bouton **Rejoindre le serveur Discord**, visible par les autres. L’adresse de ta
console, ses identifiants et tes fichiers n’y apparaissent **jamais** ; son nom, seulement si tu le demandes.

Pour choisir ce qui se voit : **Paramètres › Discord**, avec un aperçu. Pour tout cacher : **Paramètres › Général › Afficher
mon activité sur Discord**, puis **Enregistrer**. Sans Discord, Remote Max fonctionne normalement.

## Confidentialité

- Remote Max ne parle qu’à ta PS3 et, le temps d’une recherche, aux autres adresses de ton réseau local. Sur Internet, il ne
  contacte que **GitHub** (mises à jour) et **GameTDB** (pochette du jeu, si l’activité Discord est allumée).
- Aucun compte, aucune statistique, aucune publicité.
- Les identifiants de ta console (IDPS, PSID, adresse MAC) ne sont ni gardés, ni écrits dans un journal, ni montrés. Ne les
  donne à personne, et cache-les si tu partages une page de webMAN MOD.

## En cas de problème

| Problème | Solution |
|---|---|
| Ma PS3 n’apparaît pas dans la recherche | Vérifie qu’elle est allumée, que webMAN MOD est lancé et qu’elle est sur la même box que le PC (pas sur le Wi-Fi « invité », qui isole les appareils). Un VPN allumé sur le PC peut aussi la cacher : coupe-le pour essayer. Sinon, entre son adresse IP toi-même. |
| « La PS3 ne répond pas » | Son adresse a peut-être changé : relance une recherche. Pour essayer sans Remote Max, tape cette adresse dans ton navigateur : la page de webMAN MOD doit s’afficher. |
| « Un appareil répond à cette adresse, mais ce n’est pas webMAN MOD » | C’est l’adresse d’un autre appareil (la box, une imprimante…), ou webMAN MOD n’est pas lancé sur la PS3. |
| « webMAN MOD est en mode USER » | Appuie sur L2 + R2 + Triangle sur la manette : la console accepte de nouveau les commandes du PC. |
| « L’édition de webMAN MOD installée sur ta PS3 ne sait pas faire ça » | Il te faut l’édition **Full**. Sur la PS3, avec Internet, **webMAN Games › webMAN Setup › Update webMAN MOD** l’installe. Si la console est passée en édition Lite, L1 + R1 + Triangle revient à la précédente. |
| « webMAN MOD est occupé » | Il cherche les jeux, ou en monte un : attends un instant, puis réessaie. |
| « Ça ne marche que sur le XMB : quitte d’abord le jeu » | webMAN MOD ne sait pas photographier un jeu : quitte-le, puis reprends la capture. |
| Le ventilateur ne va pas à la vitesse choisie | webMAN MOD garde ses propres limites, mini et maxi : elles se changent dans ses réglages, sur la console. En cas de doute, remets **Auto**. |
| Mon temps de jeu est reparti de zéro | Ta box a sans doute donné une autre adresse à ta PS3, et Remote Max la prend pour une nouvelle console. L’ancien temps de jeu n’est pas perdu : il est gardé avec l’ancienne adresse. Pour que cela n’arrive plus, réserve une adresse fixe à la PS3 dans les réglages de ta box. |
| Un transfert échoue tout de suite | Si Windows te pose une question sur le pare-feu, autorise Remote Max. Si webMAN MOD demande un mot de passe pour les fichiers, enlève-le dans ses réglages, sur la PS3. |
| « … fait 4 Go ou plus » | Envoie ce fichier sur le disque dur de la console plutôt que sur une clé USB. |
| « Décompresse d’abord le fichier .zip » ou « Tes données iront dans Documents » au démarrage | Remote Max tourne depuis l’intérieur du `.zip`, ou depuis un dossier où il ne peut pas écrire : extrais tout le dossier ailleurs, dans Documents ou sur le Bureau par exemple, puis lance-le de là. Ce qu’il a déjà gardé dans Documents te suit. |
| « Le programme de mise à jour (« Remote Max Update.exe ») est introuvable dans le dossier « Tools » de l’application » | Remets le dossier `Tools`, avec `Remote Max Update.exe`, à côté de `Remote Max.exe`, ou retélécharge la dernière version et extrais-la par-dessus l’ancienne : ton dossier `data` reste en place. |
| « Une mise à jour de Remote Max est en cours d’installation » au lancement | Attends la fin : l’application se relance toute seule. Si la fenêtre de mise à jour affiche une erreur, ferme-la, puis relance l’application. |
| Ton activité n’apparaît pas sur Discord | L’application Discord doit être ouverte sur le même PC et autoriser le partage de ton activité (dans ses paramètres de confidentialité). Vérifie aussi **Afficher mon activité sur Discord** (Paramètres › Général). |

Une question ? Rejoins le [serveur Discord](https://discord.gg/TbFYvqsh5z). N’y montre jamais l’IDPS, le PSID ni l’adresse
MAC de ta console.

## Désinstaller

Supprime le dossier de l’application. Pour garder tes consoles et ton temps de jeu, ou pour continuer avec une version
extraite ailleurs, copie d’abord son sous-dossier `data`. Remote Max garde aussi, pour ton compte Windows :

| Emplacement | Contenu |
|---|---|
| `HKEY_CURRENT_USER\Software\RemoteMax` | Réglages. |
| `%LocalAppData%\Remote Max` | Journal des mises à jour. |
| `%TEMP%\RemoteMax` | Fichiers de travail des mises à jour. |
| `Documents\Remote Max` | Tes données, seulement si Remote Max n’a pas toujours pu écrire dans son dossier. |
| `Images\Remote Max` | Tes captures (ou le dossier choisi dans Paramètres › Captures). |

Tu peux supprimer cette clé du Registre Windows et ces dossiers ; regarde d’abord si tu veux garder tes captures. Rien n’est
installé sur la PS3 : il n’y a rien à y enlever.

## Crédits et licences

- **Remote Max** : © 2026 INF3C7ONxR7. Tous droits réservés.

- **[webMAN MOD](https://github.com/aldostools/webMAN-MOD)**, d’aldostools et de ses contributeurs (GPL-3.0), fait tout le
  travail du côté de la console. C’est un programme à part : Remote Max n’en contient aucune partie. Merci à eux.

- **Composants** : [HtmlAgilityPack](https://github.com/zzzprojects/html-agility-pack), © ZZZ Projects Inc. (MIT) ; la liste
  des icônes et des sons des notifications, reprise d’[arduino-ps3mapi](https://github.com/tbwcjw/arduino-ps3mapi), © 2025
  tbwcjw (MIT) ; [.NET](https://github.com/dotnet/runtime) (MIT).

- **Polices** [Nunito](https://github.com/googlefonts/nunito) et [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono)
  (SIL Open Font License 1.1) ; **icônes** [Lucide](https://github.com/lucide-icons/lucide) (ISC, et MIT pour celles issues
  de Feather).

- **Pochettes** de l’activité Discord : [GameTDB](https://www.gametdb.com).

- **Logos de GitHub et de Discord** (boutons de la carte « À propos ») : marques de GitHub, Inc. et de Discord Inc. Remote
  Max n’est ni affilié à GitHub ni à Discord, ni soutenu par eux.

Le texte de leurs licences est inclus dans les programmes.

Projet non officiel, sans lien avec Sony Interactive Entertainment. PlayStation et PS3 sont des marques de Sony Interactive
Entertainment. Utilise Remote Max avec ta propre console et tes propres jeux.

## Support

- Discord : [discord.gg/TbFYvqsh5z](https://discord.gg/TbFYvqsh5z)

Développé par **INF3C7ONxR7**.

---

## English

**Remote Max** controls your **PS3** from your PC, through **webMAN MOD**, on your local network. The interface is available
in French, English, and Spanish. It opens in French: click the gear icon at the top right (**Paramètres**), then **Général**,
pick **English** in the **Langue** list, and click **Enregistrer**. The interface switches to English right away, without
restarting.

**Requirements**: a Windows 10 or 11 (64-bit) PC, with nothing else to install (the .NET runtime is included) and no
administrator rights needed; a PS3 running [webMAN MOD](https://github.com/aldostools/webMAN-MOD), a free plugin for consoles
with custom firmware (CFW) or PS3HEN (Remote Max doesn’t contain or install it); and both on the same local network. Use the
**Full** edition of webMAN MOD if you can: **Standard** can’t take screenshots, **nonCobra** can’t take screenshots or mount
ISO games, and **Lite** has no controller, notifications, or screenshots.

**Features**: live CPU and RSX temperatures with charts, in °C or °F, and automatic or manual fan control · your PS3’s game
list, with search and a filter, to mount, launch, and unmount games · play time counted for each game · a virtual
controller, with the mouse or the keyboard · file transfers in both directions: an interrupted download resumes where it
stopped, an upload starts over · messages shown on the TV · screenshots of the console’s menu, in PNG or JPG · shutdown
timer · temperature alerts on the PC and on the TV · Discord activity · light, dark, or system theme · signed updates,
checked at startup and installed when you ask · keyboard shortcuts with a blue focus outline, and names and announcements
for screen readers such as Windows Narrator.

**Install**: download **`RemoteMax-win-x64.zip`** from the [latest release](../../releases/latest). You don’t need the other
files: the `.sig` file is used by the updater, and the Source code archives that GitHub adds to every release only contain
this page. Extract the whole zip into a folder you can write to (Documents or Desktop, for example) to get the
**`RemoteMax-win-x64`** folder, keep it as is, and run **`Remote Max.exe`**. The executables aren’t Authenticode-signed, so
Windows SmartScreen may show “Windows protected your PC”: click **More info**, then **Run anyway**.

```
RemoteMax-win-x64\
├─ Remote Max.exe               the app
├─ LICENSE                      Remote Max license
├─ data\                        your data: known consoles, play time, recent messages, game sizes
└─ Tools\
   └─ Remote Max Update.exe     updater
```

Remote Max keeps your consoles and play time **in its own folder**, so it must be able to write there. **Avoid
`C:\Program Files`**: the app can’t write there, and keeps your data in `Documents\Remote Max` instead (it tells you so at
startup). The same happens in any folder where Windows doesn’t let it write, and if you run it **from inside the zip**
without extracting it. Once the app is in a good place, it picks that data up on its own.

**Connect your PS3**: turn the console on (with PS3HEN, enable HEN first), then open Remote Max: as long as no console is
connected, it searches your network as soon as it starts. Click **Connect** when your PS3 appears. If it doesn’t show up, enter its IP address yourself: on the PS3, it’s in **Settings › Network Settings › Settings and
Connection Status List**. Keep port 80, unless you changed it in webMAN. If Windows asks about the firewall, allow Remote Max
on private networks.

**Good to know**: on the PS3, with an internet connection, **webMAN Games › webMAN Setup › Update webMAN MOD** installs the
Full edition. While a PS2 game is running, webMAN MOD is stopped and the PS3 doesn’t respond: that’s normal, and Remote Max
finds it again when you quit the game. PS1 and PS2 games don’t count toward play time, because webMAN MOD doesn’t say
they’re running. **Eject the disc**, on the Console screen, unmounts the mounted game; with no game
mounted, the PS3 ejects the disc in its drive. During a file transfer, no game can be mounted, launched, or unmounted, because
webMAN MOD would cut the transfer: wait for it to finish, or stop it in Files. Right-click a file, a folder, a game, or a
console for its menu. Screenshots only work on the console’s menu (the XMB), not in a game. A FAT32 USB drive can’t hold a
file of 4 GB or more: send it to the console’s hard drive. The console’s system folder (`/dev_flash`) is read-only, and
deleting a file always asks for confirmation, because the PS3 has no recycle bin. The shutdown timer runs in Remote Max: it
stops if you close the app, which warns you first.

**Keyboard**: Ctrl + 1 to Ctrl + 6 open the tabs, and F12 takes a screenshot from any screen. In a list, Delete removes the
selected item, and asks first if it would be lost; the Menu key or Shift + F10 opens its menu, like a right-click. F5
reloads the games or the folders, Ctrl + F searches the games, Backspace opens the parent folder, Ctrl + Enter copies the
selected file to the other side, F2 renames a console, and Ctrl + C copies a screenshot. On the Controller screen, and only
there, the keyboard controls the PS3: arrows for the directional buttons, Enter for Cross, Esc for Circle, T and C for
Triangle and Square, A and E for L1 and R1, Q and D for L2 and R2, S for SELECT, Space for START, and P for the PS button.
Letters are the ones your keyboard types, whatever its layout.

**Updates**: the app checks GitHub at startup or when you ask, in Settings › Updates. The **Stable** channel (the default)
offers only final releases; **Beta** also offers pre-releases. When there is a new version, an amber arrow appears at the top
right, with “Update X.Y.Z available” if the window is wide enough: click it, then **Install now**. The app closes, and the
updater downloads and installs the new version, keeping a copy to roll back if anything goes wrong, then restarts the app. It
never touches your data (the `data` folder), your settings, or your screenshots. A release whose signature is missing or
invalid is refused.

**Discord activity**: with the Discord app open on the PC, your Discord profile can show the PS3 game you’re playing, its
cover, and the session time, with a **Join the Discord server** button that others can see. Your console’s address, its
identifiers, and your files never appear there; its name only does if you ask for it. To hide everything: Settings ›
General › **Show my activity on Discord**, then **Save**.

**Privacy**: Remote Max only talks to your PS3 and, during a search, to the other addresses on your local network. On the
internet, it only contacts GitHub (updates) and GameTDB (game covers, if Discord activity is on). No account, no usage
statistics, no ads. Your console’s identifiers (IDPS, PSID, MAC address) are never kept, logged, or shown.

**Uninstall**: delete the app folder (copy its `data` subfolder first to keep your consoles and play time). Settings are in
the registry key `HKEY_CURRENT_USER\Software\RemoteMax`, the update log in `%LocalAppData%\Remote Max`, the update working
files in `%TEMP%\RemoteMax`, your screenshots in `Pictures\Remote Max` (unless you chose another folder), and your data in
`Documents\Remote Max` if the app couldn’t write to its own folder. Nothing is installed on the PS3.

**Credits and licenses**: Remote Max: © 2026 INF3C7ONxR7. All rights reserved. webMAN MOD, by aldostools and its contributors
(GPL-3.0), is a separate program: Remote Max contains no part of it. Components:
[HtmlAgilityPack](https://github.com/zzzprojects/html-agility-pack), © ZZZ Projects Inc. (MIT); the list of notification
icons and sounds from [arduino-ps3mapi](https://github.com/tbwcjw/arduino-ps3mapi), © 2025 tbwcjw (MIT);
[.NET](https://github.com/dotnet/runtime) (MIT); the [Nunito](https://github.com/googlefonts/nunito) and [JetBrains
Mono](https://github.com/JetBrains/JetBrainsMono) fonts (SIL Open Font License 1.1);
[Lucide](https://github.com/lucide-icons/lucide) icons (ISC, and MIT for those derived from Feather). Their license texts are
included in the programs. GitHub and Discord logos are trademarks of GitHub, Inc. and Discord Inc. Unofficial project, not
affiliated with Sony Interactive Entertainment. PlayStation and PS3 are trademarks of Sony Interactive Entertainment. Use
Remote Max with your own console and your own games.

**Support**: [Discord](https://discord.gg/TbFYvqsh5z) · Developed by **INF3C7ONxR7**.
