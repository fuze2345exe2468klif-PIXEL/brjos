# BRJ OS 1.0 Alpha

BRJ OS est une distribution Linux personnalisée basée sur Arch Linux, avec KDE Plasma, une présentation inspirée de Windows 11, le lanceur BRJ Web (Chromium) et Wine pour la compatibilité avec certaines applications Windows.

## Construire l'ISO sur GitHub

1. Ouvre l'onglet **Actions** du dépôt.
2. Sélectionne **Build BRJ OS ISO**.
3. Clique sur **Run workflow**, puis confirme.
4. Attends la fin du travail.
5. Ouvre l'exécution terminée et télécharge l'artefact **BRJ-OS-1.0-ISO**.

Une compilation se lance également à chaque push sur la branche main qui modifie les fichiers du projet.

## Session Live

L'image démarre avec une session KDE Plasma et un utilisateur live nommé `brj`, configuré pour la connexion automatique. Cette image est destinée aux tests. Ne l'utilise pas comme système de production sans ajouter un véritable installateur, revoir les paramètres de sécurité et tester le matériel.

## Contenu

- Arch Linux x86_64 et profil archiso releng
- KDE Plasma et SDDM
- Chromium lancé par le raccourci BRJ Web
- Associations HTTP/HTTPS par défaut vers BRJ Web
- Wine et Winetricks (compatibilité variable selon les logiciels)
- Construction ISO automatisée par GitHub Actions

**État : Alpha.** BRJ Web est actuellement une marque et un lanceur Chromium, pas encore un navigateur indépendant. Le bureau utilise KDE Plasma avec les paramètres de base ; le thème Windows 11 et les applications BRJ dédiées seront développés ensuite. Wine ne garantit pas le fonctionnement de tous les fichiers .exe.
