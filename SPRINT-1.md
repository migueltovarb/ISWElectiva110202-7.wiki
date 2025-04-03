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
**HU004**
| **Tarea**                         | **Descripción**                                                                                                                                                                           |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Crear/Actualizar Modelo (Usuarios)** | Definir la clase `Usuario` con campos obligatorios: nombre, correo electrónico, contraseña, rol (predeterminado "Usuario") y fecha de registro (automática). Asegurar la unicidad del correo. |
| **Crear Serializador**            | Implementar `UsuarioSerializer` para convertir los datos de usuario a JSON y viceversa, incluyendo validaciones para correo único y requisitos mínimos de contraseña (mínimo 8 caracteres, combinación de mayúsculas, minúsculas y números). |
| **Crear APIView**                 | Desarrollar la vista (por ejemplo, `UsuarioCreateView`) para manejar el registro de usuarios, gestionar el envío de correo de confirmación y redirigir al usuario a la página de inicio de sesión una vez confirmado. |
| **Crear Rutas**                   | Configurar la ruta correspondiente en el backend (por ejemplo, `path('api/usuarios/', UsuarioCreateView.as_view())`) para exponer el endpoint de registro de usuarios.             |
| **Crear Componente Frontend**     | Diseñar el formulario de registro de usuarios (campos: nombre, correo, contraseña) con botones “Registrar” y “Cancelar”, mostrando indicadores claros para los campos obligatorios.   |
| **Implementar Handler "Registrar"** | Programar la lógica que, al presionar “Registrar”, envíe la información al backend, gestione la respuesta y active el envío de un correo de confirmación.                              |
| **Agregar Botón "Nuevo Usuario"** | Incluir un botón en la interfaz principal que abra el formulario de registro de usuarios.                                                                                                  
|
| **Desplegar Tabla de Usuarios**   | Al guardar el nuevo usuario, actualizar la interfaz para desplegar automáticamente una tabla que liste todos los usuarios registrados, mostrando datos como nombre, correo, rol y fecha de registro. |
**HU005**
| **Tarea**                                      | **Descripción**                                                                                                                                                                         |
|------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Crear/Actualizar Modelo (Movimiento)**       | Definir el modelo para movimientos de inventario, incluyendo campos: fecha, producto, cantidad, tipo (entrada o salida) y usuario responsable. Garantizar que los registros sean inmutables. |
| **Crear Serializador**                         | Implementar el serializador para movimientos, que convierta los datos a JSON y aplique las validaciones necesarias para la inmutabilidad.                                              |
| **Crear APIView**                              | Desarrollar la vista para consultar movimientos, aplicando filtros por fecha, producto y tipo; asegurando la actualización en tiempo real de la información.                          |
| **Crear Rutas**                                | Configurar la URL correspondiente para acceder al endpoint de movimientos (por ejemplo, `path('api/movimientos/', MovimientoAPIView.as_view())`).                                     |
| **Crear Componente Frontend (Tabla)**          | Diseñar una tabla interactiva que muestre los movimientos con columnas: fecha, producto, cantidad, tipo y usuario.                                                                      |
| **Implementar Panel de Filtros**               | Crear un panel de filtros en el frontend con controles para filtrar por fecha, producto y tipo (entrada/salida).                                                                          |
| **Incluir Botones “Guardar” y “Cancelar”**       | Agregar botones en el formulario de registro de un nuevo movimiento: “Guardar” para confirmar y registrar el movimiento, y “Cancelar” para descartar la operación.                  |
| **Implementar Función de Exportación**         | Desarrollar la funcionalidad que, al hacer clic en “Exportar a PDF/Excel”, despliegue una tabla con los movimientos actuales para luego completar la exportación.                   |

| **HU012 – Control de Consumo Interno**                                                                                                       |
|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Crear modelo**                                                                                                                              |
| **Crear serializador**                                                                                                                        |
| **Crear view**                                                                                                                                |
| **Crear ruta**                                                                                                                                |
| **Crear componente frontend**                                                                                                                 |
| Crear un formulario o pantalla que permita al usuario registrar el consumo interno y muestre el mensaje de confirmación. Incluir opción para generar o visualizar el reporte mensual en la interfaz. |
| **HU013 – Gestión de Transferencias de Inventario**                                                                                                                                   |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Crear modelo**                                                                                                                                                                       |
| **Crear serializador**                                                                                                                                                                 |
| **Crear view**                                                                                                                                                                         |
| **Crear ruta**                                                                                                                                                                         |
| **Crear componente frontend**                                                                                                                                                          |
| Crear un formulario o pantalla que permita al usuario registrar la transferencia y que despliegue un historial de transferencias. Permitir exportar el historial a PDF o Excel para su análisis. |

| **HU014 – Gestión de Productos Obsoletos o Descontinuados**                                                                                                                                               |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Crear modelo**                                                                                                                                                                                          |
| **Crear serializador**                                                                                                                                                                                    |
| **Crear view**                                                                                                                                                                                            |
| **Crear ruta**                                                                                                                                                                                            |
| **Crear componente frontend**                                                                                                                                                                             |
| Crear un formulario o pantalla que permita al usuario marcar productos como descontinuados u obsoletos, mostrando notificación de confirmación y permitiendo filtrar y visualizar el catálogo por estado. |

| **HU015 – Eliminación de Productos**                                                                                                                                                   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Crear modelo**                                                                                                                                                                        |
| **Crear serializador**                                                                                                                                                                  |
| **Crear view**                                                                                                                                                                          |
| **Crear ruta**                                                                                                                                                                          |
| **Crear componente frontend**                                                                                                                                                           |
| Crear un formulario o pantalla que permita al usuario seleccionar productos para su eliminación, mostrar un mensaje emergente de confirmación y ofrecer la opción de "deshacer" la eliminación durante un tiempo limitado. |

| **HU016 – Gestión de Devolución por Clientes**                                                                                                                                                     |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Crear modelo**                                                                                                                                                                                     |
| **Crear serializador**                                                                                                                                                                               |
| **Crear view**                                                                                                                                                                                       |
| **Crear ruta**                                                                                                                                                                                       |
| **Crear componente frontend**                                                                                                                                                                        |
| Crear un formulario o pantalla que permita al usuario registrar la devolución, mostrando un mensaje de confirmación al registrarla correctamente y permitiendo la edición o cancelación del proceso. |

| **HU017 – Generación de Órdenes de Compra Automáticas**                                                                                                                                 |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Crear modelo**                                                                                                                                                                        |
| **Crear serializador**                                                                                                                                                                  |
| **Crear view**                                                                                                                                                                          |
| **Crear ruta**                                                                                                                                                                          |
| **Crear componente frontend**                                                                                                                                                           |
| Crear un formulario o pantalla que permita al usuario revisar y ajustar las órdenes de compra generadas, mostrar notificaciones a los responsables y visualizar el historial de órdenes. |
