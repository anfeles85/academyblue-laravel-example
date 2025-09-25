<a id="readme-top"></a>
# academyblue-laravel-example


Ejemplo de uso de blueprint con Laravel 10, creando las migraciones, factories, models, controllers y rutas con el draft.yaml de blueprint. Intencionalmente se dejan varios controllers con errores, tal como los construye blueprint, evidenciando que su uso no es perfecto y se requiere ajustar código.

### Prerequisites

-   PHP 8.2.x
-   MySQL 8.x

### Installation

1. Una vez clonado el proyecto, ejecutar en la carpeta del proyecto una Terminal el comando:
  ```sh
  composer install
  ```

2. Luego para recrear la base de datos, ejecute en la terminal el comando:
  ```sh
  php artisan migrate:fresh --seed
  ```
  
3. En caso de querer realizar cambios en la base de datos, edite el archivo draft.yaml y luego en la terminal ejecute:
  ```sh
  php artisan blueprint:erase
  ```
  
Luego ejecute:
  ```sh
  php artisan blueprint:build
  ```

## Features

-   CRUD tabla categories
-   HTML template: light-bootstrap-dashboard by Creative Tim


## Built With

* [![Laravel][Laravel.com]][Laravel-url]
* [![Bootstrap][Bootstrap.com]][Bootstrap-url]
* [![MySQL][MySQL.com]][MySQL-url]

## Authors

-   Andrés Felipe Escobar Villada

## Contact

Andrés Felipe Escobar Villada - anfelesvillada@gmail.com

Project Link: [https://github.com/anfeles85/academyblue-laravel-example](https://github.com/anfeles85/academyblue-laravel-example)


## License

-   Apache 2.0 License. Ver `LICENSE.txt` para más información.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-url]: https://github.com/anfeles85/academyblue-laravel-example/graphs/contributors
[Laravel.com]: https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white
[Laravel-url]: https://laravel.com
[Bootstrap.com]: https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white
[Bootstrap-url]: https://getbootstrap.com
[MySQL-url]: https://www.mysql.com/
[MySQL.com]: https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white