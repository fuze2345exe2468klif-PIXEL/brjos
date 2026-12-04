# NOVA OS 1.0 Alpha

**NOVA OS** est une distribution Linux personnalisée basée sur Arch Linux et KDE Plasma. Elle propose une interface sombre, un fond d'écran original, Firefox sous le nom **NOVA Web**, des applications de bureau et Wine pour essayer certains logiciels Windows.

## Télécharger l'ISO

1. Ouvre l'onglet [Actions](../../actions).
2. Choisis la dernière exécution **Build NOVA OS ISO** terminée avec succès.
3. Dans **Artifacts**, télécharge **NOVA-OS-1.0-ISO**.
4. Décompresse l'archive ZIP pour obtenir le fichier ISO et son empreinte SHA256.

L'artefact de compilation est conservé temporairement par GitHub Actions. Chaque modification du projet sur la branche `main` déclenche une nouvelle compilation.

## Démarrer la version Live

- Démarre le PC depuis une clé USB créée avec l'ISO.
- Le compte de démonstration est `nova` (connexion automatique).
- Le bureau utilise KDE Plasma.
- Le raccourci **Bienvenue dans NOVA OS** explique les fonctions de cette version.

## Applications incluses

- Firefox / NOVA Web
- LibreOffice
- VLC
- Dolphin, Kate, Okular, Gwenview et les outils KDE
- Discover et Flatpak
- Wine, Winetricks et DOSBox pour la compatibilité avec certains programmes anciens ou Windows

## Construire soi-même

La compilation est automatisée avec GitHub Actions. Tu peux aussi lancer manuellement le workflow depuis l'onglet Actions avec **Run workflow**.

## Limites importantes

- NOVA OS est une distribution Arch Linux personnalisée, pas un noyau développé de zéro.
- Cette version est une **Alpha Live** destinée aux essais.
- Wine ne fait pas fonctionner tous les fichiers `.exe`. Les pilotes Windows ne sont pas compatibles.
- Cette image ne contient pas encore un installateur graphique dédié à NOVA OS. Ne l'installe pas sur ton disque principal sans sauvegarder tes données et vérifier le matériel.
- Teste d'abord l'ISO dans une machine virtuelle ou depuis une clé USB en mode Live.
