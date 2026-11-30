# EVA’Lang pour Windows

EVA’Lang permet de préparer des grilles d’évaluation orale et d’imprimer une fiche par étudiant.

## Installation

1. Fermez EVA’Lang et exécutez [l’installateur Windows x64 de l’édition Python](https://github.com/Oli5465/EVA-Lang-distribution/releases/latest/download/EVA-Lang-Installer-Python-x64.exe). Il installe Python 3.14 si nécessaire. Prévoyez une connexion Internet pour cette première installation.
2. Ouvrez **EVA-Lang (Python)** sur le Bureau. La version installée figure dans **Paramètres → Autres**.

Si vous utilisez déjà le lanceur Python avec mise à jour automatique, fermez et rouvrez EVA’Lang. Le lanceur vérifie l’empreinte du ZIP et teste le démarrage avant d’activer la nouvelle version. Hors ligne, la version locale s’ouvre. Si votre ancien raccourci ne recherche pas les mises à jour Python, exécutez une fois l’installateur ci-dessus.

Pour une installation manuelle avec Python 3.14 x64, extrayez le [ZIP de l’édition Python](https://github.com/Oli5465/EVA-Lang-distribution/releases/latest/download/EVA-Lang-Python-Windows.zip) dans `%LOCALAPPDATA%\Programs` puis lancez `EVA-Lang\Installer.bat`. Les fichiers et les sources de chaque version sont disponibles dans les [publications officielles](https://github.com/Oli5465/EVA-Lang-distribution/releases).

## Documents et désinstallation

Le dossier **Documents/EVA-Lang** accueille les fichiers de travail. Vous pouvez choisir une autre destination dans **Paramètres → Général**. Les bases qui contiennent vos grilles, listes et évaluations restent dans le profil de l’utilisateur.

Pour l’ancienne édition compilée installée depuis le menu Démarrer, fermez EVA’Lang puis ouvrez **Paramètres Windows → Applications → EVA’Lang → Désinstaller**. Vos bases et vos documents sont conservés.

L’édition Python utilise le raccourci **EVA-Lang (Python)** sur le Bureau. L’assistant installe ses fichiers dans `%LOCALAPPDATA%\Programs\EVA-Lang`. Le journal du lanceur se trouve dans `%LOCALAPPDATA%\EVA-Lang-lanceur\lanceur.log`.
