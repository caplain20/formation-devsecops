# Progression DevSecOps — mise à jour : 2026-12-07

Jour actuel : 5 — dernière séance : 2026-12-07
Mode : standard (phase 1 en cours complets, choix de l'apprenant) — sprint stage suspendu
Phase en cours : 1 Fondations — Module en cours : M01 Linux (leçon 4/6 terminée)

## Choix de déroulé
- Phase 1 (M01 → M06) en cours complets avec pratique, chaque leçon en entier
- Projets fil rouge décalés, en grande partie pendant le stage
- Pas de certification pour l'instant : priorité à l'apprentissage
- Exercices : un seul à la fois ; ligne « 🎯 Ce que tu dois faire » en tête ; étapes en tableau courtes ; questions sous forme de phrases à compléter ou de choix (plus de questions ouvertes « avec tes mots »)
- Portfolio : notes de module conservées dans le repo ; pas de copie des projets fil rouge (simple lien depuis le README)
- Programme complet : PROGRAMME.md (fichier du Projet, à ajouter au repo)
- Point d'étape rythme : si la phase 1 n'a pas atteint M03 vers le 20 déc. 2026, réajuster

## Modules validés
Aucun pour l'instant.

## Portfolio
- Repo formation-devsecops publié (https://github.com/caplain20/formation-devsecops) — 4 commits (jours 1 à 4)
- Email de commit masqué (adresse noreply GitHub) + blocage des push exposant l'email
- Projet fil rouge lié : veille-devsecops-n8n (repo séparé)
- À faire : commit du jour 5 + PROGRAMME.md ; créer modules/M01-linux/notes.md

## Retour de l'apprenant
- J4 : consignes et questions « avec tes mots » jugées floues → format changé le J5
- J5 : phrases à compléter jugées mieux ; consignes « 🎯 » jugées claires « en partie » → demander ce qui reste flou au prochain bilan
- Fatigue visible après ~3 h : proposer une vraie pause vers 2 h 30

## Points faibles à réviser
- systemctl daemon-reload après modification d'un fichier d'unité (oublié dans la synthèse J5) — révision J+1 (2026-12-08)
- SIGTERM (15, kill par défaut, arrêt propre) vs SIGINT (2, Ctrl+C) vs SIGKILL (9, brutal, arrêt anormal) — révision J+1
- Lire une ligne de journal : date, nom de la machine (hostname), programme[PID], message — révision J+3
- Filtrer un journal (grep, grep -v) au lieu de lire les N dernières lignes au hasard — révision J+3
- Règle de la première catégorie : réussie (phrases à trous 5/5 le J5) — révision J+3 (2026-12-10)
- Groupe principal dans /etc/passwd, membres secondaires dans /etc/group : réussi le J5 — révision J+7
- Codes de retour 0 = succès : réussi le J5 — révision J+7
- x sans r sur un dossier ; visudo ; su - vs sudo — révision 2026-12-08
- umask (droits des nouveaux fichiers) — à approfondir plus tard
- Précision : recopier le mot exact d'un message, noter les nombres en entier, utiliser Tab — en continu
- « ~ » n'est pas un chemin relatif ; noyau ≠ ordonnanceur — révision 2026-12-08
- Chemins relatifs vers une autre branche — révision 2026-12-10

## Derniers scores
- Jour 1 : quiz 5/5
- Jour 2 : rappel actif 3,5/5 ; exercice /bin/false 4/4 ; quiz 5/5
- Jour 3 : rappel actif 2/3 ; calculs octaux 2/3 ; quiz 4/5
- Jour 4 : rappel actif 3/5 ; quiz 4/5
- Jour 5 : rappel actif 2/3 (règle 1re catégorie redemandée, puis 5/5 en phrases à trous) ; quiz 4/5

## Sécurité appliquée sur la machine
- 2026-12-01 : clé AWS en clair supprimée et révoquée dans IAM
- 2026-12-04 : ~/.aws passé de 755 à 700 ; audit ~/.ssh conforme (700, clé privée 600)
- 2026-12-05 : lab utilisateurs/groupes/sudo entièrement nettoyé
- 2026-12-07 : service de test heartbeat (DynamicUser + durcissement, note 8.1 vs chronyd 3.9) créé puis supprimé
- Constat : machine non redémarrée depuis le 2026-11-27 → correctifs du noyau non appliqués (à voir en leçon 5)
- À savoir pour M07 : l'utilisateur est membre du groupe docker (équivalent root)

## Événements prioritaires
- Candidature stage SRE/DevOps chez Theodo Cloud (Paris) : envoyée le 30 nov. 2026
- Candidature stage administrateur systèmes et réseaux chez Parthena Consultant : en cours
- Stage de 6 mois visé à partir de février 2027
- Premier bilan hebdo : au début de la prochaine séance

## Option anglais
Activée (explication hebdomadaire en anglais à faire au bilan)

## Prochaine leçon
Jour 6 : (1) bilan hebdo n° 1 (acquis, points faibles, rythme réel vs prévu, ce qui reste flou dans les consignes, 1re explication en anglais) ; (2) rappel actif (daemon-reload, signaux, lecture de journal) ; (3) M01 leçon 5 — journaux et paquets (journalctl, dnf, mises à jour, redémarrage noyau)

## Rythme
Variable : 2 h minimum, certains jours 5 h ou plus (J4 : ~5 h 30 ; J5 : ~5 h avec pauses)
