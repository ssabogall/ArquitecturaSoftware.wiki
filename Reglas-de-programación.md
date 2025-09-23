title: "Guía de Buenas Prácticas en Laravel"
output: github_document
---

## 1. Introducción
Este manual recopila las **reglas esenciales de programación**, **buenas prácticas** y ejemplos aplicados a este proyecto Laravel.  
Su objetivo es servir como referencia para mantener **coherencia, legibilidad y calidad** en el código.

---

## 2. Reglas por Categorías

### 2.1 Rutas
- **Todas las rutas deben estar asociadas a un controlador.**  

```php
Route::get('/phones', 'App\Http\Controllers\MobilePhoneController@index')
     ->name('phones.index');
Usar prefijos y middleware cuando sea necesario:

php
Copiar código
Route::middleware(['auth', 'App\Http\Middleware\IsAdmin'])
     ->prefix('admin')->name('admin.')
     ->group(base_path('routes/admin.php'));
Evitar doble backslash en rutas.

Usar DELETE para eliminar recursos, no POST.

2.2 Controladores
Nunca hacer echo o imprimir directamente en un controlador.

Toda salida debe pasar por la vista o una respuesta HTTP.

Definir tipos de argumentos y retorno en los métodos:

php
Copiar código
public function show(): View { ... }
public function update(Request $request): RedirectResponse { ... }
No manejar la lógica visual: los controladores solo deben preparar datos para las vistas.

Validaciones: delegar al modelo para evitar duplicación:

php
Copiar código
User::validateProfile($request);
Empaquetar datos en un solo arreglo:

php
Copiar código
$viewData = ['user' => Auth::user()];
return view('auth.profile', $viewData);
2.3 Modelos
Documentar atributos:

php
Copiar código
/**
 * MOBILE PHONE ATTRIBUTES
 * $this->attributes['id'] - int - primary key
 * $this->attributes['name'] - string - phone name
 */
Usar getters y setters para manipular datos:

php
Copiar código
$phone->setName('Nuevo Nombre');
$name = $phone->getName();
Validaciones dentro del modelo:

php
Copiar código
public static function validate(Request $request): void { ... }
Definir relaciones explícitas:

php
Copiar código
public function reviews(): HasMany { ... }
public function specification(): HasOne { ... }
2.4 Vistas
Todas las vistas deben ser Blade.

Extender un layout (layouts.app o layouts.admin):

blade
Copiar código
@extends('layouts.app')
Nunca abrir y cerrar PHP en las vistas.

Evitar texto plano; usar lang para traducciones:

blade
Copiar código
<h1>{{ __('messages.home_headline') }}</h1>
Usar secciones y partials para organizar contenido:

blade
Copiar código
@section('content')
    @include('phones.partials.card', ['phone' => $phone])
@endsection
2.5 Buenas prácticas generales
Ejecutar Laravel Pint para mantener estilo consistente:

bash
Copiar código
./vendor/bin/pint
Eliminar código no usado (factories, métodos innecesarios).

Mantener consistencia en commits: mensajes claros y descriptivos.

Ejemplos de mensajes de commit:

vbnet
Copiar código
Crear Partial Card
Corrección getPhotoURL
CRUD MobilePhone
Usar eager-loading de relaciones cuando se necesiten múltiples asociaciones.

Usar nombres claros y significativos en variables, métodos y rutas.

3. Ejemplos prácticos de buenas prácticas
Ejemplo de controlador limpio
php
Copiar código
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
Ejemplo de modelo limpio
php
Copiar código
public function getPhotoUrl(): ?string
{
    $value = $this->attributes['photo_url'] ?? null;
    if (empty($value)) return null;
    return asset(ltrim($value, '/'));
}
Ejemplo de vista limpia (Blade)
blade
Copiar código
@extends('layouts.app')

@section('content')
<div class="text-center">
    <h1>{{ __('messages.home_headline') }}</h1>
</div>
@endsection