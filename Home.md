# Installation de mysql et phpmyadmin
- Mise a jour du systeme

```bash 
apt update && apt upgrade 
```

```bash 
apt autoremove
```
- On installe les dépendances:

```bash 
apt install unzip git nginx php-fpm php-mysql mysql-server
```

```bash 
apt install unzip
```
- Activer et lancer les systemes
```bash
systemctl enable mysql && systemctl start mysql
systemctl enable nginx && systemctl start nginx 
systemctl enable php7.0-fpm && systemctl start php7.0-fpm 
```

- Réglage de phpMyAdmin
<p>Il faut se rendre dans le dossier '/var/www/html' et supprimer les fichiers déjà présents </p>

```bash
cd /var/www/html 
rm -rf * --no-preserve-root
```
<p>On télécharge la derniere version à ce jour de phpMyAdmin et on le décompresse</p>

```bash
wget https://files.phpmyadmin.net/phpMyAdmin/4.7.9/phpMyAdmin-4.7.9-all-languages.zip
unzip phpMyAdmin-4.7.9-all-languages.zip
```
<p>Puis on déplace les fichiers dans le bon dossier</p>

```bash
mv phpMyAdmin-4.7.9-all-languages/* /var/www/html;
```
- Gestion des droits
```bash
chown -R www-data:www-data /var/www;
chmod -R 755 /var/www;
```











# Utilisation de backup.py
- Lancer le programme python 
```bash
python backup.py
```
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


