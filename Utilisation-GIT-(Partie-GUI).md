##  Convention de nommage de la branche:
LOTX_fonctionnalité

Exemple: LOT1_connexion correspond à la branche du lot 1 pour la partie connexion.


## Création de la branche

### Méthode 1

git checkout -b nom_branch origin/nomBrancheOrigine

### Méthode 2

Depuis IntelliJ:
* clic-droit sur le projet (depuis branch master)
* git --> create branch --> nommer et créer la branche

Depuis l'explorateur de fichiers:
* se déplacer jusque le répertoire du projet --> ouvrir Git Bash
* cmd: `git push origin nom_de_la_branche`