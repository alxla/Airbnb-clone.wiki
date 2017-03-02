# Tutoriel fonctionnement 
## Never work on Master branch!
### Je veux créer une nouvelle branche...
1. git branch -a
`Consulte les branches existantes`
2. git checkout -b nom-nouvelle-branche
`Création d'une nouvelle branche`

### Je veux soumettre les modifications sur Git...
3. git add /fichiers-modifiés
`Ajouter en queue les fichiers modifiés uniquement`
4. git commit -m "commentaire"
`Commit la liste précédemment créée`
5. git push origin nom-nouvelle-branche
`Envoyer sur GitHub`

### Je veux remettre à niveau ma branche avec la dernière version du master...

1. git add /fichiers_à_modifier
2. git commit -m "commentaires"
`Je sauvegarde mes fichiers par un commit`
3. git pull origin master
`si pas de conflit, tout se passe bien`
`si conflit, on les voit dans la console, à gérer`

### Je veux merger ma branche qui est terminée et le master...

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

`Je dois mettre à jour Heroku car je suis en déploiement continu`
8. heroku run rails db:migrate
`Mise à jour de la bdd sur Heroku`
9. heroku run rails db:seed
`Chargement des seeds sur Heroku`

### Je veux mettre à jour ma branche ou mon master en local
1. git pull origin master
`Télécharge les mises à jour en Master`
2. rails db:migrate
`Mise à jour de la bdd`
3. bundle install
`Installe l'intégralité des Gem`

### Je veux effacer les fichiers en local pour forcer la mise à jour avec les fichiers sur origin/master
`Si vous n'arrivez pas à recharger les fichiers depuis origin/master`

1. git fetch --all
2. git reset --hard origin/master

### Je veux supprimer ma branche locale qui est terminée suite à un merge réussi
1. git branch -a
`Consulte les branches existantes`
2. git sweep
`Supprime en local la branche terminée`
3. git branch -a
`Consulte les branches existantes`