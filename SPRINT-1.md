| **HU001 – Registro de Producto**                                                        |
|-------------------------------------------------------------------------------------------|
| **Crear Modelo**                                                                          |
| **Crear Serializador**                                                                    |
| **Crear APIView**                                                                         |
| **Crear la Ruta**                                                                         |
| **Crear Componente Frontend**                                                             |
| Crear Handler “Guardar”                                                                   |
| Agregar Botón “Nuevo Producto”                                                            |

| **HU002 – Actualización de Stock**                                                        |
|-------------------------------------------------------------------------------------------|
| **Crear/Actualizar Modelo**                                                               |
| **Crear Serializador**                                                                    |
| **Crear APIView**                                                                         |
| **Crear la Ruta**                                                                         |
| **Crear Componente Frontend**                                                             |
| Implementar Handler “Actualizar”                                                          |
| Agregar Botones de Acción                                                                   |

| **HU003 – Notificación de Stock Bajo**                                                    |
|-------------------------------------------------------------------------------------------|
| **Crear/Actualizar Modelo**                                                               |
| **Crear Serializador**                                                                    |
| **Crear APIView**                                                                         |
| **Crear la Ruta**                                                                         |
| **Crear Componente Frontend**                                                             |
| Implementar Lógica de Notificación                                                        |
| Desplegar Tabla de Stock al Restablecer                                                   |

| **HU004 – Registro de Usuario**                                                           |
|-------------------------------------------------------------------------------------------|
| **Crear/Actualizar Modelo (Usuarios)**                                                    |
| **Crear Serializador**                                                                    |
| **Crear APIView**                                                                         |
| **Crear Rutas**                                                                           |
| **Crear Componente Frontend**                                                             |
| Implementar Handler "Registrar"                                                           |
| Agregar Botón "Nuevo Usuario"                                                             |
| Desplegar Tabla de Usuarios                                                               |

| **HU005 – Gestión de Movimientos de Inventario**                                          |
|-------------------------------------------------------------------------------------------|
| **Crear/Actualizar Modelo (Movimiento)**                                                  |
| **Crear Serializador**                                                                    |
| **Crear APIView**                                                                         |
| **Crear Rutas**                                                                           |
| **Crear Componente Frontend (Tabla)**                                                     |
| Implementar Panel de Filtros                                                              |
| Incluir Botones “Guardar” y “Cancelar”                                                    |
| Implementar Función de Exportación                                                        |

| **HU006 – Búsqueda y Filtrado de Productos**                                    |
|---------------------------------------------------------------------------------|
| Crear/Actualizar Modelo                                                         |
| Crear Serializador                                                              |
| Crear APIView                                                                   |
| Crear la Ruta                                                                   |
| Crear Componente Frontend                                                       |
| Implementar Lógica de Actualización en Tiempo Real                              |
| Desplegar Tabla de Resultados                                                  |


| **HU007 – Generación de Reportes de Inventario**             |
|--------------------------------------------------------------|
| Crear modelo                                                 |
| Crear serializador                                           |
| Crear vista (APIView)                                        |
| Crear ruta                                                   |
| Crear componente (frontend)                                  |
| Crear handler/guard (para autorización)                      |
| Agregar botón nuevo (en la interfaz)                         |

| **HU008 – Registro de Devoluciones de Productos**                                 |
|-------------------------------------------------------------------------------------|
| Crear modelo                                                                        |
| Crear serializador                                                                  |
| Crear vista (APIView)                                                               |
| Crear ruta                                                                          |
| Crear componente (frontend)                                                         |
| Agregar lógica para registrar producto, cantidad y motivo de la devolución          |
| Agregar lógica para indicar si el producto se reincorpora al stock o se descarta       |
| Agregar lógica para guardar historial de devoluciones (fecha y usuario responsable)   |
| Agregar lógica para mostrar mensaje de confirmación tras el registro exitoso          |
| Agregar lógica para permitir editar o cancelar el registro antes de confirmar         |
| Agregar lógica para desplegar tabla con el producto devuelto tras guardar             |

| **HU009 – Control de Acceso por Roles**                                                                                                                                                                                                                                                                                   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Crear modelo                                                                                                                                                                                                                                                                                                               |
| Crear serializador                                                                                                                                                                                                                                                                                                         |
| Crear vista (APIView)                                                                                                                                                                                                                                                                                                      |
| Crear ruta                                                                                                                                                                                                                                                                                                                 |
| Crear componente (frontend)                                                                                                                                                                                                                                                                                                |
| Agregar lógica para asignar roles (por ejemplo, "Administrador" y "Empleado")                                                                                                                                                                                                                                               |
| Agregar lógica para que los empleados solo puedan visualizar productos y actualizar el stock                                                                                                                                                                                                                              |
| Agregar lógica para que solo los administradores puedan agregar o eliminar productos                                                                                                                                                                                                                                       |
| Bloquear accesos no autorizados y mostrar mensaje de error adecuado                                                                                                                                                                                                                                                        |
| Registrar log de todas las acciones críticas para auditoría                                                                                                                                                                                                                                                               |
| Crear formulario de edición de permisos con botones "Guardar Cambios" y "Cancelar"                                                                                                                                                                                                                                          |
| Actualizar roles en la base de datos al hacer clic en "Guardar Cambios" y mostrar mensaje de confirmación                                                                                                                                                                                                                    |
| Descartar modificaciones y volver a la vista anterior al hacer clic en "Cancelar"                                                                                                                                                                                                                                           |
| Mostrar tabla actualizada de permisos tras la edición                                                                                                                                                                                                                                                                      |

| **HU010 – Gestión de Usuarios y Permisos**                                                                                                                                                                       |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Crear modelo                                                                                                                                                                                                     |
| Crear serializador                                                                                                                                                                                               |
| Crear vista (APIView)                                                                                                                                                                                            |
| Crear ruta                                                                                                                                                                                                       |
| Crear componente (frontend)                                                                                                                                                                                      |
| Definir roles preestablecidos (administrador, encargado de inventario, auditor)                                                                                                                                  |
| Implementar autenticación segura (usuario y contraseña)                                                                                                                                                        |
| Asignar permisos que restrinjan el acceso a funciones críticas según rol                                                                                                                                         |
| Permitir crear, editar y eliminar usuarios, así como asignar o modificar roles                                                                                                                                   |
| Registrar log de acciones de administración para auditoría                                                                                                                                                     |
| Mostrar roles y permisos asignados a cada usuario en la interfaz                                                                                                                                                  |
| Notificar y bloquear el acceso en caso de intento de acceso no autorizado                                                                                                                                        |

| **HU011 – Editar Productos**                                         |
|----------------------------------------------------------------------|
| Crear modelo                                                         |
| Crear serializador                                                   |
| Crear vista (APIView)                                                |
| Crear ruta                                                           |
| Crear componente (frontend)                                          |
| Permitir modificar: nombre, código único, categoría, cantidad, precio, imagen |
| Validar unicidad del código y valores numéricos (cantidad ≥ 0, precio > 0) |
| Registrar fecha y usuario de edición                                 |
| Mostrar mensaje de confirmación al actualizar producto               |
| Agregar botón "Cancelar" para descartar cambios y volver a la vista    |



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
