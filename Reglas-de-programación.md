# Guía de Buenas Prácticas en Laravel

## 1. Introducción
Este manual recopila las **reglas esenciales de programación**, **buenas prácticas** y ejemplos aplicados a este proyecto Laravel. Su objetivo es servir como referencia para mantener **coherencia, legibilidad y calidad** en el código.

---

## 2. Reglas por Categorías

### 2.1 Rutas
- **Todas las rutas deben estar asociadas a un controlador.**
    ```php
    Route::get('/phones', 'App\Http\Controllers\MobilePhoneController@index')
         ->name('phones.index');
    ```
- **Usar prefijos y `middleware` cuando sea necesario.**
    ```php
    Route::middleware(['auth', 'App\Http\Middleware\IsAdmin'])
         ->prefix('admin')->name('admin.')
         ->group(base_path('routes/admin.php'));
    ```
- **Evitar dobles `backslash` (\\) en las rutas.**
- **Usar `DELETE` para eliminar recursos, no `POST`.**

### 2.2 Controladores
- **Nunca hacer `echo` o imprimir directamente en un controlador.** Toda salida debe pasar por la vista o una respuesta HTTP.
- **Definir tipos de argumentos y de retorno** en los métodos.
    ```php
    public function show(): View { ... }
    public function update(Request $request): RedirectResponse { ... }
    ```
- **No manejar la lógica visual:** los controladores solo deben preparar datos para las vistas.
- **Delegar validaciones al modelo** para evitar duplicación.
    ```php
    User::validateProfile($request);
    ```
- **Empaquetar datos para la vista** en un solo arreglo.
    ```php
    $viewData = ['user' => Auth::user()];
    return view('auth.profile', $viewData);
    ```

### 2.3 Modelos
- **Documentar los atributos** del modelo.
    ```php
    /**
     * MOBILE PHONE ATTRIBUTES
     * $this->attributes['id'] - int - primary key
     * $this->attributes['name'] - string - phone name
     */
    ```
- **Usar `getters` y `setters`** para manipular datos.
    ```php
    $phone->setName('Nuevo Nombre');
    $name = $phone->getName();
    ```
- **Las validaciones deben estar dentro del modelo.**
    ```php
    public static function validate(Request $request): void { ... }
    ```
- **Definir relaciones explícitas** con su tipo de dato.
    ```php
    public function reviews(): HasMany { ... }
    public function specification(): HasOne { ... }
    ```

### 2.4 Vistas
- **Todas las vistas deben ser Blade.**
- **Extender un `layout`** (`layouts.app` o `layouts.admin`).
    ```blade
    @extends('layouts.app')
    ```
- **Nunca abrir y cerrar etiquetas de PHP (`<?php ?>`)** en las vistas.
- **Evitar texto plano; usar el helper `lang`** para traducciones.
    ```blade
    <h1>{{ __('messages.home_headline') }}</h1>
    ```
- **Usar secciones (`@section`) y parciales (`@include`)** para organizar el contenido.
    ```blade
    @section('content')
        @include('phones.partials.card', ['phone' => $phone])
    @endsection
    ```

### 2.5 Buenas Prácticas Generales
- **Ejecutar Laravel Pint** para mantener un estilo de código consistente.
    ```bash
    ./vendor/bin/pint
    ```
- **Eliminar código no utilizado** (factories, métodos innecesarios, etc.).
- **Mantener consistencia en los `commits`** con mensajes claros y descriptivos.
    ```
    feat: Crear Partial Card
    fix: Corrección en getPhotoURL
    refactor: Actualizar CRUD de MobilePhone
    ```
- **Usar *eager-loading* de relaciones** cuando se necesiten múltiples asociaciones para evitar consultas N+1.
- **Usar nombres claros y significativos** en variables, métodos y rutas.

---

## 3. Ejemplos Prácticos

### Ejemplo de Controlador Limpio
```php
public function update(Request $request): RedirectResponse
{
    User::validateProfile($request);

    $user = Auth::user();
    $user->setName((string) $request->input('name'));
    $user->setPhone($request->input('phone'));
    $user->save();

    return redirect()->route('profile.show')->with([
        'flash.message_key' => 'messages.profile_updated',
        'flash.level' => 'success',
    ]);
}
```
### Ejemplo de vista limpia:
```blade
@extends('layouts.app')

@section('content')
<div class="text-center">
    <h1>{{ __('messages.home_headline') }}</h1>
</div>
@endsection
```