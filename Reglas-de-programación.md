## 🐘 Guía de Estilo de Código PHP

### **Convenciones de Nomenclatura**

- **Funciones y Variables:** deben utilizar el formato `camelCase`.  
  Ejemplo: `obtenerDatosUsuario()`, `correoUsuario`
- **Clases:** deben utilizar el formato `PascalCase`.  
  Ejemplo: `ControladorUsuario`, `ServicioCorreo`
- **Constantes:** deben escribirse en **MAYÚSCULAS** con guiones bajos.  
  Ejemplo: `MAX_USUARIOS`, `API_KEY`
- **Rutas:** deben definirse en **minúsculas**, con las funcionalidades separadas por barras (`/`).  
  Ejemplo: `controlador/funcionalidad`, por ejemplo `item/agregar`

---

### **Espaciado e Indentación**

El proyecto utiliza **[Laravel Pint](https://laravel.com/docs/master/pint)** como formateador automático de código PHP.  
Laravel Pint garantiza un espaciado, indentación y consistencia adecuados según el **[Estándar de Codificación PSR-12](https://www.php-fig.org/psr/psr-12/)**.

Antes de cada commit, es **obligatorio** ejecutar Laravel Pint para asegurar que los archivos PHP estén correctamente formateados.

Para ejecutar Laravel Pint, utiliza el siguiente comando en la terminal:

```bash
./vendor/bin/pint
```

---

### **Cuándo Usar Laravel Pint**

Laravel Pint debe utilizarse **frecuentemente durante el ciclo de desarrollo**, idealmente **antes de cada commit**, para garantizar un estilo de código limpio y consistente en todo el proyecto.
