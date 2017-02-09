Cycle de dév pour la partie Front-End (angular)
- gestion de conf : git ou gitlab
- intégration : ordonnancement par Jenkins
   => scan des branches dev/qualif/master
   => si modif, déclenchement tâches de builds associées 
   => si build OK, dépot sur serveur de livraison
- poste travail : cmder, sublimeText