| Namespace | Class | Descripción |
|---|---|---|---|---|
| \Resty\Loggy\Handler | Screen | Escribe el log en pantalla |
| \Resty\Loggy\Handler | File | Escribe el log en un archivo físico |
| \Resty\Loggy\Handler | Dummy | No escribe en ningún lado |



Screen
------

```
use Resty\Loggy\Logger;
use Resty\Loggy\Handler\Screen;

$handlerScreen = new Screen(Logger::DEBUG);

$logger = Logger::get("mychannel", [$handlerScreen]);
```

File
------

### Configuración

| Parametro | Descripción |
|---|---|
| \Resty\Loggy\Handler | Screen | Escribe el log en pantalla |
| \Resty\Loggy\Handler | File | Escribe el log en un archivo físico |
| \Resty\Loggy\Handler | Dummy | No escribe en ningún lado |

```
use Resty\Loggy\Logger;
use Resty\Loggy\Handler\File;

$handlerFile = (new File(Logger::DEBUG))->config(['output' => '/tmp','fileName' => 'tracking']);

$logger = Logger::get("mychannel", [$handlerFile]);
```

Dummy
------

```
use Resty\Loggy\Logger;
use Resty\Loggy\Handler\Dummy;

$handlerDummy = new Dummy(Logger::DEBUG);

$logger = Logger::get("mychannel", [$handlerDummy]);
```
