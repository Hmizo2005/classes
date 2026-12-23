# Reponses au TP Git

## Question 1
Le nom donne a Git identifie l'auteur des commits. Il permet de savoir qui a realise chaque version du projet.

## Question 2
`git init` initialise un depot Git dans le dossier. `git add` prepare les changements pour le prochain commit, tandis que `git commit` enregistre definitivement ces changements dans l'historique local.

## Question 3
La nouvelle ligne entre dans l'historique lorsque `git commit` est execute apres avoir ajoute le fichier avec `git add`.

## Question 4
Git a signalé un conflit parce que les deux branches avaient modifie la meme ligne du fichier `message.txt` depuis une base commune. La resolution est confirmee par `git add message.txt`, puis `git commit -m "Resoudre le conflit de message"`.

## Question 5
`git clone` copie un depot existant dans un nouveau dossier. `git commit` cree une version locale. `git push` envoie les commits locaux vers le depot distant. `git pull` recupere les commits distants et les integre dans la branche locale.

## Question 6
Relire le travail evite les erreurs, les ambiguities et les modifications indesirables avant l'integration dans la branche principale. Cela permet aussi d'obtenir une validation collective.

## Petit bilan
1. `git status`
2. `git add`
3. `git commit`
4. `git push`
5. `git pull`
6. `git merge`
