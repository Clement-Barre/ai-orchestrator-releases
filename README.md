# AI Orchestrator : versions publiées

AI Orchestrator est une application Windows qui fait travailler Claude Code, Codex CLI et Antigravity sur vos projets. Elle répartit les tâches, surveille les limites de chaque abonnement et demande votre accord avant de fusionner quoi que ce soit. Une application Android permet de suivre et de piloter le tout à distance.

Ce dépôt contient seulement les fichiers d'installation et les notes de chaque version. Le code est ailleurs.

## Installer

Ouvrez la [dernière version](https://github.com/Clement-Barre/ai-orchestrator-releases/releases/latest), puis :

- **sur le PC (Windows 10 ou 11)** : téléchargez `AI-Orchestrator_…_x64-setup.exe` et lancez-le. Les versions suivantes s'installent ensuite depuis l'application, qui vérifie la signature de chaque mise à jour ;
- **sur le téléphone (Android 8 ou plus)** : téléchargez `AIOrchestrator-telephone.apk` et ouvrez-le. Android vous demande d'autoriser l'installation depuis le navigateur. Les mises à jour se font ensuite depuis l'application, sans désinstaller.

Les autres fichiers (`.sig`, `latest.json`) servent aux mises à jour automatiques : vous n'avez pas à les télécharger.

## Historique des versions

Le détail de chaque version est sur sa page.

| Version | En bref |
|---|---|
| [0.6.0](https://github.com/Clement-Barre/ai-orchestrator-releases/releases/tag/v0.6.0) | **Tenir toute la semaine.** Chaque IA n'utilise que 80 % de sa limite de 7 jours, étalés jusqu'à sa remise à zéro, avec un plafond de 75 % sur 5 h. Le reste est votre réserve. Trois profils (Endurance, Équilibré, Puissance), un tableau de bord en page d'accueil sur le PC et le téléphone, les jetons comptés, plus de sous-agents, un cerveau de projet plus sobre. Les alertes de limite ne tournent plus en boucle. |
| [0.5.0](https://github.com/Clement-Barre/ai-orchestrator-releases/releases/tag/v0.5.0) | **Les tâches au centre.** La page Tâches devient l'accueil, chaque tâche en attente dit pourquoi, une fusion d'essai avant chaque accord, des limites avec prévision. Le téléphone se met à jour dès qu'une tâche change, avec notifications et empreinte pour accorder. Plus de fenêtre noire d'Antigravity. |
| [0.4.3](https://github.com/Clement-Barre/ai-orchestrator-releases/releases/tag/v0.4.3) | Les quotas de Codex sont lus par le web, sans lancer Codex. Un cerveau par défaut pour tous les projets. |
| [0.4.2](https://github.com/Clement-Barre/ai-orchestrator-releases/releases/tag/v0.4.2) | L'application du téléphone se met à jour sans désinstallation. Jauges plus lisibles. |
| [0.4.1](https://github.com/Clement-Barre/ai-orchestrator-releases/releases/tag/v0.4.1) | Quotas d'Antigravity, modèles Gemini regroupés, dépôt GitHub créé en un clic, menu repliable. |
| [0.4.0](https://github.com/Clement-Barre/ai-orchestrator-releases/releases/tag/v0.4.0) | **Comptes et cerveaux.** Plusieurs comptes par IA, Antigravity comme troisième IA, un cerveau par projet qui découpe le travail en tâches, le fil en direct de chaque tâche, 15 types de tâches, le mode sombre. |
| [0.3.0](https://github.com/Clement-Barre/ai-orchestrator-releases/releases/tag/v0.3.0) | **Répartition et limites.** Trois modèles par règle, le travail réparti entre Claude et Codex, une pause automatique près des limites avec reprise après la remise à zéro. Première application Android. |
| [0.2.2](https://github.com/Clement-Barre/ai-orchestrator-releases/releases/tag/v0.2.2) | Alfred peut lancer ses tâches, créer les dépôts GitHub et ouvrir les pull requests sans attendre votre accord (il ne fusionne jamais). Interface adaptée aux fenêtres étroites. |
| [0.2.1](https://github.com/Clement-Barre/ai-orchestrator-releases/releases/tag/v0.2.1) | Les quotas de Claude sont lus automatiquement toutes les 5 minutes. |
| [0.2.0](https://github.com/Clement-Barre/ai-orchestrator-releases/releases/tag/v0.2.0) | **Alfred et les mises à jour.** Alfred (un Dot ChatGPT) peut créer des projets et des tâches par un dépôt GitHub privé. L'application se met à jour toute seule. |
