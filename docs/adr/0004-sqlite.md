# SQLite pour enregistrer le monde

Le serveur enregistre dans une base SQLite (un fichier sur son disque) : un seul serveur écrit, et il n'y a aucun programme de plus à faire tourner. Une base à part serait revue si plusieurs serveurs devaient partager le même monde.

Pour pouvoir en changer :

- tout l'enregistrement passe par un seul module C++, seul à connaître SQL ;
- chaque objet et chaque joueur a un identifiant qui ne change jamais ;
- la base porte un numéro de version de sa structure.

L'étape 1a doit prouver que rien n'est perdu quand le serveur est tué en pleine partie.
