**HU001**
| **TAREA**                      | **Descripción**                                                                                                                                       |
|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Crear Modelo**               | Definir la clase `Producto` con campos: nombre, código único, categoría, cantidad y precio. Garantizar que el campo "código" sea único.               |
| **Crear Serializador**         | Implementar `ProductoSerializer` para convertir los datos de producto a JSON, incluyendo validaciones (valores positivos, unicidad del código).     |
| **Crear APIView**              | Desarrollar la vista (por ejemplo, `ProductoCreateView`) para manejar solicitudes de registro de productos y devolver mensajes de éxito o error.      |
| **Crear la Ruta**              | Configurar la URL que apunte a la APIView (ej. `path('api/productos/', ProductoCreateView.as_view())`).                                              |
| **Crear Componente Frontend**  | Diseñar el formulario de registro de productos con campos para nombre, código, categoría (dropdown), cantidad y precio, junto con botones Guardar y Cancelar. |
| **Crear Handler “Guardar”**    | Implementar la lógica para enviar los datos del formulario a la API, mostrando mensajes de confirmación ("Producto registrado correctamente") o error.|
| **Agregar Botón “Nuevo Producto”** | Incluir un botón en la interfaz principal que abra el formulario de registro de productos.                                                     |
**HU002**
| **Tarea**                         | **Descripción**                                                                                                                                                                 |
|-----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Crear/Actualizar Modelo**       | Modificar la lógica del modelo de Producto para permitir la actualización de la cantidad, asegurando que el campo “cantidad” se actualice correctamente y no acepte valores negativos. |
| **Crear Serializador**            | Implementar un serializador que gestione la actualización de la cantidad, incluyendo validaciones para que no se ingresen valores negativos y registrando fecha y usuario.       |
| **Crear APIView**                 | Desarrollar la vista (por ejemplo, `StockUpdateView`) que reciba la nueva cantidad, valide la operación y actualice el stock en la base de datos, generando alertas si es necesario. |
| **Crear la Ruta**                 | Configurar la URL que apunte a la APIView de actualización del stock (por ejemplo, `path('api/stock/update/', StockUpdateView.as_view())`).                                     |
| **Crear Componente Frontend**     | Diseñar un formulario o panel para actualizar el stock, con controles para aumentar/disminuir la cantidad y que muestre el stock actual y el nuevo valor a ingresar.          |
| **Implementar Handler “Actualizar”** | Programar la lógica que, al presionar “Guardar”, envíe los datos al backend y maneje la respuesta, mostrando un mensaje de confirmación o error, y permitiendo revertir cambios en caso de fallo. |
| **Agregar Botones de Acción**     | Incluir botones “Guardar” (para confirmar la actualización y registrar el cambio) y “Cancelar” (para descartar la modificación), ubicados de forma clara en el componente.        |
**HU003**
| **Tarea**                             | **Descripción**                                                                                                                                                                                          |
|---------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Crear/Actualizar Modelo**           | Definir o modificar la clase `Producto` para incluir un campo de "umbral" y un indicador de "estado de alerta" (por ejemplo, “Bajo” o “Normal”).                                                         |
| **Crear Serializador**                | Implementar `ProductoNotificacionSerializer` que gestione la conversión a JSON, incluyendo validaciones y la actualización del estado de alerta según el umbral configurado.                           |
| **Crear APIView**                     | Desarrollar la vista (por ejemplo, `NotificacionStockView`) que verifique el stock de cada producto, compare con el umbral, genere la notificación en la plataforma y envíe el correo al admin.      |
| **Crear la Ruta**                     | Configurar la URL que apunte a la APIView de notificación de stock bajo (por ejemplo, `path('api/notificaciones/', NotificacionStockView.as_view())`).                                                 |
| **Crear Componente Frontend**         | Diseñar un panel o sección en la interfaz (en React u otro framework) para mostrar las notificaciones de stock bajo, presentando nombre del producto, stock actual y umbral configurado.             |
| **Implementar Lógica de Notificación**| Programar la lógica que, al detectar que el stock de un producto es inferior al umbral, actualice el estado del producto, despliegue la notificación y envíe el correo electrónico al administrador.|
| **Desplegar Tabla de Stock al Restablecer** | Programar la funcionalidad que, una vez que el stock se reestablezca por encima del umbral, muestre automáticamente una tabla actualizada de stock en la interfaz, evidenciando el cambio de estado.  |

