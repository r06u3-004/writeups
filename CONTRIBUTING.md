# Contribuer

Merci de l'intérêt porté à ce dépôt ! Les contributions sont les bienvenues, qu'il s'agisse de corrections, d'améliorations de writeups existants ou de nouveaux contenus.

## Règles générales

- Garder un ton **éducatif** et respectueux.
- Ne jamais publier de **flags réels**, d'identifiants, de tokens ou de données sensibles. Utiliser `REDACTED`.
- Ne pas inclure de contenu illégal, de malware actif ou d'instructions visant des systèmes réels sans autorisation.
- Vérifier que le contenu respecte les conditions d'utilisation de la plateforme concernée (HTB, THM, PortSwigger, etc.).

## Structure et nommage

- Placer chaque writeup dans le dossier correspondant à sa plateforme et à sa catégorie.
- Un sous-dossier par machine, challenge ou room si plusieurs fichiers sont nécessaires :
  ```text
  HTB/Machines/Linux/NomDeLaMachine/
  ├── README.md
  └── assets/
  ```
- Nommer les fichiers de manière explicite, par exemple `NomDeLaMachine_HTB.md` ou `NomDeLaRoom_THM.md`.
- Utiliser le format **Markdown** (`.md`).
- Stocker les images et scripts dans un sous-dossier `assets/` à côté du writeup.

## Contenu d'un writeup

Un writeup devrait contenir, lorsque pertinent :

1. **Titre** et plateforme concernée.
2. **Contexte** : difficulté, catégorie, OS, date de résolution.
3. **Reconnaissance** : scans, énumération, découvertes.
4. **Exploitation** : étapes, commandes et captures.
5. **Post-exploitation** : élévation de privilèges, pivoting, etc.
6. **Leçons retenues** : techniques clés et points d'amélioration.

## Soumettre une contribution

1. Forker le dépôt.
2. Créer une branche dédiée :
   ```bash
   git checkout -b feat/nouveau-writeup
   ```
3. Ajouter ou modifier les fichiers concernés.
4. Commiter avec un message clair :
   ```bash
   git commit -m "feat: ajout du writeup HTB - NomDeLaMachine"
   ```
5. Pousser la branche et ouvrir une **pull request** en décrivant les changements.

## Signaler un problème

Ouvrir une issue en précisant :

- le fichier ou le dossier concerné ;
- le problème rencontré (erreur, lien mort, contenu sensible, etc.) ;
- la correction suggérée si possible.

## Licence des contributions

Toute contribution est publiée sous la licence **MIT** du dépôt. Voir [LICENSE](LICENSE).
