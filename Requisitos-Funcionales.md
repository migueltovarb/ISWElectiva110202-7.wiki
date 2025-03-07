1. Gestión de Productos

RQF-001 - Registro de Productos:
Como administrador, quiero registrar nuevos productos en el inventario para asegurarme de que la base de datos de productos esté actualizada y refleje correctamente los artículos disponibles en el almacén.

RQF-002 - Actualización de Stock:
Como empleado, quiero poder modificar la cantidad de productos en el inventario para reflejar los cambios en el stock de manera precisa y mantener la información actualizada.

RQF-003 - Verificación de Duplicados:
Como administrador, quiero evitar registrar productos duplicados en el inventario para mantener la base de datos limpia y evitar confusiones.

RQF-004 - Visualización de Productos:
Como usuario, quiero poder visualizar todos los productos en el inventario con sus detalles relevantes (nombre, código, cantidad, categoría) para realizar consultas de manera eficiente.
![image](https://github.com/user-attachments/assets/cbef240f-354b-4109-966c-c35bcf080826)

2. Gestión de Stock y Alertas

RQF-005 - Notificación de Stock Bajo:
Como administrador, quiero recibir alertas cuando el stock de un producto esté por debajo del umbral mínimo para poder tomar decisiones oportunas y evitar desabastecimientos.

RQF-006 - Alertas de Stock Mínimo:
Como empleado, quiero configurar alertas para recibir notificaciones cuando el stock de un producto esté cerca de agotarse para tomar medidas rápidamente.

RQF-007 - Control de Cantidades Negativas:
Como empleado, quiero que el sistema valide que no se pueda registrar una cantidad negativa al modificar el stock de un producto para evitar errores de inventario.
![image](https://github.com/user-attachments/assets/80d07636-2a9b-4741-8178-897cc9ab48a0)
3. Gestión de Usuarios y Permisos

RQF-008 - Gestión de Usuarios:
Como administrador, quiero gestionar los usuarios y sus permisos para controlar quién puede modificar el inventario y realizar otras acciones en la plataforma.

RQF-009 - Asignación de Roles y Permisos:
Como administrador, quiero asignar roles y permisos a los usuarios (empleados, auditores, etc.) para asegurarme de que solo las personas autorizadas puedan realizar acciones específicas en el sistema.

RQF-010 - Bloqueo de Accesos No Autorizados:
Como administrador, quiero bloquear el acceso de usuarios no autorizados para garantizar que solo los roles correspondientes tengan acceso a funcionalidades críticas.

![image](https://github.com/user-attachments/assets/99c2b959-8814-4370-bd8b-8b46f731b393)
4. Auditoría y Registro de Movimientos

RQF-011 - Registro de Movimientos de Inventario:
Como auditor, quiero consultar los registros de entradas y salidas de productos en el inventario para verificar la exactitud de los movimientos y detectar posibles inconsistencias.

RQF-012 - Consultas por Filtros:
Como auditor, quiero poder filtrar los registros de auditoría por fecha, usuario y tipo de movimiento para facilitar la revisión de las transacciones.

RQF-013 - Historial de Acciones:
Como administrador, quiero mantener un historial de las acciones realizadas en el sistema, como la modificación del stock o la asignación de permisos, para garantizar una trazabilidad adecuada de las actividades.

RQF-014 - Bloqueo de Edición de Registros Pasados:
Como auditor, quiero evitar que se editen registros anteriores en el historial de inventario para mantener la integridad de los datos.
![image](https://github.com/user-attachments/assets/8e29162b-03ca-4129-a65b-66fb38fb4af2)
5. Búsqueda y Filtrado de Productos

RQF-015 - Búsqueda de Productos por Nombre:
Como usuario, quiero buscar productos en el inventario por nombre, código o categoría para encontrar rápidamente la información de un artículo específico.

RQF-016 - Búsqueda Avanzada de Productos:
Como usuario, quiero poder filtrar los productos por atributos adicionales (como precio o fecha de registro) para realizar búsquedas más precisas.

RQF-017 - Paginación de Resultados de Búsqueda:
Como usuario, quiero que los resultados de búsqueda de productos estén paginados para poder navegar eficientemente a través de grandes cantidades de productos.

![image](https://github.com/user-attachments/assets/121f7c8a-af65-4ce5-a091-3983d365c968)
6. Reportes y Generación de Informes

RQF-018 - Generación de Reportes de Inventario:
Como administrador, quiero generar reportes detallados de inventario (por ejemplo, por fecha, categoría o cantidad) para evaluar el estado del stock de manera precisa.

RQF-019 - Descarga de Reportes en Formatos Comunes:
Como administrador, quiero poder descargar los reportes generados en formatos como PDF o Excel para facilitar su análisis y distribución.

RQF-020 - Restricción de Acceso a Reportes:
Como administrador, quiero restringir el acceso a los reportes de inventario solo a los usuarios con permisos de administración para proteger la información sensible.
![image](https://github.com/user-attachments/assets/f8a67461-0918-43f8-8ba0-93a24c428f2e)
7. Devoluciones y Manejo de Productos Retornados

RQF-021 - Registro de Devoluciones de Productos:
Como encargado de almacén, quiero registrar las devoluciones de productos para mantener un control adecuado de los artículos retornados al inventario.

RQF-022 - Gestión de Productos Devueltos:
Como encargado de almacén, quiero determinar si los productos devueltos se reincorporan al inventario o se descartan, según su estado, para mantener el inventario actualizado y preciso.

RQF-023 - Historial de Devoluciones:
Como administrador, quiero consultar el historial de devoluciones para realizar un seguimiento de las devoluciones y la calidad de los productos.

![image](https://github.com/user-attachments/assets/3359a327-2d67-4181-b207-c73674e2b377)

8. Seguridad y Privacidad

RQF-024 - Seguridad en el Acceso al Sistema:
Como administrador, quiero asegurarme de que el acceso al sistema esté protegido mediante autenticación segura (nombre de usuario, contraseña, y, si es necesario, autenticación de dos factores) para garantizar la seguridad de los datos.

RQF-025 - Control de Acceso a Funcionalidades:
Como administrador, quiero gestionar los permisos de acceso a las distintas funcionalidades del sistema para controlar quién puede modificar, consultar o generar reportes de inventario.
![image](https://github.com/user-attachments/assets/b64d647c-8bc6-4841-845f-933dde612da8)

9. Integración con Otros Sistemas

RQF-026 - Integración con Sistema de Gestión de Proveedores:
Como administrador, quiero que el sistema de inventario se integre con la plataforma de gestión de proveedores para mantener un flujo eficiente de productos y actualizar el inventario de manera automática.

RQF-027 - Sincronización con Herramientas de Contabilidad:
Como administrador, quiero que los movimientos de inventario se sincronicen con el sistema de contabilidad para asegurar que las finanzas del almacén estén actualizadas y reflejen los cambios en el stock.
![image](https://github.com/user-attachments/assets/770b144b-f106-4f12-abae-858f84f95c4b)




