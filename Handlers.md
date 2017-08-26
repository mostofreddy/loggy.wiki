| Namespace | Class | Descripción |
|---|---|---|
| \Resty\Loggy\Handler | Screen | Escribe el log en pantalla |
| \Resty\Loggy\Handler | File | Escribe el log en un archivo físico |
| \Resty\Loggy\Handler | Dummy | No escribe en ningún lado |

## File

**Formato de salida**

El formarto por defecto es el siguiente:

```
[<date>] <level> <channel> uid:<uid> - <message> - <context>
```

Ejemplo:

```
[2016-09-16T22:21:29+00:00] NOTICE @mychannel uid:247718aafa737ead54883d646a0ec6d1 - mensaje de alerta - {"file":"\/tmp\/asdasd","line":45}
```

*date*

Formato en estándar [ISO 8601](http://www.iso.org/iso/home/store/catalogue_tc/catalogue_detail.htm?csnumber=40874)

*level*

Nombre del nivel del log (PSR-3):

* debug
* info
* notice
* warning
* error
* critical
* alert
* emergency

*channel*

Nombre del canal de mensajería

*uid*

Identificador único del request. Todos los logs de un request tienen el mismo uid para poder identificarlos facilmente

*message*

Mensaje

*context*

Contexto en formato json

__Ejemplo__

```
use Resty\Loggy\Logger;
use Resty\Loggy\Handler\File;

$handlerFile = (new File(Logger::DEBUG))->config(['output' => '/tmp','fileName' => 'tracking']);

$logger = Logger::get("mychannel", [$handlerFile]);
```

## Screen

__Ejemplo__

```
use Resty\Loggy\Logger;
use Resty\Loggy\Handler\Screen;

$handlerScreen = new Screen(Logger::DEBUG);

$logger = Logger::get("mychannel", [$handlerScreen]);
```

Dummy
------

__Ejemplo__

```
use Resty\Loggy\Logger;
use Resty\Loggy\Handler\Dummy;

$handlerDummy = new Dummy(Logger::DEBUG);

$logger = Logger::get("mychannel", [$handlerDummy]);
```
