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
6. git checkout master
`Sortir de la branche et retourner sur le Master`

### Mettre à jour les fichiers en local
7. git pull origin master
`Télécharge les mises à jour en Master`
8. rails db:migrate
`Mise à jour de la bdd`
9. bundle install
`Installe l'intégralité des Gem`

### Supprimer la branche
10. git branch -a
`Consulte les branches existantes`
11. git sweep
`Supprime en local la branche terminée`
12. git branch -a
`Consulte les branches existantes`