
***
Requirements:
- apache server version 8.1
- MariaDB
- laravel

***


How to start:
- download all the files from https://github.com/rezerwowa-cz/r.cz.git 
- move all file to target folder
- download and install XAMPP
- start apache server and database
- open command line/terminal and go to traget folder
- type `php artisan serv`end click `[ENTER]`

***

Know issues:
In some configurations, the server may not start, or start with errors. In this case you should check the PHP version, if it is lower, you should update it. If, despite a compatible version, the application still does not start, delete the `vendor` folder.