# Introduction

GameMapStorage have multiple working modes:
- Primary : Administrators can add maps and layers, but cannot benefit from maps and layers from other nodes. It's the mode used by atlas.plan-ops.fr
- Mirror : It's a read-only node, it replicates data from an other node and can serve as a fail-over or edge node.
- Syndicated : Administrators can add maps and layers, and it includes maps and layers from subscribed nodes. It's the mode recommended for community nodes.

Note: This modes are not available, and will be introduced by [#11](https://github.com/jetelain/GameMapStorage/pull/11)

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
  - `/var/GameMapStorage` to store data (sqlite database and files)
  - `/var/aspnet-keys` to store data protection keys
- Checkout this repository
- Build with dotnet SDK
- Copy the binaries
- Create a configuration file
- Create a systemd service named `kestrel-gms.service`
- Start the service

This script can be also used to upgrade the application.

## Setup Apache2

TODO `/etc/apache2/sites-available/011-atlas.conf`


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


## Setup Certbot

TODO

`RequestHeader set "X-Forwarded-Proto" expr=%{REQUEST_SCHEME}`


## Setup GameMapStorage 

TODO