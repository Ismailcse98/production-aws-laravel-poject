# Laravel 10 Production Deployment on AWS EC2

This repository demonstrates a complete production-style deployment of a Laravel 10 application on an AWS EC2 instance. It covers the entire deployment process from initial server setup to automated deployment using GitHub Actions CI/CD.

The project includes the installation and configuration of Nginx, PHP-FPM, MySQL, Redis, and Supervisor, along with Laravel optimization, queue worker management, task scheduling, and automated deployments over SSH. The documentation is written as a practical, step-by-step guide to help developers understand and reproduce a real-world deployment workflow.

## Step 1: Launch EC2 Instance

1. Ubuntu 24.04 LTS
2. Open Ports (22, 80, 443)

## Step 2: Connect to the Instance

```bash

chmod 400 MyKeyPair.pem
ssh -i MyKeyPair.pem ubuntu@<PUBLIC_IP>

```

## Step 3: Update Server

```bash

sudo apt update
sudo apt upgrade -y

```

## Step 4: Install Nginx

```bash

sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx

```

## Step 5: Install PHP 8.2

```bash

sudo apt install software-properties-common -y
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
sudo apt install php8.2 php8.2-fpm php8.2-cli php8.2-mysql php8.2-xml php8.2-mbstring php8.2-curl php8.2-bcmath php8.2-zip php8.2-gd php8.2-intl php8.2-redis unzip git curl -y

```

## Step 6: Install Composer

```bash

cd ~
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
composer --version

```

## Step 7: Install MySQL

```bash

sudo apt install mysql-server -y
sudo systemctl enable mysql
sudo systemctl start mysql

```

## Step 8: Secure MySQL

```bash

sudo mysql_secure_installation

```

## Step 9: Create Database

```bash
sudo mysql
CREATE DATABASE laravel_db;
CREATE USER 'laravel_user'@'localhost' IDENTIFIED BY 'Password@123';
GRANT ALL PRIVILEGES ON laravel_db.* TO 'laravel_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;

```

## Step 10: Install Redis

```bash

sudo apt install redis-server -y
sudo systemctl enable redis-server
sudo systemctl start redis-server
redis-cli ping

```

## Step 11: Install Supervisor

```bash

sudo apt install supervisor -y
sudo systemctl enable supervisor
sudo systemctl start supervisor

```

## Step 12: Clone Project

```bash
sudo mkdir -p /var/www/laravel-project
cd /var/www/laravel-project
sudo git clone https://github.com/username/project.git .

```

## Step 13: Create Deployment Directory

```bash
sudo chown -R ubuntu:www-data /var/www/laravel-project
cd /var/www/laravel-project
sudo chown -R ubuntu:www-data storage
sudo chmod -R 775 storage
sudo chown -R ubuntu:www-data bootstrap/cache
sudo chmod -R 775 bootstrap/cache

```

## Step 14: Install Dependencies

```bash
composer install --no-dev --prefer-dist --optimize-autoloader

```

## Step 15: Environment File

```bash
composer install --no-dev --prefer-dist --optimize-autoloader
cp .env.example .env

```

## Step 16: Generate Key

```bash
php artisan key:generate

```

## Step 17: Configure Database

```bash
nano .env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=laravel_user
DB_PASSWORD=Password@123

```

## Step 18: Configure Redis

```bash
CACHE_DRIVER=redis
QUEUE_CONNECTION=redis
SESSION_DRIVER=redis
REDIS_HOST=127.0.0.1
REDIS_PORT=6379

```

## Step 19: Run Migration

```bash
php artisan migrate --force

```

## Step 20: Cache Configuration

```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan event:cache

```

## Step 21: Configure Nginx

```bash
sudo nano /etc/nginx/sites-available/laravel

```

```bash
server {
    listen 80;
    server_name your-domain.com;

    root /var/www/laravel-project/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}

```

## Step 22: Enable Site

```bash
sudo ln -s /etc/nginx/sites-available/laravel /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl restart nginx

```

## Step 23: Queue Worker (Supervisor)

```bash
sudo nano /etc/supervisor/conf.d/laravel-worker.conf

```

```bash
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/laravel-project/artisan queue:work redis --sleep=3 --tries=3 --timeout=90
directory=/var/www/laravel-project
autostart=true
autorestart=true
numprocs=2
user=www-data
redirect_stderr=true
stdout_logfile=/var/www/laravel-project/storage/logs/worker.log
stopwaitsecs=3600

```

## Step 24: Start Supervisor

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start laravel-worker:*

```

## Step 25: Scheduler

```bash
crontab -e
* * * * * cd /var/www/laravel && php artisan schedule:run >> /dev/null 2>&1

```

## Step 26: Restart Services

```bash
sudo systemctl restart php8.2-fpm
sudo systemctl restart nginx
sudo systemctl restart mysql
sudo systemctl restart redis-server
sudo supervisorctl restart all

```

# Github Actions with CI/CD

## Step 1: Configure GitHub Secrets
```bash
Repository → Settings → Secrets and Variables → Actions
Create the following secrets:

EC2_HOST=xxxxxxxxx
EC2_USERNAME=ubuntu
EC2_SSH_KEY=xxxxxxxx
```
## Step 2: Create GitHub Actions Workflow
Create a file at:
```text
Create: .github/workflows/deploy.yml

```

## Step 3:  GitHub Actions Workflow

Add the following workflow:

```yaml
name: Deploy Laravel

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Deploy to EC2
        uses: appleboy/ssh-action@v1.2.2
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            cd /var/www/laravel-project

            git pull origin main

            composer install --no-dev --optimize-autoloader

            php artisan migrate --force
            php artisan optimize:clear
            php artisan optimize

            sudo systemctl restart php8.2-fpm
            sudo systemctl restart nginx
            sudo supervisorctl restart all
```

# Conclusion
This project showcases practical DevOps skills for deploying and maintaining Laravel applications in a production environment. By completing this deployment, I gained hands-on experience with AWS EC2, Linux server administration, Nginx, PHP-FPM, MySQL, Redis, Supervisor, GitHub Actions CI/CD, SSH-based deployments, and Laravel performance optimization.

The repository serves as both a learning resource and a portfolio project, demonstrating my ability to deploy, automate, and manage Laravel applications using industry-standard tools and best practices.
