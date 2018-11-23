Para la creación de ventanas, se provee la clase `Webos\Visual\Window` la cual se puede instanciar directamente, pero es recomendable crear una nueva para su posterior reutilización.

Subclases útiles de Window son las siguientes (en el namespace Webos\Visual\Windows): `Application`, `Confirm`, `Message`, `Prompt`, `Wait` y algunas específicas como `DataList`, `Embedder`, `Exception`

Como se creará una ventana de aplicación, la clase a utilizar será `Webos\Visual\Windows\Application`

En el presente tutorial es recomendable crear una archivo `MyProject/src/Windows/Main.php` con la clase `Main` con el siguiente contenido:

```php
<?php

namespace MyProject\Windows;

use Webos\Visual\Windows\Application as ApplicationWindow;

class Main extends ApplicationWindow {
    public function initialize(array $params = []) {
        // Aquí va el código que se ejecuta cada vez que se abre una ventana.
    }
}
```

y para inicalizarla, se modifica la aplicación del tutorial anterior reemplazando el código del método main quedando de la siguiente forma:

```php
    public function main(array $params = []) {
        $this->openWindow(Windows\Main::class);
    }
```

El método openWindow como indica su nombre permite abrir una ventana especificando una clase, y como segundo parámetro opcional, un array asociativo que lo recibirá el método initialize de la clase que define deicha ventana.