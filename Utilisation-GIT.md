## Utilisation classique de Git avec gestion de branches et sans fork

Durant le projet nous allons utiliser Master comme branche stable du projet. Cette branche doit toujours être stable et utilisable aussi bien du côté front que back.

Les utilisateurs qui travaillent sur l'ajout de features devront travailler sur des branches. Les branches elles, peuvent contenir des commits instables et qui ne compilent pas. Un utilisateur est responsable de ses branches. Il est même recommandé de commiter tout changement fait lorsque l'on s'arrête de développer au lieu de laisser les changements en local. 
Deux possibilités pour savoir quand il faut merger la branche dans master.
- Les autres personnes doivent travailler avec/en complément de la feature: dès que la branche est dans un état stable et utilisable sans rien casser, le branche doit être mergée.
- Personne ne dépend du travail en cours, dans ce cas la branche peut aussi bien contenir une simple petite feature qu'un groupe de features. Elle sera mergée quand l'utilisateur la trouvera assez stable.

Dans notre cas nous serons quasiment toujours dans le cas 1 puisque le projet est très très petit. Dans ce cas, il est important de merger les branches dès qu'elles sont dans un état stable.

Une branche est destinée a être pour UNE feature et non plusieurs. Dès qu'une feature est terminée et mergée, on crée une nouvelle branche pour une nouvelle feature. Ce n'est pas une branche pour un utilisateur. Chaque nom de branche doit expliciter la feature en développement.

Un autre élément important est que l'on ne doit en aucun cas commiter de configurations locales sur master. Si une branche utilise une configuration local il faut discard le changement avant/pendant le merge. (Le mieux étant de laisser la configuration en locale et de ne jamais la commiter). 

**A ne pas oublier:**
On doit toujours penser a changer de branche AVANT de travailler. On doit toujours commencer a travailler sur la branche ou l'on va commiter.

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