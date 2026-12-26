# Le serveur enregistre l'état actuel et un journal des changements

À chaque changement du monde, le serveur écrit aussitôt l'état actuel (« l'arbre 12 est à terre ») et une ligne de journal (qui, quoi, quand). Il enregistre d'abord, puis montre le changement aux joueurs : après un crash, personne n'a vu un changement qui serait perdu.

- L'état actuel sert à remettre le monde en place après un redémarrage ou un crash.
- Le journal sert à suivre chaque joueur, à repérer la triche et les abus, et à décider d'un bannissement. Un historique non enregistré ne se reconstitue pas.
