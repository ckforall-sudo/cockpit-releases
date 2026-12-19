# Cockpit

**Français** · [English](#english)

Cockpit est le tableau de bord de votre Mac : processeur, mémoire, disque, réseau, énergie et sauvegarde, en direct, dans une interface soignée. Une jolie alternative au Moniteur d'activité.

Ce dépôt ne contient que les versions publiées de l'app (onglet **Releases**). Le code source n'y est pas.

## Installation

1. Ouvrez l'onglet **Releases** et téléchargez `Cockpit-<version>.dmg` de la dernière version.
2. Ouvrez le DMG et glissez **Cockpit** dans **Applications**.
3. Lancez Cockpit depuis Applications : la fenêtre s'ouvre et une icône apparaît dans la barre de menus.

Configuration requise : **macOS 14 Sonoma ou plus récent**, Apple silicon.

L'app est signée Developer ID et notarisée par Apple. Elle vérifie les mises à jour à chaque lancement puis une fois par jour, et les installe d'elle-même : chaque mise à jour est signée.

## Vie privée et sécurité

- Cockpit est en **lecture seule** : il ne modifie rien sur votre Mac et n'envoie aucune donnée personnelle.
- Aucun port n'est ouvert par défaut. Le partage web sur le réseau local est une case à cocher, désactivée au départ ; il reste en lecture seule et limité au réseau local.
- Seule connexion sortante : la recherche des mises à jour (HTTPS).

## Vérifier le téléchargement (SHA-256)

Chaque version publie un fichier `SHA256SUMS`. Placez-le dans le même dossier que le DMG, puis dans le Terminal :

```bash
shasum -a 256 -c SHA256SUMS
```

La réponse attendue est `Cockpit-<version>.dmg: OK`. Toute autre réponse veut dire que le fichier est abîmé ou n'est pas celui publié : ne l'ouvrez pas.

Pour vérifier la signature d'Apple, une fois l'app dans Applications :

```bash
spctl -a -vv /Applications/Cockpit.app
```

La réponse attendue est `accepted` et `source=Notarized Developer ID`.

## Désinstallation

Quittez Cockpit (menu **Quitter Cockpit**, ou l'icône de la barre de menus), puis mettez l'app à la Corbeille. Si vous aviez activé « Ouvrir à la connexion », désactivez-le avant, dans le menu de l'icône.

## Licence

© 2026 Christophe Kadri. Tous droits réservés.

- L'app est mise à disposition gratuitement, pour un usage personnel ou professionnel.
- La redistribution du binaire, modifié ou non, est interdite sans accord écrit. Partagez plutôt le lien de ce dépôt.
- Il est interdit de décompiler l'app ou d'en reprendre le code, sauf là où la loi l'autorise.
- L'app est fournie « telle quelle », sans aucune garantie. L'auteur n'est pas responsable des dommages liés à son usage.

---

## English

Cockpit is your Mac's dashboard: processor, memory, disk, network, power and backup, live, in a polished interface. A good-looking alternative to Activity Monitor.

This repository only holds the published builds of the app (**Releases** tab). The source code is not here.

### Installation

1. Open the **Releases** tab and download `Cockpit-<version>.dmg` from the latest release.
2. Open the DMG and drag **Cockpit** into **Applications**.
3. Launch Cockpit from Applications: the window opens and an icon appears in the menu bar.

Requirements: **macOS 14 Sonoma or later**, Apple silicon.

The app is signed with Developer ID and notarized by Apple. It checks for updates at every launch, then once a day, and installs them by itself: every update is signed.

### Privacy and security

- Cockpit is **read-only**: it changes nothing on your Mac and sends no personal data.
- No port is opened by default. Web sharing on the local network is a checkbox, off at first; it stays read-only and limited to the local network.
- The only outgoing connection is the update check (HTTPS).

### Verify the download (SHA-256)

Each release ships a `SHA256SUMS` file. Put it in the same folder as the DMG, then in Terminal:

```bash
shasum -a 256 -c SHA256SUMS
```

You should see `Cockpit-<version>.dmg: OK`. Any other answer means the file is damaged or is not the published one: do not open it.

To check Apple's signature once the app is in Applications:

```bash
spctl -a -vv /Applications/Cockpit.app
```

You should see `accepted` and `source=Notarized Developer ID`.

### Uninstall

Quit Cockpit (menu bar icon, or the Cockpit menu), then move the app to the Trash. If you turned on “Open at login”, turn it off first, from the icon's menu.

### License

© 2026 Christophe Kadri. All rights reserved.

- The app is provided free of charge, for personal or professional use.
- Redistributing the binary, modified or not, is not allowed without written permission. Share a link to this repository instead.
- You may not decompile the app or reuse its code, except where the law allows it.
- The app is provided “as is”, without any warranty. The author is not liable for any damage arising from its use.
