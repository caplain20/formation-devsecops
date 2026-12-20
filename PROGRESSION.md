# Progression DevSecOps — mise à jour : 2026-12-20

Jour actuel : 7 — dernière séance : 2026-12-19 → 2026-12-20 (séance étalée sur 2 jours)
Mode : standard (phase 1 en cours complets, choix de l'apprenant) — sprint stage suspendu
Phase en cours : 1 Fondations — Module en cours : M01 Linux (6/6 leçons terminées ; reste étude de cas + épreuve sans IA)

## Choix de déroulé
- Phase 1 (M01 → M06) en cours complets avec pratique, chaque leçon en entier
- Projets fil rouge décalés, en grande partie pendant le stage
- Pas de certification pour l'instant : priorité à l'apprentissage
- Exercices : un seul à la fois ; ligne « 🎯 Ce que tu dois faire » ; encadré « 🆕 Nouvelles commandes » AVANT l'exercice ; démonstration commentée avant de pratiquer ; questions en phrases à compléter
- Pour chaque nouvelle sortie de commande : donner un schéma « comment la lire »
- Commit quotidien : journal + PROGRESSION.md uniquement, méthode nano + copier-coller. PROGRAMME.md reste dans le Projet (claude/PROGRAMME.md)
- Rythme : longues séances ; reporter une séance quand l'apprenant est épuisé (bon réflexe, 2026-12-16)
- Calendrier réajusté au bilan hebdo n° 2 (voir PROGRAMME.md) : M01 validé vers le 27 déc. ; M02 mi-janvier ; M03-M04 fin janvier ; M05-M06 en février

## Modules validés
Aucun pour l'instant. M01 : 6 leçons terminées, validation à venir (étude de cas + épreuve sans IA sur la VM ubuntu-lab).

## Lab
- VM VirtualBox ubuntu-lab : Ubuntu Server 24.04.5, 2 vCPU, 2 Go RAM, 20 Go ; utilisateur caplain (identifiants de lab notés dans la conversation du 2026-12-20)
- Redirection NAT : 127.0.0.1:2222 (PC) → 22 (VM)
- SSH par clé ED25519 opérationnel ; durcissement dans /etc/ssh/sshd_config.d/00-durcissement.conf (PermitRootLogin no, PasswordAuthentication no, KbdInteractiveAuthentication no, MaxAuthTries 3), testé
- À faire sur la VM : appliquer les ~45 mises à jour (sudo apt update && sudo apt upgrade)
- Anciennes VM wazuh-server et zabbix-server : identifiants perdus (réinitialisation possible plus tard, en bonus sécurité)

## Portfolio
- Repo formation-devsecops publié (https://github.com/caplain20/formation-devsecops) — 6 commits (jours 1 à 6)
- Email de commit masqué (adresse noreply GitHub) + blocage des push exposant l'email
- Projet fil rouge lié : veille-devsecops-n8n (repo séparé)
- À faire : créer modules/M01-linux/notes.md ; fiche de cours SSH proposée (notes-ssh.md)
- Commentaire de la clé publique SSH = adresse Gmail → à remplacer plus tard par une étiquette neutre

## Bilan hebdo n° 2 (2026-12-20)
- Acquis : lecture de sorties nettement améliorée (journal, grep -r : 7/8 puis parfait), méthode de dépannage (Connection refused vs Permission denied, vérification de l'invite), vérification d'empreinte avant de faire confiance
- Points faibles : rappel libre plus faible que la reconnaissance (quiz 5/5 mais synthèse 5/10) ; confusion known_hosts / authorized_keys ; précision (ssh keygen, sudo oublié)
- Retour de l'apprenant : consignes plus claires depuis les changements ; rien de gênant
- Rythme : 1 leçon dans la semaine (pause du 10 au 19 déc.) ; objectif M03 au 20 déc. manqué → calendrier réajusté
- Anglais : « SSH is a protocol that makes it possible to connect to a remote machine over a network, with encrypted data exchanges » (corrigé : remote, encrypted, to connect to)

## Points faibles à réviser
- known_hosts (ton PC : empreintes des SERVEURS) vs authorized_keys (serveur : clés publiques des UTILISATEURS autorisés) — révision J+1, J+3, J+7
- ssh.socket écoute le port 22 sur Ubuntu 24.04 (activation par socket) — révision J+3
- sshd : la PREMIÈRE valeur lue gagne → fichier 00-durcissement.conf — révision J+3
- « Permission denied (publickey) » = le serveur n'accepte que l'authentification par clé publique — révision J+3
- Vérifier l'invite (machine) avant chaque commande — en continu
- Précision : tirets (ssh-keygen, daemon-reload), sudo devant les fichiers protégés — en continu
- Lire les sorties de commandes — en amélioration, continuer
- head/tail peuvent cacher l'information ; compter les avis = identifiants distincts — à réviser
- /etc/yum.repos.d/ vs /usr/share/dnf5/repos.d/ ; gpgcheck vs repo_gpgcheck — à réviser
- Règle de la 1re catégorie — révision prévue
- Chemins relatifs vers une autre branche — révision en retard
- umask — à approfondir plus tard
- Acquis : signaux, groupe principal/secondaire, codes de retour

## Derniers scores
- Jour 1 : quiz 5/5
- Jour 2 : rappel actif 3,5/5 ; quiz 5/5
- Jour 3 : rappel actif 2/3 ; quiz 4/5
- Jour 4 : rappel actif 3/5 ; quiz 4/5
- Jour 5 : rappel actif 2/3 puis 5/5 ; quiz 4/5
- Jour 6 : rappel actif 8/9 ; quiz 5/5 ; synthèse 10/12
- Jour 7 : lecture de sorties 7/8 ; quiz 5/5 ; synthèse 5/10 (rappel libre à renforcer)

## Sécurité appliquée sur la machine
- 2026-12-01 : clé AWS en clair supprimée et révoquée dans IAM
- 2026-12-04 : ~/.aws passé de 755 à 700 ; audit ~/.ssh conforme
- 2026-12-05 : lab utilisateurs/groupes/sudo entièrement nettoyé
- 2026-12-07 : service de test heartbeat créé puis supprimé
- 2026-12-09 : audit des dépôts (12 activés, 9 tiers ; gpgcheck=1 partout)
- 2026-12-10 : correctifs appliqués (5 avis dont 1 critique) ; noyau 7.3.8 → redémarrage vérifié le 2026-12-16
- 2026-12-19 : correctifs appliqués (17 avis du 11 au 15 déc., dont noyau 7.3.9) → REDÉMARRAGE DU PC À FAIRE, puis vérifier uname -r
- 2026-12-20 : known_hosts nettoyé (3 entrées périmées pour [127.0.0.1]:2222) après vérification de l'empreinte
- Idée : automatiser les mises à jour de sécurité avec dnf-automatic
- Questions ouvertes : dépôts mongodb et copr zellij encore utiles ? fichiers .rpmsave ? journal de 2,9 Go
- À savoir pour M07 : l'utilisateur est membre du groupe docker (équivalent root)

## Option anglais
Activée

## Prochaine leçon
Jour 8 : (1) vérifier le redémarrage du PC (uname -r = 7.3.9) ; (2) rappel actif known_hosts vs authorized_keys ; (3) mises à jour de la VM avec apt ; (4) fin de module M01 : étude de cas d'incident réel (GitLab.com, janvier 2017) ; (5) épreuve de validation M01 sans IA, sur la VM ubuntu-lab

## Rythme
Variable, longues séances. Pause du 2026-12-10 au 2026-12-19.
