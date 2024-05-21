# Introduction

GameMapStorage have multiple working modes:
- **Primary** : Administrators can add maps and layers, but cannot benefit from maps and layers from other nodes. It's the mode used by atlas.plan-ops.fr
- **Mirror** : It's a read-only node, it replicates data from an other node and can serve as a fail-over or edge node.
- **Syndicated** : Administrators can add maps and layers, and it includes maps and layers from subscribed nodes. It's the mode recommended for community nodes.

Note: The Syndicated mode is not yet available.

# Installation

## Prepare

In order to install GameMapStorage on your community server, you will require :

- Linux server with Ubuntu 24+ (can work with other distributions, but commands to install will be different)
  - 2 GHz CPU or more
  - 8 GB RAM or more
  - 100 GB disk or more
- SSH client such as PuTTY
- SFTP client such as FileZilla
- User account on server with "sudo" rights and SSH access

## Install .NET SDK

```
sudo apt-get install -y dotnet-sdk-8.0
```

## Get a Steam API Key

Go to https://steamcommunity.com/dev/apikey to get an API Key. This information will be requested by the install script.

You will also need you Steam Id (steamID64). Various web-sites like https://steamid.io/ can help you get your SteamID64.

## Install GameMapStorage 

Download and run the [setup/setup.sh](https://raw.githubusercontent.com/jetelain/GameMapStorage/main/setup/setup.sh) script.

```
wget https://raw.githubusercontent.com/jetelain/GameMapStorage/main/setup/setup.sh
chmod +x setup.sh
./setup.sh
```

This script will :
- Create directories
  - `~/build` to checkout the repo and build the binary
  - `/opt/GameMapStorage` to store the binary
  - `/var/www/GameMapStorage` to store data (sqlite database and files)
  - `/var/www/aspnet-keys` to store data protection keys
- Checkout this repository
- Build with dotnet SDK
- Copy the binaries
- Create a configuration file
- Create a systemd service named `kestrel-gms.service`
- Start the service

This script can be also used to upgrade the application.

## Setup Apache2

Ensure that Apacche2 is installed with
```
sudo apt install apache2
```

Create a new Apache2 web site configuration, with 
```
sudo nano /etc/apache2/sites-available/011-atlas.conf
```

Copy-paste the following configuration:
```
<VirtualHost *:80>
        ProxyPreserveHost On
        ProxyPass /ERROR/ !
        ProxyPass / http://localhost:5090/
        ProxyPassReverse / http://localhost:5090/
        ServerName atlas.example.com # Change this value with your domain name
        ErrorLog ${APACHE_LOG_DIR}/atlas-error.log
        CustomLog ${APACHE_LOG_DIR}/atlas-access.log common
        Alias /ERROR/ /var/www/html/
        ErrorDocument 503 /ERROR/503.html

        SetEnv proxy-sendchunked
        ProxyTimeout 3600
</VirtualHost>
```

Enable required apach2 mods with 
```
sudo a2enmod proxy proxy_http rewrite headers deflate
```

Then enable the web site with 
```
sudo a2ensite 011-atlas
```

Reload Apache2 configuration to make it effective with 
```
sudo systemctl reload apache2
```

## Setup Certbot

Web browsers requires web sites to use https. https://certbot.eff.org/ is the easier way to get a working https server.

Install the certbot snap
```
sudo snap install --classic certbot
```

Configure your website
```
sudo certbot --apache
```

Once it's configured, edit the generated file with nano to add a `RequestHeader set` directive.
```
sudo nano /etc/apache2/sites-available/011-atlas-le-ssl.conf
``` 

Add this line below `ProxyTimeout 3600`
```
RequestHeader set "X-Forwarded-Proto" expr=%{REQUEST_SCHEME}
```

Reload Apache2 configuration to make it effective with 
```
sudo systemctl reload apache2
```

## Setup GameMapStorage 

By default GameMapStorage will be configured as **Primary**

### Set as Mirror

Edit the configuration file with
```
nano /opt/GameMapStorage/appsettings.Production.json
```

At the end, adds `, "Data": { "Mirror": "https://atlas.plan-ops.fr/" }`
```
{
  ...
  "Admins": [
    ...
  ],
  "Data": { "Mirror": "https://atlas.plan-ops.fr/" }
}

```

Then restart the application
```
sudo systemctl restart kestrel-gms
```

Open the application with a browser, log with Steam, then in Admin menu go to Tasks. 

Click on "Update Mirror".  First database update can take up to 1 minute.

Data replication will take from 1 to 2 hours.

### Set as syndicated

Not yet supported.
