# Installation de mysql et phpmyadmin
# Utilisation de backup.py
- Lancer le programme python : `python backup.py`
- Rentrer les informations de connexion à la base de donnée (Nom de la bdd, utilisation, mot de passe et l'host)
- Le programme dispose de 4 fonctionnalitées: <br>
  -  Affiche toute une table.<br>
  Il faut spécifier le nom de la table.
  - Créer un backup d'une base de donnée ou d'une table spécifique.<br>
  Il faut spécifier le dossier de destination, le nom de la base de donnée (laisser vide pour tout prendre) puis le nom de la table.
  - Restore une backup de la base de donnée.
   Il faut spécifier le chemin de l'archive .sql.gz. Le programme se charge de décompresser le dossier.
  - Supprimer un backup datant de plus 1 semaine. 
  Il faut spécifier le chemin du dossier contenant UNIQUEMENT les backups. Le programme vérifie les dates de création et les supprimes en fonction. Don't worry, une validation sera demandé.


Be happy. :+1: 


