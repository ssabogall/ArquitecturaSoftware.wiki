**FUNCIONALIDADES ADICIONALES**

**1. Mostrar en la home page los 3 productos con la valoración más alta:** se encuentra en HomeController.php líneas 17-35, donde se calcula el top 3 por promedio de reseñas aprobadas.

**2. Implementar una barra de búsqueda en la sección productos (Permite buscar por nombre o marca):** está en MobilePhoneController.php líneas 22-47 donde filtra los productos por nombre o marca usando el parámetro q.

**3. Generar y descargar la factura del pedido en formato PDF:** está en OrderController.php líneas 97-119 y en resources/orders/invoice.blade.php esta la plantilla Blade que se usa para renderizar la factura.

**4. Cuando haya 5 o menos unidades se notificará en la página de dicho producto:** en resources/phones/show.blade.ph líneas 20-24 hay una condición Blade que verifica si el stock es mayor que 0 y menor o igual a 5 