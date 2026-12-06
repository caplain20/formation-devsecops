# Progression DevSecOps — mise à jour : 2026-12-06

Jour actuel : 4 — dernière séance : 2026-12-05 (jusqu'à 1 h le 2026-12-06)
Mode : standard (phase 1 en cours complets, choix de l'apprenant) — sprint stage suspendu
Phase en cours : 1 Fondations — Module en cours : M01 Linux (leçon 3/6 terminée)

## Choix de déroulé
- Phase 1 (M01 → M06) en cours complets avec pratique, chaque leçon en entier
- Projets fil rouge décalés, en grande partie pendant le stage
- Pas de certification pour l'instant : priorité à l'apprentissage
- Exercices : un seul à la fois, étapes en tableau, réponses sous forme de fiche à remplir
- Portfolio : notes de module conservées dans le repo ; pas de copie des projets fil rouge (simple lien depuis le README)
- Programme complet : PROGRAMME.md (fichier du Projet, à ajouter au repo)
- Point d'étape rythme : si la phase 1 n'a pas atteint M03 vers le 20 déc. 2026, réajuster

## Modules validés
Aucun pour l'instant.

## Portfolio
- Repo formation-devsecops publié (https://github.com/caplain20/formation-devsecops) — 3 commits (jours 1 à 3)
- Email de commit masqué (adresse noreply GitHub) + blocage des push exposant l'email
- Projet fil rouge lié : veille-devsecops-n8n (repo séparé)
- À faire : commit du jour 4 ; ajouter PROGRAMME.md ; créer modules/M01-linux/notes.md

## Retour de l'apprenant à traiter
- Jour 4 : exercices jugés « pas clairs » et question 3 du quiz jugée ambiguë → demander précisément ce qui était flou en début de séance et ajuster
- Signes de fatigue après ~3 h (erreurs de frappe, mauvaises lignes copiées) : proposer une pause réelle vers 2 h 30

## Points faibles à réviser
- Règle « une seule catégorie, la première qui correspond » : ratée 2 fois (quiz J3, rappel J4), prouvée en pratique le J4, mais synthèse non rédigée — révision J+1 (2026-12-07), J+3, J+7
- Groupe principal = GID dans /etc/passwd ; /etc/group liste les groupes et leurs membres SECONDAIRES (confusion inversée dans la synthèse J4) — révision J+1
- Codes de retour : 0 = succès, autre = échec (confusion « 1 = réussite » le J4) — révision J+1
- Catégorie « autres » quand on n'est ni propriétaire ni membre du groupe (confusion J4) — révision J+1
- x sans r sur un dossier : on peut ouvrir un fichier dont on connaît le nom, sans lister — révision J+3
- visudo = vérifie la syntaxe avant d'enregistrer ; fichiers sudoers.d en 0440 — révision J+3
- su - (devenir un utilisateur) vs sudo (une commande en root) — révision J+3
- umask : décide des droits des nouveaux fichiers (setgid ne règle que le groupe) — à approfondir plus tard
- Précision de frappe : utiliser Tab, vérifier le chemin, copier la sortie complète ; history pour vérifier ce qui a été tapé — en continu
- Lire les journaux : vérifier que les lignes concernent l'événement cherché, filtrer avec grep — révision J+3
- Masquer l'email = option GitHub ET git config user.email noreply — révision 2026-12-06
- « ~ » n'est pas un chemin relatif ; noyau ≠ ordonnanceur — révision 2026-12-07
- Chemins relatifs vers une autre branche — révision J+7 (2026-12-10)
- Acquis : sauvegarde nano, octal ↔ lettres (2/2 le J4), syntaxe git commit

## Derniers scores
- Jour 1 : quiz 5/5
- Jour 2 : rappel actif 3,5/5 ; exercice /bin/false 4/4 ; quiz 5/5
- Jour 3 : rappel actif 2/3 ; calculs octaux 2/3 ; quiz 4/5 (Q3 ratée : première catégorie)
- Jour 4 : rappel actif 3/5 (Q1 première catégorie ratée) ; quiz 4/5 (Q3 setgid ratée, formulation jugée ambiguë)

## Sécurité appliquée sur la machine
- 2026-12-01 : clé AWS en clair supprimée et révoquée dans IAM
- 2026-12-04 : ~/.aws passé de 755 à 700 ; audit ~/.ssh conforme (700, clé privée 600)
- 2026-12-05 : lab utilisateurs/groupes/sudo entièrement nettoyé (stagiaire, groupe projet, /srv/projet, règle sudoers.d supprimés)
- À savoir pour M07 : l'utilisateur est membre du groupe docker (équivalent root)

## Événements prioritaires
- Candidature stage SRE/DevOps chez Theodo Cloud (Paris) : envoyée le 30 nov. 2026
- Candidature stage administrateur systèmes et réseaux chez Parthena Consultant : en cours
- Stage de 6 mois visé à partir de février 2027
- Premier bilan hebdo à faire vers le 2026-12-08

## Option anglais
Activée

## Prochaine leçon
Jour 5 : (1) retour sur ce qui était flou au J4 ; (2) commit du jour 4 + PROGRAMME.md ; (3) rappel actif (première catégorie, passwd/group, codes de retour) ; (4) M01 leçon 4 — processus et systemd

## Rythme
Variable : 2 h minimum, certains jours 5 h ou plus (J4 : ~5 h 30)
