Follow the steps from top to bottom

git clone https://github.com/MHeng2354/Food-Ordering-System.git
cd Food-Ordering-System

!!!IMPORTANT
1. Create Database, PHPmyAdmin (No space between database name)
2. edit 'env.' file, check/edit line 11 - 16 
'
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=XXXXXXXXXXXXX //PUT YOUR DATABASE NAME
DB_USERNAME=root
DB_PASSWORD=
'

composer install
copy .env.example .env
php artisan key:generatephp artisan migrate --path=database/migrations/2026_04_07_114316_create_all_tables.php
npm install
npm run dev
php artisan serve
