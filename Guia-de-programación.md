# Código Limpio

## Recomendaciones de código limpio

1. **Rutas consistentes**  
   Todas las rutas deben tener el mismo formato. En este caso, usaremos **String-based reference**.

2. **Definición de datos**  
   No es la mejor práctica definir datos en el controlador. Lo ideal sería obtenerlos desde un modelo o una base de datos.

3. **Estilo de código**  
   Ejecutar Laravel Pint para corrección de estilo (`./vendor/bin/pint`).

4. **Responsabilidad de las rutas**  
   Las rutas solo deben encargarse de llamar métodos en los controladores. No deben ser funciones ni nada parecido.

5. **Definición de tipos en métodos**  
   En los métodos se debe definir tipos a los argumentos y de retorno.

6. **Empaquetado de datos**  
   Se deben empaquetar todos los datos que se envían a la vista en un único arreglo asociativo.

7. **Capa visual**  
   El controlador NO debe contener o definir elementos de la capa visual de la aplicación.

8. **Uso de texto plano en vistas**  
   No pasar texto plano en las vistas, utilizar `lang` mediante el sistema `localization` que provee Laravel.

9. **Atributos privados y acceso**  
   Se deben colocar los atributos privados y usar getters y setters para acceder o modificar los datos. Estos deben crearse en el modelo.

10. **Eager-loading de relaciones**  
    Si estás cargando una instancia de un modelo y sabes que trabajarás con sus relaciones, puedes elegir **eager-load** una o varias de sus relaciones.

11. **Uso de factories**  
    Si no se usa una factory, se debe eliminar del modelo.

12. **Comentarios en el modelo**  
    En el modelo se debe hacer un comentario con los atributos con el siguiente formato:
    ```php
    /**
     * PRODUCT ATTRIBUTES
     *
     * $this->attributes['id'] - int - contains the product primary key (id)
     * $this->attributes['name'] - string - contains the product name
     * $this->attributes['price'] - int - contains the product price
     * $this->comments - Comment[] - contains the associated comments
     */
    ```

13. **Importación de clases**  
    Las clases importadas deben ir al inicio del archivo, luego solo se usa el `use`.

14. **Validaciones en el modelo**  
    Definir las validaciones en el modelo, no en los controladores, para evitar código duplicado. Se debe crear una función llamada `validate()`.

15. **Uso de ID**  
    El `id` es de tipo `string`.

16. **Uso de rutas DELETE**  
    Se recomienda utilizar `DELETE` en la ruta `delete`, en vez de `POST`.

17. **Eliminación de setID()**  
    Se recomienda no definir `setID()` y se recomienda incluir los getters de `created_at` y `updated_at`.

18. **Pasaje de datos desde controladores**  
    Desde los controladores, la información a las vistas se debe pasar en arreglos, como sigue:
    ```php
    $viewData = []
    ```

---

**Código Limpio 1**  
(Sección de ejemplo de código limpio)

**Código Limpio 2**  
(Sección de ejemplo de código limpio)
