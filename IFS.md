# Интерфейс `axy\fs\ifs\IFS`

Интерфейс объекта, содержащего функции для работы с ФС.
Подобный объект играет роль пространства имён и его методы не связаны общим контекстом.

Каждый метод, обычно, соответствует одной из [стандартных функций](http://php.net/manual/en/ref.filesystem.php).

Основные отличия:

* В случае ошибки, вместо WARNING'а выбрасывается [исключение](errors). Методы, бросающие исключения, помечены в столбце **искл** нижеследующей таблицы. Если соответствующая функция возвращала только TRUE/FALSE сигнализируя об успехе, метод не возвращает ничего (void).
* Подразумевается работа только с файлами, тогда как некоторые из стандартных функций могут работать с любыми потоками.
* Некоторые из функций ([file_get_contents](http://php.net/manual/en/function.file-get-contents.php), например) принимают аргумент `$context`. Методы библиотеки - нет.
* Не поддерживается указание `use_include_path`.

|  Метод  |   Аналог  | Искл | Комментарий |
|---------|-----------|------|-------------|
| `open($filename, $mode)`  | [fopen](http://php.net/fopen) | * | Возвращает экземпляр [IFile](IFile) |
| `isExists($filename)`     | [file_exists](http://php.net/file_exists) | | |
| `isFile($filename)`       | [is_file](http://php.net/is_file) | | |
| `isDir($filename)`        | [is_dir](http://php.net/is_dir) | | |
| `isLink($filename)`       | [is_link](http://php.net/is_link) | | |
| `isExecutable($filename)` | [is_executable](http://php.net/is_executable) | | |
| `isWritable($filename)`   | [is_writable](http://php.net/is_writable) | | |
| `isReadable($filename)`   | [is_readable](http://php.net/is_readable) | | |
| `write($filename, $data, $flags)`  | [file_put_contents](http://php.net/file_put_contents) | * | |
| `read($filename, $offset, $length)`  | [file_get_contents](http://php.net/file_get_contents) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
| ``  | [](http://php.net/) | * | |
