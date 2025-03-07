1. Eficiencia de Desempeño

RQNF-001 - Velocidad de Búsqueda de Productos: Las búsquedas de productos deben completarse en menos de 2 segundos bajo condiciones normales de operación para garantizar una experiencia fluida y eficiente.

RQNF-002 - Carga de Listas de Proveedores: La carga de listas con más de 500 registros de proveedores no debe tardar más de 3 segundos, garantizando rapidez y eficacia en la visualización de información.

RQNF-003 - Procesamiento de Operaciones Simultáneas: El sistema debe ser capaz de procesar múltiples operaciones de manera simultánea (como cambios de stock, movimientos de productos) sin afectar la velocidad de respuesta.
![image](https://github.com/user-attachments/assets/bb880f0c-c44d-4d7a-bfde-25790695f866)


2. Escalabilidad

RQNF-004 - Integración con Módulos Adicionales: El sistema debe permitir la integración de nuevos módulos, como facturación, predicción de demanda, entre otros, sin afectar el rendimiento global del sistema.

RQNF-005 - Capacidad para Crecimiento del Inventario: El sistema debe ser capaz de gestionar un crecimiento del 30% en la cantidad de productos registrados, asegurando que el rendimiento no se vea afectado por el aumento de datos o usuarios.
![image](https://github.com/user-attachments/assets/fca6abc5-2ac4-43af-afb8-698b9f275c62)


3. Fiabilidad

RQNF-006 - Disponibilidad del Sistema: El sistema debe estar operativo al menos el 99.5% del tiempo, incluso en condiciones de alta demanda, para garantizar su disponibilidad en todo momento.

RQNF-007 - Soporte para Usuarios Simultáneos: Debe soportar al menos 50 usuarios simultáneos (empleados, administradores, etc.) sin que el rendimiento se vea comprometido ni se generen errores.

RQNF-008 - Recuperación ante Fallos: En caso de fallo del sistema o caída, la recuperación debe ser automática y no superar los 5 minutos, sin pérdida de datos ni de operaciones.


4. Mantenibilidad

RQNF-009 - Actualizaciones del Sistema: Las actualizaciones del sistema deben poder implementarse sin causar interrupciones en el servicio, garantizando la continuidad de las operaciones de gestión de inventario.

RQNF-010 - Documentación del Sistema: El código debe estar completamente documentado, facilitando futuras modificaciones, escalabilidad o mantenimiento sin dificultad, para asegurar una rápida adaptación del sistema.
![image](https://github.com/user-attachments/assets/e12f04c8-5b79-49a4-a6cb-3af947e5c734)

5. Seguridad

RQNF-011 - Control de Permisos para Modificación de Registros Críticos: Solo los usuarios con permisos adecuados (como administradores) deben tener la capacidad de modificar o eliminar registros críticos (como productos, precios, stock).

RQNF-012 - Autenticación Segura de Usuarios: Se debe implementar un sistema de autenticación de usuarios mediante credenciales cifradas para garantizar el acceso seguro a la plataforma.

RQNF-013 - Registro de Intentos de Acceso No Autorizados: Todos los intentos de acceso no autorizados deben ser registrados y notificados en tiempo real 
a los administradores, para actuar rápidamente ante posibles intentos de acceso indebido.
![image](https://github.com/user-attachments/assets/ad46e2cd-51ca-45cb-a19b-142bbab32881)


6. Usabilidad

RQNF-014 - Facilidad de Registro de Productos: Un usuario nuevo debe ser capaz de registrar un producto en menos de 3 minutos sin necesidad de asistencia externa, mediante un proceso simple e intuitivo.

RQNF-015 - Alertas de Productos Próximos a Vencer: Las alertas sobre productos próximos a vencer deben mostrarse automáticamente en la interfaz del usuario, para facilitar la gestión de stock de manera proactiva.

RQNF-016 - Mensajes Claros en Errores o Restricciones: El sistema debe proporcionar mensajes de error claros y descriptivos en caso de restricciones, como productos fuera de stock o entrada de datos incorrectos, facilitando la corrección inmediata.
![image](https://github.com/user-attachments/assets/52d02945-4eec-4e66-abc7-124b2b06b43f)


7. Auditoría y Registro de Eventos

RQNF-017 - Registro de Eventos Críticos: Todos los eventos críticos relacionados con el inventario (entradas, salidas, cambios de stock, eliminaciones) deben ser registrados en un log de auditoría detallado, con información sobre el usuario, fecha y tipo de acción realizada.

RQNF-018 - Retención de Registros de Auditoría: Los registros de auditoría deben ser almacenados durante al menos 6 meses, permitiendo su consulta en caso de una futura revisión o auditoría, garantizando la trazabilidad.
![image](https://github.com/user-attachments/assets/4343031a-3ee2-4dd7-bef5-d9a3d79afe29)
