# Progression DevSecOps — mise à jour : 2026-12-04

Jour actuel : 3 — dernière séance : 2026-12-04
Mode : standard (phase 1 en cours complets, choix de l'apprenant) — sprint stage suspendu
Phase en cours : 1 Fondations — Module en cours : M01 Linux (leçon 2/6 terminée)

## Choix de déroulé
- Phase 1 (M01 → M06) en cours complets avec pratique, chaque leçon en entier
- Projets fil rouge décalés, en grande partie pendant le stage
- Pas de certification pour l'instant : priorité à l'apprentissage
- Exercices : un seul à la fois, étapes en tableau, réponses sous forme de fiche à remplir
- Portfolio : notes de module conservées dans le repo ; pas de copie des projets fil rouge (simple lien depuis le README)
- Point d'étape rythme : si la phase 1 n'a pas atteint M03 vers le 20 déc. 2026, réajuster

## Modules validés
Aucun pour l'instant.

## Portfolio
- Repo formation-devsecops créé et publié le 2026-12-03 (https://github.com/caplain20/formation-devsecops)
- Email de commit masqué (adresse noreply GitHub) + blocage des push exposant l'email
- Projet fil rouge lié : veille-devsecops-n8n (repo séparé)
- À faire : modules/M01-linux/notes.md (mémo de commandes + vocabulaire anglais)

## Points faibles à réviser
- Règle « une seule catégorie, la première qui correspond » (propriétaire avant groupe, pas d'addition) — quiz Q3 raté — révision J+1 (2026-12-05), J+3, J+7
- Écrire les permissions en lettres : 3 caractères par catégorie, ordre fixe r-w-x (erreur 755 → rwx-rx-rx-) — révision J+1
- x sur un dossier = traverser/accéder, pas exécuter son contenu — révision J+1
- sudo = une seule commande en tant que root, avec son propre mot de passe (groupe wheel) ; sudo ne fait pas « devenir root » durablement — révision J+1
- rmdir n'a pas d'option -r (rmdir = dossier vide ; rm -r = dossier + contenu) — révision J+3
- Syntaxe git commit -m "type: message" (oubli du mot commit le 2026-12-04) — révision J+1
- Masquer l'email = option GitHub ET git config user.email noreply — révision J+3 (2026-12-06)
- Toujours préciser la cible d'une commande — révision J+3
- « ~ » n'est pas un chemin relatif ; noyau ≠ ordonnanceur — révision J+3
- Chemins relatifs vers une autre branche — prochaine révision J+7 (2026-12-10)
- Acquis le 2026-12-04 : sauvegarde nano (Ctrl+O, Entrée), codes de retour

## Derniers scores
- Jour 1 : quiz 5/5
- Jour 2 : rappel actif 3,5/5 ; exercice /bin/false 4/4 ; quiz 5/5
- Jour 3 : rappel actif 2/3 (erreur syntaxe git commit) ; calculs octaux 2/3 ; quiz 4/5 (Q3 ratée)

## Sécurité appliquée sur la machine
- 2026-12-01 : clé AWS en clair supprimée et révoquée dans IAM
- 2026-12-04 : ~/.aws passé de 755 à 700 ; audit ~/.ssh conforme (700, clé privée 600)
- À savoir pour M07 : l'utilisateur est membre du groupe docker (équivalent root)

## Événements prioritaires
- Stage de 6 mois visé à partir de février 2027
- Premier bilan hebdo à faire vers le 2026-12-08

## Option anglais
Activée

## Prochaine leçon
Jour 4 : rappel actif (règle de la première catégorie, octal en lettres, x sur dossier, sudo) puis M01 leçon 3 — utilisateurs, groupes, sudo ; créer modules/M01-linux/notes.md

## Rythme
Variable : 2 h minimum, certains jours 5 h ou plus
