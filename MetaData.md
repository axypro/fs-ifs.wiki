# Класс `axy\fs\ifs\MetaData`

Метод `$file->getMetaData()` возвращает информацию о потоке открытого файла, аналогичную функции [stream_get_meta_data](http://php.net/stream_get_meta_data).
Но если встроенная функция возвращает ассоциативный массив, то метод библиотеки - экземпляр класса `MetaData`, содержащего следующие публичные свойства:

* `filename` - алиас для `uri`
* `timed_out`
* `blocked`
* `eof`
* `unread_bytes`
* `stream_type`
* `mode`
* `seekable`
* `uri`

