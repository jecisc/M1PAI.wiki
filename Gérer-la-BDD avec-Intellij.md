Il est possible de gérer la base de donnée via intellij.

Pour ce faire vous pouvez afficher le panneau DataBase de intellij via le menu View-> Tool Windows -> Database.

A la première utilisation:
Cliquez sur le bouton "Data Source Properties" (le symbole de bdd avec une clef). Dans la liste des driver sélectionner "PostgreSQL". Téléchargez le driver puis fermez la fenêtre. 

Ajouter la base de donnée:
Cliquez sur le bouton "New" (le Plus) -> Data Source -> PostgreSQL.
Host: postgresql-m1pai.alwaysdata.net
Database: m1pai_pai
User: m1pai
Password: Je le communiquerais à tout le monde

Testez la connexion et acceptez.

Détruire et créer la BDD:

Une fois que le projet sera créé.
Il suffit de faire un clique droit sur le fichier ressources/BDD/{create,insert}Bdd.sql et de choisir "Run 'fichier.sql'…"

TODO: Créer un fichier qui ajoute des entrées dans les tables pour tester l'application.
