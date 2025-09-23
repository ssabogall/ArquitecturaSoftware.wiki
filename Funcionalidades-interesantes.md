# Funcionalidades Interesantes

## 1. 🛒 **Sistema de Carrito Transaccional con Manejo de Inventario**

**Descripción:** Sistema complejo que maneja el carrito en sesión y ejecuta checkout con transacciones ACID, incluyendo validación de stock y rollback automático en caso de errores.

**Archivos de Implementación:**
- **`app/Http/Controllers/CartController.php`** - **Línea 111**: Método `checkout()` - Inicio de la funcionalidad
- **`app/Http/Controllers/CartController.php`** - **Línea 136**: Transacción - `DB::beginTransaction()`
- **`app/Http/Controllers/CartController.php`** - **Línea 149**: Actualización de inventario - `$phone->setStock($phone->getStock() - $qty)`
- **`app/Http/Controllers/CartController.php`** - **Línea 160**: Rollback automático - `DB::rollBack()`

**Complejidad Técnica:**
- Transacciones de base de datos con ACID compliance
- Manejo de concurrencia en actualización de inventario
- Estado temporal del carrito en sesión
- Validación de integridad de datos antes y durante el checkout

---

## 2. 📊 **Sistema de Agregaciones Complejas para Rankings de Productos**

**Descripción:** Implementación avanzada de queries con agregaciones múltiples para calcular promedios de reviews aprobadas y generar rankings de productos más populares con optimización de consultas.

**Archivos de Implementación:**
- **`app/Http/Controllers/HomeController.php`** - **Línea 19**: Query principal con agregaciones
- **`app/Http/Controllers/HomeController.php`** - **Línea 20**: `withAvg()` condicional - Solo reviews aprobadas
- **`app/Http/Controllers/HomeController.php`** - **Línea 23**: `withCount()` condicional - Conteo de reviews aprobadas
- **`app/Http/Controllers/HomeController.php`** - **Línea 26**: Ordenamiento por rating y popularidad

**Complejidad Técnica:**
- Agregaciones condicionales usando closures en Eloquent
- Optimización para evitar N+1 queries
- Cálculos estadísticos en tiempo real
- Filtrado por estado de reviews (`status = 'approved'`)

---

## 3. 🔒 **Sistema de Autorización Multinivel con Middleware Personalizado**

**Descripción:** Arquitectura de seguridad robusta que combina middleware personalizado, control de roles de usuario y validación de propiedad de recursos con múltiples niveles de autorización.

**Archivos de Implementación:**
- **`app/Http/Middleware/IsAdmin.php`** - **Línea 19**: Validación principal - `auth()->user()->isStaff()`
- **`app/Http/Controllers/OrderController.php`** - **Línea 28**: Validación de propiedad de orden
- **`app/Http/Controllers/OrderController.php`** - **Línea 37**: Validación en método `cancel()`
- **`app/Http/Controllers/OrderController.php`** - **Línea 57**: Validación en método `return()`

**Complejidad Técnica:**
- Middleware personalizado para control de roles
- Validación de autorización a nivel de recurso específico
- Control de acceso basado en propiedad de datos
- Separación clara entre usuarios regulares y staff

---

## 4. 📄 **Sistema de Gestión de Estados con Workflow de Aprobación**

**Descripción:** Implementación de máquina de estados finitos para el workflow de reviews con transiciones controladas, validaciones de negocio y manejo de estados múltiples (pending → approved/rejected).

**Archivos de Implementación:**
- **`app/Http/Controllers/Admin/ReviewController.php`** - **Línea 27**: Método `approve()` con validación de estado
- **`app/Http/Controllers/Admin/ReviewController.php`** - **Línea 28**: Validación - `$review->getStatus() !== 'approved'`
- **`app/Http/Controllers/Admin/ReviewController.php`** - **Línea 38**: Método `reject()` con validación de estado  
- **`app/Http/Controllers/OrderController.php`** - **Línea 41**: Validación de estados válidos para cancelación

**Complejidad Técnica:**
- Máquina de estados finitos con transiciones controladas
- Validación de reglas de negocio antes de cambios de estado
- Workflow de aprobación con diferentes roles (admin vs usuario)
- Integridad referencial en cambios de estado

---

## 📁 **Ubicación Exacta de Archivos**

```
C:\Users\Lenovo\Documents\Universidad\2025-2\Arquitectura de software\Proyecto_Tienda\ArquitecturaSoftware\
├── app\Http\Controllers\
│   ├── CartController.php (Líneas: 111, 136, 149, 160)
│   ├── HomeController.php (Líneas: 19, 20, 23, 26)
│   ├── OrderController.php (Líneas: 28, 37, 41, 57)
│   └── Admin\
│       └── ReviewController.php (Líneas: 27, 28, 38)
└── app\Http\Middleware\
    └── IsAdmin.php (Línea: 19)
```

## 🎯 **Criterios de Selección Técnica**

Estas funcionalidades fueron seleccionadas considerando criterios de **ingeniería de sistemas**:

1. **Complejidad Arquitectónica:** Requieren coordinación de múltiples componentes (DB, cache, sesión, validaciones)
2. **Patrones de Diseño:** Implementan Transaction Script, State Machine, Authorization patterns
3. **Rendimiento:** Optimizaciones de consultas y manejo eficiente de recursos
4. **Robustez:** Manejo de errores, rollback automático, validaciones múltiples
5. **Escalabilidad:** Diseño preparado para concurrencia y crecimiento de datos
