# Moodle LMS Localhost Setup Guide (Docker + Linux)

This is the clean setup path that actually works. No broken Bitnami images. No mysterious Apache 403s. No tutorial from 2018 using deprecated packages held together by hope.

Tested flow:

* Docker
* MariaDB
* PHP 8.2 Apache
* Moodle latest stable
* localhost access

---

# 1. Install Docker

## Update system

```bash
sudo apt update && sudo apt upgrade -y
```

---

## Install Docker

```bash
sudo apt install docker.io docker-compose-v2 -y
```

---

## Enable Docker

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

---

## Verify Docker

```bash
docker --version
docker compose version
```

---

## Optional: Run Docker Without sudo

```bash
sudo usermod -aG docker $USER
```

Then:

```bash
newgrp docker
```

Verify:

```bash
docker ps
```

---

# 2. Create Moodle Project

```bash
mkdir ~/moodle-server
cd ~/moodle-server
```

---

# 3. Create Moodle Source Folder

```bash
mkdir moodle
```

---

# 4. Create docker-compose.yml

```bash
nano docker-compose.yml
```

Paste this EXACTLY:

```yaml
services:

  db:
    image: mariadb:11

    container_name: moodle-db

    restart: always

    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: moodle
      MYSQL_USER: moodle
      MYSQL_PASSWORD: moodlepass

    volumes:
      - db_data:/var/lib/mysql

  web:
    image: php:8.2-apache

    container_name: moodle-web

    restart: always

    depends_on:
      - db

    ports:
      - "8080:80"

    volumes:
      - ./moodle:/var/www/html

volumes:
  db_data:
```

Save:

* CTRL + O
* Enter
* CTRL + X

---

# 5. Start Containers

```bash
docker compose up -d
```

Verify:

```bash
docker ps
```

You should see:

* moodle-web
* moodle-db

---

# 6. Enter Web Container

```bash
docker exec -it moodle-web bash
```

---

# 7. Install Required Packages

Inside container:

```bash
apt update
apt install -y git unzip nano curl zip \
libpng-dev \
libjpeg-dev \
libfreetype6-dev \
libicu-dev \
libxml2-dev \
libzip-dev
```

---

# 8. Install PHP Extensions

Inside container:

```bash
docker-php-ext-install mysqli pdo_mysql intl gd soap zip exif
```

Wait until complete.

---

# 9. Download Moodle

Still inside container:

```bash
cd /var/www/html

rm -rf *

git clone -b MOODLE_405_STABLE git://git.moodle.org/moodle.git .
```

---

# 10. Create Moodledata Directory

```bash
mkdir /moodledata
chmod -R 777 /moodledata
chmod -R 777 /var/www/html
```

---

# 11. Enable Apache Rewrite

```bash
a2enmod rewrite
```

---

# 12. Configure PHP max_input_vars

Create config:

```bash
echo "max_input_vars = 10000" > /usr/local/etc/php/conf.d/99-moodle.ini
```

Verify:

```bash
php -i | grep max_input_vars
```

Expected:

```text
max_input_vars => 10000 => 10000
```

---

# 13. Restart Apache

```bash
apachectl restart
```

Ignore warning:

```text
Could not reliably determine the server's fully qualified domain name
```

That is harmless.

---

# 14. Exit Container

```bash
exit
```

---

# 15. Configure Database UTF8MB4

Open MariaDB shell:

```bash
docker exec -it moodle-db mariadb -u root -p
```

Password:

```text
rootpass
```

Run:

```sql
ALTER DATABASE moodle
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

Verify:

```sql
SHOW CREATE DATABASE moodle;
```

You should see:

```text
utf8mb4
```

Exit:

```sql
exit;
```

---

# 16. Open Moodle Installer

Browser:

```text
http://localhost:8080
```

---

# 17. Moodle Installer Settings

## Database Settings

| Field         | Value      |
| ------------- | ---------- |
| Database Type | MariaDB    |
| Host Server   | db         |
| Database Name | moodle     |
| Database User | moodle     |
| Password      | moodlepass |
| Port          | 3306       |

IMPORTANT:
Host must be:

```text
db
```

NOT localhost.

---

# 18. Moodledata Path

Use:

```text
/moodledata
```

---

# 19. If config.php Permission Error Appears

Create manually:

```bash
nano ~/moodle-server/moodle/config.php
```

Paste generated Moodle config.

Then:

```bash
chmod 777 ~/moodle-server/moodle/config.php
```

Restart container:

```bash
docker restart moodle-web
```

---

# 20. Final Access

Open:

```text
http://localhost:8080
```

Moodle should load correctly.

---

# Useful Commands

## Restart Containers

```bash
docker restart moodle-web
docker restart moodle-db
```

---

## Stop Containers

```bash
docker compose down
```

---

## Start Again

```bash
docker compose up -d
```

---

## View Logs

```bash
docker logs moodle-web
docker logs moodle-db
```

---

## Enter Web Container

```bash
docker exec -it moodle-web bash
```

---

# LAN Access

Find your IP:

```bash
ip a
```

Look for:

```text
192.168.x.x
```

Open from another device:

```text
http://YOUR_IP:8080
```

---

# Future Production Improvements

Later:

* Nginx reverse proxy
* SSL
* Cloudflare
* SMTP mail
* backups
* Dockerfile
* Redis cache
* VPS deployment

But for localhost testing:
this setup is solid.

You now officially have:

* Dockerized LMS
* persistent database
* LAN accessible Moodle
* reproducible deployment

Which is disturbingly close to what many small companies call “DevOps infrastructure.”
