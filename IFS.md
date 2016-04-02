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
| `open($filename, $mode)`  | [fopen](http://php.net/fopen) | * | 1 |
| `isExists($filename)`     | [file_exists](http://php.net/file_exists) | | |
| `isFile($filename)`       | [is_file](http://php.net/is_file) | | |
| `isDir($filename)`        | [is_dir](http://php.net/is_dir) | | |
| `isLink($filename)`       | [is_link](http://php.net/is_link) | | |
| `isExecutable($filename)` | [is_executable](http://php.net/is_executable) | | |
| `isWritable($filename)`   | [is_writable](http://php.net/is_writable) | | |
| `isReadable($filename)`   | [is_readable](http://php.net/is_readable) | | |
| `write($filename, $data, $flags)`  | [file_put_contents](http://php.net/file_put_contents) | * | |
| `read($filename, $offset, $length)`  | [file_get_contents](http://php.net/file_get_contents) | * | |
| `getFileLines($filename, $flags)`  | [file](http://php.net/file) | * | |
| `copy($source, $destination)`  | [copy](http://php.net/copy) | * | |
| `rename($source, $destination)`| [rename](http://php.net/rename) | * | |
| `unlink($filename)`  | [unlink](http://php.net/unlink) | * | |
| `makeDir($dirname, $mode, $rec)` | [mkdir](http://php.net/mkdir) | * | |
| `removeDir($dirname)`  | [rmdir](http://php.net/rmdir) | * | |
| `changeMode($filename, $mode)`  | [chmod](http://php.net/chmod) | * | |
| `changeOwner($filename, $owner)`  | [chown](http://php.net/chown) | * | |
| `changeGroup($filename, $group)`  | [chgrp](http://php.net/chgrp) | * | |
| `getMode($filename, $mask)`  | [fileperms](http://php.net/fileperms) | * | 2 |
| `getOwner($filename)`  | [fileowner](http://php.net/fileowner) | * | |
| `getGroup($filename)`  | [filegroup](http://php.net/filegroup) | * | |
| `getType($filename)`   | [filetype](http://php.net/filetype) | * | |
| `getSize($filename)`   | [filesize](http://php.net/filesize) | * | |
| `getModificationTime($filename)` | [filemtime](http://php.net/filemtime) | * | |
| `getAccessTime($filename)`  | [fileatime](http://php.net/fileatime) | * | |
| `getInodeChangeTime($filename)`  | [filectime](http://php.net/filectime) | * | |
| `touch($filename, $time, $atime)`  | [touch](http://php.net/touch) | * | |
| `changeUMask($mask)`  | [umask($mask)](http://php.net/umask) | | |
| `getUMask()`  | [umask(null)](http://php.net/umask) | | |
| `getStat($filename)`  | [stat](http://php.net/stat) | * | 3 |
| `clearStatCache($crp, $fn)`  | [clearstatcache](http://php.net/clearstatcache) | | |
| `getRealPath($filename)` | [realpath](http://php.net/realpath) | | |
| `createHardLink($targetName, $linkName)` | [link](http://php.net/link) | * | |
| `createSymbolicLink($targetName, $linkName)`  | [symlink](http://php.net/symlink) | * | |
| `getLinkTarget($linkName)`  | [readlink](http://php.net/readlink) | * | |
| `changeLinkOwner($linkName, $owner)` | [lchown](http://php.net/lchown) | * | |
| `changeLinkGroup($linkName, $group)` | [lchgrp](http://php.net/lchgrp) | * | |
| `getLinkStat($linkName)` | [lstat](http://php.net/lstat) | * | 3 |
| `getFreeSpace()`  | [disk_free_space](http://php.net/disk_free_space) | * | |
| `getTotalSpace()` | [disk_total_space](http://php.net/disk_total_space) | * | |
| `createTempFile()`  | [tmpfile](http://php.net/tmpfile) | * | |
| `glob($pattern, $flags)`  | [glob](http://php.net/glob) | * | |
| `changeCurrentDirectory($directory)` | [chdir](http://php.net/chdir) | * | |
| `getCurrentDirectory()`  | [getcwd](http://php.net/getcwd) | * | |

* **1**: `open` возвращает экземпляр [IFile](IFile)
* **2**: если указан аргумент `$mask` для метода `getMode`, он накладывается на результат: `getMode($fn, 0070)` - получить привилегии только для группы.
* **3**: `getStat` и `getLinkStat` возвращают экземпляр [Stat](Stat).

