# Progression DevSecOps — mise à jour : 2026-12-10

Jour actuel : 6 — dernière séance : 2026-12-08 → 2026-12-10 (séance étalée sur 3 jours)
Mode : standard (phase 1 en cours complets, choix de l'apprenant) — sprint stage suspendu
Phase en cours : 1 Fondations — Module en cours : M01 Linux (leçon 5/6 terminée)

## Choix de déroulé
- Phase 1 (M01 → M06) en cours complets avec pratique, chaque leçon en entier
- Projets fil rouge décalés, en grande partie pendant le stage
- Pas de certification pour l'instant : priorité à l'apprentissage
- Exercices : un seul à la fois ; ligne « 🎯 Ce que tu dois faire » ; encadré « 🆕 Nouvelles commandes » AVANT l'exercice (aucune notion nouvelle dans les tableaux) ; démonstration commentée avant de pratiquer ; questions en phrases à compléter
- Pour chaque nouvelle sortie de commande : donner un schéma « comment la lire »
- Commit quotidien : journal + PROGRESSION.md uniquement, méthode nano + copier-coller. PROGRAMME.md reste dans le Projet (claude/PROGRAMME.md)
- Rythme : garder les longues séances (choix du bilan hebdo n° 1)
- Point d'étape rythme : si la phase 1 n'a pas atteint M03 vers le 20 déc. 2026, réajuster

## Modules validés
Aucun pour l'instant.

## Portfolio
- Repo formation-devsecops publié (https://github.com/caplain20/formation-devsecops) — 5 commits (jours 1 à 5)
- Email de commit masqué (adresse noreply GitHub) + blocage des push exposant l'email
- Projet fil rouge lié : veille-devsecops-n8n (repo séparé)
- À faire : commit du jour 6 ; créer modules/M01-linux/notes.md

## Bilan hebdo n° 1 (2026-12-08)
- Acquis : navigation, octal, nano, codes de retour, Git de base, règle de la 1re catégorie, start vs enable, signaux
- Points faibles : précision (frappe, copie, mots exacts), lecture des sorties de commandes et des journaux, synthèses incomplètes tard le soir
- Retour de l'apprenant : cours parfois bâclés, explications/phrases d'exercice pas assez soignées → règles ci-dessus appliquées depuis le J6
- Rythme : 4 leçons M01 en 5 séances (~20 h) — dans les temps
- Anglais : 1re phrase « A process is an ongoing program execution » (juste) ; modèle de 4 phrases fourni ; viser 4 phrases au bilan n° 2

## Points faibles à réviser
- Lire les sorties de commandes (journal : date, machine, programme[PID], message ; grep -r : chemin:ligne ; nom de fichier = dernier morceau avant « : », extension comprise) — révision J+1, J+3
- Ne pas remplir un trou par une supposition : si la commande échoue, la valeur est inconnue — en continu
- Un champ vide ne prouve pas une absence (signature rpm) — révision J+3
- head/tail peuvent cacher l'information : pour un inventaire, tout afficher ou compter avec wc -l — révision J+1
- Compter des avis = identifiants distincts, pas des lignes — révision J+3
- /etc/yum.repos.d/ (dépôts ajoutés) vs /usr/share/dnf5/repos.d/ (dépôts fournis) — révision J+1
- gpgcheck (paquet) vs repo_gpgcheck (catalogue) — révision J+3
- daemon-reload : écrire avec un tiret — révision J+3
- PID entre crochets dans une ligne de journal (pas l'UID) — révision J+1
- Règle de la 1re catégorie — révision J+7 (2026-12-17)
- Chemins relatifs vers une autre branche — révision à faire (prévue le 2026-12-10)
- umask — à approfondir plus tard
- Acquis : signaux (6/6 au J6), groupe principal/secondaire, codes de retour

## Derniers scores
- Jour 1 : quiz 5/5
- Jour 2 : rappel actif 3,5/5 ; quiz 5/5
- Jour 3 : rappel actif 2/3 ; quiz 4/5
- Jour 4 : rappel actif 3/5 ; quiz 4/5
- Jour 5 : rappel actif 2/3 puis 5/5 ; quiz 4/5
- Jour 6 : rappel actif 8/9 ; quiz 5/5 ; synthèse 10/12

## Sécurité appliquée sur la machine
- 2026-12-01 : clé AWS en clair supprimée et révoquée dans IAM
- 2026-12-04 : ~/.aws passé de 755 à 700 ; audit ~/.ssh conforme
- 2026-12-05 : lab utilisateurs/groupes/sudo entièrement nettoyé
- 2026-12-07 : service de test heartbeat (durci, 8.1 vs chronyd 3.9) créé puis supprimé ; redémarrage le soir
- 2026-12-09 : audit des dépôts (12 activés, 9 tiers dont un Copr personnel ; gpgcheck=1 partout) ; signature de coreutils vérifiée
- 2026-12-10 : correctifs de sécurité appliqués (dnf upgrade --security : 5 avis dont 1 critique Java) ; noyau 7.3.8 installé → REDÉMARRAGE À FAIRE, puis vérifier uname -r = 7.3.8 et dnf advisory list --security
- Questions ouvertes : dépôts mongodb et copr zellij encore utiles ? fichiers .rpmsave à nettoyer ? journal de 2,9 Go
- À savoir pour M07 : l'utilisateur est membre du groupe docker (équivalent root)

## Événements prioritaires
- Candidature stage SRE/DevOps chez Theodo Cloud (Paris) : envoyée le 30 nov. 2026
- Candidature stage administrateur systèmes et réseaux chez Parthena Consultant : en cours
- Stage de 6 mois visé à partir de février 2027
- Bilan hebdo n° 2 : vers le 2026-12-15

## Option anglais
Activée

## Prochaine leçon
Jour 7 : (1) vérifier le redémarrage (uname -r, advisory list) ; (2) rappel actif (lecture de sorties, dossiers des dépôts, head qui cache) ; (3) M01 leçon 6 — SSH par clé et durcissement (préparer une VM de test)

## Rythme
Variable, longues séances (J6 : environ 4 h réparties sur 3 jours)
