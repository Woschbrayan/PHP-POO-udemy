# Object-Oriented PHP Exercises

My exercises from a PHP course by Cesar Szpak, from [Celke](https://celke.com.br), taken in 2023. The examples follow the lessons, so the structure and part of the code come from the course. They are kept as study notes and are not meant for production.

The finished version of the admin panel is in [Adiministrativo](https://github.com/Woschbrayan/Adiministrativo), where I later fixed its security problems and added tests.

## Contents

| Folder | Topic |
|---|---|
| `POO/Classe` | Classes, constructors and abstract classes |
| `POO/HERANCA` | Inheritance, in a small create, read, update and delete example |
| `POO/aulaInterfaces` | Interfaces |
| `POO/MetodoPrivado`, `POO/MetodoProtegido`, `POO/MetodoEstatico` | Private, protected and static methods |
| `POO/conexao`, `POO/While com nome associativo` | Database connection and reading rows |
| `PDO/Campo select` | Select fields filled from the database |
| `PDO/MANTERVALORES` | Keeping form values after an error, and password hashes |
| `PDO/LIKE`, `PDO/IN`, `PDO/BETWEEN`, `PDO/LIMIT_OFFSET` | Filtering and paging |
| `PDO/INNER`, `PDO/LEFT`, `PDO/RIGHT`, `PDO/ALIASES` | Joins and aliases |
| `PDO/COUNT_AVG_SUM`, `PDO/GROUP BY` | Totals and grouping |
| `AulaMVC` | First MVC structure |
| `SISTEMA_MVC` | A website using that structure |
| `SISTEMA_ADM` | An early version of the admin panel |

## Run an example

You need PHP 8.1+ and, for the database examples, MySQL.

```bash
git clone https://github.com/Woschbrayan/PHP-POO-udemy.git
cd PHP-POO-udemy
php -S localhost:8000 -t POO/aulaInterfaces
```

For the `PDO` examples, import `PDO/celke.sql` into a local database and set its name in the `conexao.php` or `Conn.php` file of the folder. The three MVC projects need `composer install` in their own folder first, and an Apache server with `mod_rewrite`.

CI checks the syntax of every file on PHP 8.1 and 8.4.
