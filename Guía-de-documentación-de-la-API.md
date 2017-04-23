> A continuación se muestra un ejemplo de cómo se debería documentar un endpoint de esta aplicación. Para utilizar este formato en tu documentación, presiona el botón **Edit** y copia el formato desde el *Título del Recurso*, asegurándote de borrar los comentarios. Basado en [este gist de @iros](https://gist.github.com/iros/3426278)

**Título del Recurso**
----
Cualquier información adicional sobre el recurso debe ir descrita aquí. Utilice términos generales que cubran los casos tanto de peticiones como de envíos de información.

* **URL**

  `/nombre_del_recurso/:uid`

* **Métodos:**
  
  `GET` | `POST` | `DELETE` | `PUT`
  
*  **Parámetros de URL**

   > Si existen parámetros de URL, ordénalos de acuerdo a cómo se mencionan en la URL y sepáralos de acuerdo a requeridos y opcionales. En el caso de opcionales, puede indicar el valor por defecto.

   **Requeridos:**
 
   `uid=[alfanumérico]`

   **Opcionales:**
 
   `format=(json|xml)` Valor por defecto: `json`.

* **Datos del Cuerpo**

  > Si estás haciendo una llamada tipo `POST` o `PUT`, describir el cuerpo de la llamada, utilice el mismo formato que los parámetros de URL y separe entre requeridos y opcionales. 

* **Respuesta con Éxito:**

  * **Código:** 200 SUCCESS <br />
    **Contenido:** `{ id : 'qwerty-uiop-123', name: 'recurso de ejemplo' }`
 
* **Respuesta con Error:**

  > La aplicación puede entregar varios errores y puede parecer repetitivo documentarlos todos, pero esto evita supuestos en la forma en que se comporta la aplicación. Más información sobre códigos de error en <https://httpstatuses.com/>.

  * **Código:** 401 UNAUTHORIZED <br />
    **Contenido:** `{ error : "No tienes privilegios para ver este recurso" }`

  * **Código:** 404 NOT FOUND <br />
    **Contenido:** `{ error : "No existe usuario con ese UID" }`

* **Llamada de Ejemplo:**

  > Dependiendo del ámbito de la llamada, puedes escribir un ejemplo en uno o varios lenguajes ejecutables, como curl, jQuery, etc. Esto simplificaría la vida de algunos al querer usar el sistema y puede ayudar a explicar el uso del recurso o método. Puedes obtener los nombres de los lenguajes soportados por el resaltador de código en <https://highlightjs.org/static/demo/>.

  * **curl:**

    ```bash
    $ curl -X PUT http://www.cime.cl/nombre_del_recurso/qwerty-uiop-123 -d '{"name": "nuevo nombre"}'
    ```

  * **jQuery (ES2015):**
    
    ```javascript
    let recursoActualizado = { name: 'nuevo nombre' };
    $.ajax({
      url: 'http://www.cime.cl/nombre_del_recurso/qwerty-uiop-123',
      method: 'PUT',
      data: JSON.stringify(recursoActualizado)
    }).done((response) => {
      console.log(`se ha actualizado el nombre a ${response.name}`);
    })
    ```
        