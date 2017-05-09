Това хранилище съдържа клон на програмния код на проекта https://github.com/francoisjacquet/rosariosis - **информационна система за училище или университет RosarioSIS**. Сайтът на проекта е: https://www.rosariosis.org/

В този клон периодично се интегрират всички промени, които се правят в оригиналния проект и успоредно с това се допълва с български превод, който още не е завършен, но се работи по него.

За да добавите български превод в RosarioSIS трябва:

1. да добавите български флаг в директория assets/flags с име [bg_BG.utf8.png](https://github.com/vanyog/rosariosis/blob/mobile/assets/flags/bg_BG.utf8.png)
1. да добавите в главната директория на инсталацията файл с превод на български на информацията за помощ [Help_bg.php](https://raw.githubusercontent.com/vanyog/rosariosis/mobile/Help_bg.php)
1. да добавите директорията с превода на български на надписите на системата [bg_BG.utf8](https://github.com/vanyog/rosariosis/tree/mobile/locale/bg_BG.utf8) в директория locale
1. да активирате бългаския превод чрез промяна на във файл config.inc.php, например така:\
$RosarioLocales = array( 'en_US.utf8', 'bg_BG.utf8' );
