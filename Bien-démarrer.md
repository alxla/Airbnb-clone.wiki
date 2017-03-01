# Tutoriel fonctionnement 
## Never work on Master branch!
### Créer une nouvelle branche
1. git branch -a
`Consulte les branches existantes`
2. git checkout -b nom-nouvelle-branche
`Création d'une nouvelle branche`

### Soumettre les modifications sur Git
3. git add /fichiers-modifiés
`Ajouter en queue les fichiers modifiés uniquement`
4. git commit -m "commentaire"
`Commit la liste précédemment créée`
5. git push origin nom-nouvelle-branche
`Envoyer sur GitHub`

### Remettre à niveau la branche avec la dernière version du master

1. git add /fichiers_à_modifier
2. git commit -m "commentaires"
3. git pull origin master
`si pas de conflit, tout se passe bien`
`si conflit, on les voit dans la console, à gérer`

### Faire un merge de la branche et du master

`Prérequis : Soumettre les modifications sur Git`

1. (sous Github) faire une pull request
2. (sous Github) Un collègue vérifie le code pushé
3. (sous Github) Un collègue valide la modification ou demande des modifications supplémentaires
4. (sous Github) Un collègue merge la branche avec le master
5. git checkout master
`Sortir de la branche et retourner sur le Master`
5. git pull origin master
`Télécharge les mises à jour en Master`
6. rails db:migrate
`Mise à jour de la bdd en local`
7. bundle install
`Installe l'intégralité des Gem`

### déploiement continu sur Heroku

1. heroku run rails db:migrate
`Mise à jour de la bdd sur Heroku`
2. heroku run rails db:seed
`Chargement des seeds sur Heroku`

### Mettre à jour les fichiers en local
7. git pull origin master
`Télécharge les mises à jour en Master`
8. rails db:migrate
`Mise à jour de la bdd`
9. bundle install
`Installe l'intégralité des Gem`

### Effacer les fichiers en local pour forcer la mise à jour avec les fichiers sur origin/master
`Si vous n'arrivez pas à recharger les fichiers depuis origin/master`

1. git fetch --all
2. git reset --hard origin/master

### Supprimer la branche locale suite à un merge
10. git branch -a
`Consulte les branches existantes`
11. git sweep
`Supprime en local la branche terminée`
12. git branch -a
`Consulte les branches existantes`