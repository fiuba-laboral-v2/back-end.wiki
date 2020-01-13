# PM2
* `npm install pm2@latest -g`
* `npm install Unitech/pm2#development -g`
## Autostart
* startup script
```
sudo su -c "env PATH=$PATH:$HOME/.nvm/versions/node/v12.14.0/bin $HOME/.nvm/versions/node/v12.14.0/lib/node_modules/pm2/bin/pm2 startup systemd -u $USER --hp $HOME"
```
* `pm2 save`
* `sudo systemctl start pm2-$USER`
* `systemctl status pm2-$USER`
# Apache
I installed and set up apache following this [instructions](https://www.digitalocean.com/community/tutorials/como-instalar-el-servidor-web-apache-en-ubuntu-18-04-es): 
## Set up
* `sudo apt update`
* `sudo apt install apache2`
* `sudo ufw allow 'Apache'`
* `sudo ufw allow 'OpenSSH'`
* `sudo ufw enable`
### Virtual Hosts
* `sudo mkdir -p /var/www/laboral-v2.fi.uba.ar/html`
* `sudo chown -R $USER:$USER /var/www/laboral-v2.fi.uba.ar/html`
* `sudo chmod -R 755 /var/www/laboral-v2.fi.uba.ar`
* `nano /var/www/laboral-v2.fi.uba.ar/html/index.html` -> load html here
* `sudo nano /etc/apache2/sites-available/laboral-v2.fi.uba.ar.conf`
* Set default settings:
  * `sudo nano /etc/apache2/sites-available/laboral-v2.fi.uba.ar.conf`
```
Paste the following
<VirtualHost *:80>
    ProxyPass /laboral http://localhost:5000
    ServerAdmin admin@laboral-v2.fi.uba.ar
    ServerName laboral-v2.fi.uba.ar
    ServerAlias www.laboral-v2.fi.uba.ar
    DocumentRoot /var/www/laboral-v2.fi.uba.ar/html
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
Save and close the file when finished.
* `sudo a2ensite laboral-v2.fi.uba.ar.conf`
* `sudo a2dissite 000-default.conf`
* `sudo systemctl restart apache2`
## Usefull commands:
* List the application profiles inside ufw by typing: `sudo ufw app list`
* Verify web server: `sudo systemctl status apache2`
* Returns some addresses separated by spaces: `hostname -I`
* Returns the public IP address in the way it is perceived from an external place on the internet: `curl -4 icanhazip.com`
* Stop your web server: `sudo systemctl stop apache2`
* Start your web server: `sudo systemctl start apache2`
* Stop and restart your web server: `sudo systemctl restart apache2`
* Recharge Apache: `sudo systemctl reload apache2`
* Deshabilitar : `sudo systemctl disabled apache2`
* Habilitar : `sudo systemctl enabled apache2`