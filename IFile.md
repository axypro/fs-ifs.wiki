# Интерфейс `axy\fs\ifs\IFile`

Встроенная функция `fopen($filename, $mode`) возвращает идентификатор файла, который следует передавать в функции для работы с ним, вроде `fread()`.

Метод `open()` библиотеки возвращает объект, который позволяет работать с потоком открытого файла.

```php
use axy\fs\ifs\errors\FSError;

try {
    $file = $fs->open('a.txt', 'rt');
} catch (FSError $e) {
    echo 'Error';
    return false;
}

while (!$file->isEOF()) {
    echo $file->getLine().PHP_EOL;
}

$file->close();
```

Также, как и в [IFS](IFS) эти методы бросают [исключения](errors), вместо вывода сообщений.

|  Метод  |   Аналог  | Искл | Комментарий |
|---------|-----------|------|-------------|
| `close()` | [fclose](http://php.net/fclose) | * | |
| `isEOF()` | [feof](http://php.net/feof) | * | |
| `flush()` | [fflush](http://php.net/fflush) | * | |
| `write($data, $length)` | [fwrite](http://php.net/fwrite) | * | |
| `read($length)` | [fread](http://php.net/fread) | * | |
| `getChar()` | [fgetc](http://php.net/fgetc) | * | |
| `getLine($length)` | [fgets](http://php.net/fgets) | * | |
| `lock($operation, &$wb)` | [flock](http://php.net/flock) | * | |
| `getStat()` | [fstat](http://php.net/fstat) | * | [Stat](Stat) |
| `setPosition($offset, $whence)` | [fseek](http://php.net/fseek) | * | |
| `getPosition()` | [ftell](http://php.net/ftell) | * | |
| `rewindPosition()` | [rewind](http://php.net/rewind) | * | |
| `truncate($size)` | [truncate](http://php.net/truncate) | * | |
| `getMetaData()` | [stream_get_meta_data](http://php.net/stream_get_meta_data) | * | [MetaData](MetaData) |

