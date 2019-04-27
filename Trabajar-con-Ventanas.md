Webos proporciona la clase Webos\Visual\Window como la base para la creación de cualquier elemento bajo el concepto de ventana.
Éste contendrá objetos denominados "controles" en su interior, y a su vez podrá incrustar otras ventanas, como se verá en el apartado correspondiente.

La misma ya provee de comportamientos para mover, cambiar de tamaño, su barra de título y controles de la misma.

Se puede interactuar con ellas mediante eventos que lanzan y a los que se pueden suscribir. Al abrir una ventana se pueden proporcionar parámetros que serán recibidas por el inicializador para saber por ejemplo que deben mostrarse los datos de un determinado registro en la misma.

## Indice de contenido:
1. Creación de elementos
2. Interactuar con sus eventos
3. Pasaje de parámetros

## 1. Creación de elementos.
Se creará una nueva clase y se especializa el método initialize() de la siguiente manera:

```php
class MiLista extends Webos\Visual\Window {
    public function initialize(array $paramters = []) {
        $this->list = $this->createDataTable();
        $this->list->addColumn('id');
        $this->list->addColumn('name');
        $this->list->addWindowButton('Close')->closeWindow(); // El método indica que el botón cierra la ventana.

        $rs = Database::GetQueryRecords("
            SELECT id, name FROM users
        ");
        $this->list->rows = $rs;
    }
}
```

Ahora falta abrir la ventana, para ello lo hacemos desde el método main() de nuestra aplicación.
```php
    public function main() {
        $this->openWindow(MiLista::class);
    }
```
ó desde el evento click de un botón
```php
    // ...
    public function initialize(array $params = []) {
        $this->createButton('Mostrar Lista')->click(function() {
            $this->openWindow(MiLista::class);
        });
    }
    // ...
```

## 2. Interactuar con sus eventos
Supongamos que deseamos conocer que el usuario ha cerrado la ventana y realizar alguna acción.
Para ello al abrir la ventana agregamos una función suscriptora del evento close, de la siguiente forma:
```php
    $this->openWindow(MiLista::class)->onClose(function($source) {
        $this->messageWindow('Cerraste la ventana ' . $source->title);
    });
```

Desde el lado de la ventana se pueden lanzar eventos

```php
    $this->triggerEvent('optionPicked', ['id' => 'one']);
```
Para más información sobre la interacción con eventos, véase el apartado de eventos.

## 3. Pasaje de parámetros
Este método no es bidireccional como con eventos.
El que invoca la ventana puede pasar parámetros en formato de array, que los recibirá el método initialize

```php
    // El que abre la ventana
    $this->openWindow(MiVentana::class, [ 'id' => 'uno' ]);

    // y en la clase MiVentana
    public function initialize(array $params = []) {
        if (empty($params['id'])) {
            throw new \Exception('Falta parámetro requerido: id');
        }
        $this->title = 'Editando: ' . $params['id'];
    }
```
En el ejemplo expuesto quien abre la ventana pasa la clave 'id', y el inicializador valida que la clave esté presente, además de utilizarla para completar el título.
Dicha validación puede realizarse especializando el método getRequiredParams() en la clase de la venatna:

```php
    public function getRequiredParams(): array {
        return ['id'];
    } 
```