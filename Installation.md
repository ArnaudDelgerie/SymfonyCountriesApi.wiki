# **Installation**

* Clone repository
* Execute "composer install" (root api directory)
* Set database parameters (.env or .env.local file)
* Execute "bin/console doctrine:database:create" (root api directory)
* Execute "bin/console doctrine:migrations:migrate" (root api directory)
* Execute "bin/console doctrine:fixtures:load" (root api directory)
* Execute "symfony serve" (root api directory) to start local server