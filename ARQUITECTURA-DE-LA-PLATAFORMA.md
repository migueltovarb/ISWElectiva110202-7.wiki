## 1. OBJETIVOS DE NEGOCIO
| **OBJETIVO**                    | **NOMBRE**         
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[OBJN001](https://github.com/migueltovarb/ISWElectiva110202-7/issues/19) | OPTIMIZAR Y AUTOMIZAR LOS PROCESOS DE CONTROL DE INVENTARIO EN EL ALMACÉN                                                                                  |
|[OBJN002](https://github.com/migueltovarb/ISWElectiva110202-7/issues/20) | OPTIMIZACIÓN DE LA INVERSIÓN INICIAL Y DE MANTENIMIENTO                                                                                |
|[OBJN003](https://github.com/migueltovarb/ISWElectiva110202-7/issues/21) | REDUCCIÓN DE PÉRDIDAS Y ERRORES OPERATIVOS                                                                               |
|[OBJN004](https://github.com/migueltovarb/ISWElectiva110202-7/issues/22) | EFICIENCIA EN EL USO DE RECURSOS                                                                              |
|[OBJN005](https://github.com/migueltovarb/ISWElectiva110202-7/issues/23) | ESCALABILIDAD SIN INCREMENTO EXCESIVO DE COSTOS                                                                               |
|[OBJN006](https://github.com/migueltovarb/ISWElectiva110202-7/issues/24) | MEJORA EN LA TOMA DE DECISIONES FINANCIERAS                                                                        |

---

## 2. Restricciones

### 2.1 Restricciones de Negocio

| **RESTRICCION**                    | **NOMBRE**         
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[RESNEG001](https://github.com/migueltovarb/ISWElectiva110202-7/issues/25) | OPTIMIZAR Y AUTOMIZAR LOS PROCESOS DE CONTROL DE INVENTARIO EN EL ALMACÉN                                                                                  |
|[RESNEG002](https://github.com/migueltovarb/ISWElectiva110202-7/issues/26) | OPTIMIZAR Y AUTOMIZAR LOS PROCESOS DE CONTROL DE INVENTARIO EN EL ALMACÉN                                                                                  |
|[RESNEG003](https://github.com/migueltovarb/ISWElectiva110202-7/issues/27) | OPTIMIZAR Y AUTOMIZAR LOS PROCESOS DE CONTROL DE INVENTARIO EN EL ALMACÉN                                                                                  |
|[RESNEG004](https://github.com/migueltovarb/ISWElectiva110202-7/issues/28) | OPTIMIZAR Y AUTOMIZAR LOS PROCESOS DE CONTROL DE INVENTARIO EN EL ALMACÉN                                                                                  |
|[RESNEG005](https://github.com/migueltovarb/ISWElectiva110202-7/issues/29) | OPTIMIZAR Y AUTOMIZAR LOS PROCESOS DE CONTROL DE INVENTARIO EN EL ALMACÉN                                                                                  |




### 2.2 Restricciones de Usuario
- Facilidad de Uso: La interfaz debe ser intuitiva y permitir que un usuario sin formación técnica realice tareas básicas (registro de productos, actualización de stock, etc.) en pocos pasos.
- Acceso Multiplataforma: El sistema debe poder utilizarse en navegadores modernos (Chrome, Firefox, Edge) y dispositivos móviles, sin necesidad de instalar software adicional.
- Roles y Permisos Claros: Cada usuario debe operar dentro de su rol (administrador, empleado, auditor), evitando acciones no autorizadas y manteniendo la coherencia con las historias de usuario relacionadas con gestión de permisos.
- Retroalimentación Inmediata: Operaciones como registro de productos o notificaciones de stock bajo deben reflejarse de forma clara en la interfaz, reduciendo la curva de aprendizaje.

### 2.3 Restricciones de Calidad
- Rendimiento en Operaciones Clave: Las búsquedas de productos y la generación de reportes deben completarse en menos de 3 segundos en condiciones normales, garantizando la eficiencia operativa descrita en las historias de usuario.
- Actualización en Tiempo Real: Cambios en el inventario (entradas, salidas, devoluciones) deben verse reflejados al instante para mantener la integridad de la información y cumplir con los requisitos de notificación de stock bajo.
- Seguridad de la Información: Se implementarán prácticas de cifrado de contraseñas, protección contra inyección SQL y manejo seguro de sesiones, en consonancia con las exigencias de confidencialidad y los roles definidos.
- Mantenibilidad: El diseño y la arquitectura deben permitir la incorporación de nuevas funcionalidades (por ejemplo, integración con otros sistemas de almacén) sin interrupciones prolongadas del servicio.
- Soporte de Crecimiento en Inventario: El sistema debe tolerar un aumento sustancial en el número de productos y movimientos (por ejemplo, 30% adicional) sin degradar la experiencia de uso ni el tiempo de respuesta.

## 2.4 Restricciones Tecnológicas

En el desarrollo del sistema nuestra plataforma se sujetará a las siguientes condiciones tecnológicas, alineadas con la plataforma de gestión de inventario:

### 2.4.1 Infraestructura
- Servidores: El sistema debe ser compatible con servidores Linux (Ubuntu) y Windows Server.
- Base de Datos: Se utilizará una base de datos relacional (PostgreSQL) para garantizar la integridad y un rendimiento óptimo en la gestión de inventarios.
- Almacenamiento en la Nube: De ser requerido, la aplicación podrá migrar a un entorno en la nube (AWS, Azure o Google Cloud) para facilitar la escalabilidad y la alta disponibilidad.

### 2.4.2 Tecnologías de Desarrollo
- Backend: Se implementará en Python 3.x usando el framework Django, aprovechando su robustez, escalabilidad y las prácticas de seguridad incorporadas.
- Frontend: Se utilizará React para construir una interfaz de usuario dinámica, responsiva y fácil de mantener.
- API REST: Se expondrá una API RESTful que permita la integración con otros sistemas (ERP, contabilidad, etc.) y facilite la comunicación con el frontend.

### 2.4.2 Seguridad
- Autenticación: Se implementará un sistema seguro de autenticación (por ejemplo, basado en tokens o sesiones cifradas) para salvaguardar el acceso.
- Cifrado de Datos Sensibles: Toda la información crítica (contraseñas, datos de usuarios) se cifrará tanto en tránsito (HTTPS) como en reposo (AES-256).
- Protección contra Inyección SQL: Django ORM y las mejores prácticas de validación se emplearán para prevenir inyección de código.
- Gestión de Sesiones Seguras: Se utilizarán mecanismos para invalidar sesiones de forma segura y protegerse de ataques de sesión.

### 2.4.3 Gestión de Concurrencia
- Transacciones: El ORM de Django manejará las transacciones para asegurar que múltiples usuarios puedan operar simultáneamente sin generar conflictos en la base de datos.
- Bloqueos y Consistencia: Cuando se realicen operaciones críticas (como actualización de stock), se garantizará la consistencia de los datos.

### 2.4.4 Compatibilidad y Rendimiento en la Interfaz
- Navegadores Modernos: La aplicación React será compatible con Chrome, Firefox y Edge en sus versiones más recientes.
- Tiempos de Respuesta: Las búsquedas de inventario deberán completarse en menos de 2 segundos para mantener la eficiencia operativa.
- Diseño Responsivo: La interfaz se adaptará a distintos tamaños de pantalla (desktop, tablet, móvil) sin sacrificar usabilidad.



