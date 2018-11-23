WebOS fue creado ideado cuando se comenzaron a desarrollar los Web Desktop y Web O.S.
Es precisamente una combinación de ambos conceptos. Un sistema operativo web pensado para el desarrollo de aplicaciones al estilo escritorio vía web. 

Con WebOS se desarrolla sólo la interfaz de usuario y la lógica de la aplicación como cliente de un sistema complejo. Es decir que no provee herramientas para acceso a datos, log, etc.
Por eso con WebOS siempre se trabaja con componentes visuales desde PHP tal como Ventas, Botones, Listas, Arboles, Cuadros de Pestañas, etc, sin necesidad de preocuparse por su implementación técnica (HTML, CSS, JavaScript, etc)
Cuando se trabaja con una aplicación desarrollada con esta herramienta sólo se piensa en los componentes y su interacción mediante eventos: click, dejar de escribir, cerrar, etc... Por ejemplo:

```php
<?php
use Webos\VisualObjects\Window;

// Creacion de una ventana de Login.
class MiPrimerVentana extends Window {

    // Cada vez que se abre una ventana, se ejecuta su método initialize()
    public function initialize(array $params = []) {
        // Creacion de los campos usuario y clave
        $this->createTextBox('Username', 'username');
        $this->createPasswordBox('Password', 'password');

        // Creacion del botón login.
        $this->createWindowButton('Login')->onClick(function() {
            // Función que se ejecutará cuando se haga click en el botón.

            $form = $this->getFormData(); // Array asociativo con los datos completados.

            // Validación de datos ingresados. (ejemplo didáctico)
            if ($form['username'] == 'root' && $form['password'] == 'root') {

                // Se muestra mensaje de bienvendida
                $this->messageWindow('Bienvenido!');
            } else {

                // Se informa que hay un error.
                $this->messageWindow('Datos incorrectos!');
            }
        });
    }
}
```

Es fácil ver cómo se interactúa con los elementos gráficos, que luego WebOS se encargará de mostrar en un navegador apropiadamente.

Antes de iniciar un tutorial se enuncian algunas características del Framework:

* Es orientado a objetos y aspectos
* Dirigido por eventos
* Semántico
* Provee componentes prefabricados





