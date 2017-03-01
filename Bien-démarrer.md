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

### Faire un merge de la branche et du master
1. (sous Github) Un collègue vérifie le code pushé
2. (sous Github) Il valide la modification ou demande des modifications supplémentaires
3. (sous Github) Il merge la branche avec le master
4. git checkout master
`Sortir de la branche et retourner sur le Master`
5. git pull origin master
`Télécharge les mises à jour en Master`
6. rails db:migrate
`Mise à jour de la bdd`
7. bundle install
`Installe l'intégralité des Gem`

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