Los fixtures se utilizan para precargar información a la base de datos.

Las entidades se cargan a traves de clases que se crean en la capreta `.../ContadoresBundles/DataFixtures/ORM/LoadXXXData.php`

Primero purgan y luego insertan los datos segun el orden establecido en cada clase.

* [Documentacion oficial](http://symfony.com/doc/current/bundles/DoctrineFixturesBundle/index.html)
* [Tutorial avanzado](http://www.sitepoint.com/data-fixtures-symfony2/)

Comando para correr los fixtures: `php app/console doctrine:fixtures:load`