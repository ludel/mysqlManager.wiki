# Installation de mysql et phpmyadmin
## Setup de phpMyadmin
1. Mise a jour du systeme

```bash 
apt update && apt upgrade 
```

```bash 
apt autoremove
```
2. On installe les dépendances:

```bash 
apt install unzip git nginx php-fpm php-mysql mysql-server
```

3. Activer et lancer les systemes
```bash
systemctl enable mysql && systemctl start mysql
systemctl enable nginx && systemctl start nginx 
systemctl enable php7.0-fpm && systemctl start php7.0-fpm 
```

4. Réglage de phpMyAdmin
<p>Il faut se rendre dans le dossier `/var/www/html` et supprimer les fichiers déjà présents </p>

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
5. Gestion des droits
```bash
chown -R www-data:www-data /var/www;
chmod -R 755 /var/www;
```

6. Configuration de nginx
<p>On récupere les fichiers de configurations</p>

```bash
cd ~
git clone https://github.com/ludel/mysqlManager.git
```

<p>On deplace le fichier le configuration des virtualhosts de nginx et on supprime la configuration par defaut</p>

```bash
mv ~/mysqlManager/install/main-config /etc/nginx/sites-available
rm -rf /etc/nginx/sites-enabled/default
rm -rf /etc/nginx/sites-available/default
```

<p>On créer un lien symbolique de ce fichier de configuration dans le dossier sites-enabled afin d'activer le site</p>

```bash
ln -s /etc/nginx/sites-available/main-config /etc/nginx/sites-enabled/;
```

<p>On modifie le fichier de configuration par defaut de nginx</p>

```bash
rm -rf /etc/nginx/nginx.conf
mv ~/mysqlManager/install/nginx.conf /etc/nginx/
```

7. Activer le php 

```bash
rm -rf /etc/php/7.0/fpm/php.ini 
mv ~/mysqlManager/install/php.ini /etc/php/7.0/fpm/
```

8. On relance tout les services

```bash
systemctl restart mysql
systemctl restart nginx
systemctl restart php7.0-fpm
```
<p>PhpMyAdmin est maintenant fonctionnel. </p>

## Configuration de mysql

- Utilisateur
<p>On creer un utilisateur `appli_web` avec le mot de passe `appli_web` et on lui donne tout les droits</p>

```bash
mysql -u root -p -e "CREATE USER 'appli_web'@'localhost' IDENTIFIED BY 'appli_web';GRANT ALL PRIVILEGES ON * . * TO 'appli_web'@'localhost';"
```

- Donnée

<p>On import des données<p>

```bash
mysql -u appli_web -pappli_web < ~/mysqlManager/install/data.sql;
```





# Utilisation de backup.py
- Lancer le programme python 
```bash
python backup.py
```
- Rentrer les informations de connexion à la base de donnée (Nom de la bdd, utilisation, mot de passe et l'host)
- Le programme dispose de 4 fonctionnalitées: <br>
  0.  Affiche toute une table.<br>
  Il faut spécifier le nom de la table.
  1. Créer un backup d'une base de donnée ou d'une table spécifique.<br>
  Il faut spécifier le dossier de destination, le nom de la base de donnée (laisser vide pour tout prendre) puis le nom de la table.
  2. Restore une backup de la base de donnée.
   Il faut spécifier le chemin de l'archive .sql.gz. Le programme se charge de décompresser le dossier.
  3. Supprimer un backup datant de plus 1 semaine. 
  Il faut spécifier le chemin du dossier contenant UNIQUEMENT les backups. Le programme vérifie les dates de création et les supprimes en fonction. Don't worry, une validation sera demandé.


Be happy. :+1: 


