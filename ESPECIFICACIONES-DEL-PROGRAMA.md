# **REQUISITOS FUNCIONALES**
| **REQUISITO**                   | **NOMBRE**                                                                                                                                                 |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|RF001 | REGISTRO DE PRODUCTOS: El sistema debe permitir registrar productos ingresando los campos: nombre, código único, categoría, cantidad y precio.                                                                                   |
|RF002 | VALIDACIÓN DE CÓDIGO ÚNICO: El sistema debe validar que el código único no se repita, mostrando un mensaje de error si ya existe y una confirmación.                                                                               |
|RF003 | MENÚ DESPLEGABLE DE CATEGORÍA: El sistema debe presentar el campo "Categoría" como un menú desplegable con opciones predefinidas (ej.: "Materias Primas", "Productos Terminados", "Herramientas y Equipos", "Consumibles", "Repuestos", "Productos Perecederos", "Productos No Perecederos").                                                                                   |
|RF004 | REGISTRO AUTOMATICO DE FECHA Y USUARIO: Al registrar un producto, el sistema debe asignar automáticamente la fecha y el usuario que realiza el registro.                                                                                   |
|RF005 | ACTUALIZACIÓN DE STOCK: El sistema debe permitir modificar el stock de un producto (aumentar o disminuir la cantidad) y registrar la fecha y el usuario de la modificación.                                                                                   |
|RF006 | GENERACIÓN DE ALERTAS POR STOCK BAJO: El sistema debe generar notificaciones cuando el stock de un producto caiga por debajo de un umbral mínimo configurable, mostrando alertas en la interfaz y enviando correos electrónicos.                                                                                   |
|RF007 | REGISTRO DE USUARIOS: El sistema debe permitir a los usuarios potenciales registrarse ingresando datos obligatorios (nombre, correo electrónico y contraseña) y validando la unicidad del correo.                                                                                   |
|RF008 | VISUALIZACIÓN DE MOVIMIENTOS: El sistema debe permitir consultar los movimientos de inventario (entradas y salidas) filtrando por fecha, producto y tipo de operación, y mostrar detalles como cantidad, fecha y usuario responsable.                                                                                   |
|RF009 | BUSQUEDA Y FILTRADO DE PRODUCTOS: El sistema debe permitir buscar productos por nombre, código o categoría, mostrando resultados en tiempo real sin recargar la página y permitiendo filtrar por criterios adicionales.                                                                                   |
|RF010 | GENERACIÓN DE REPORTES DE INVENTARIO: El sistema debe generar reportes de productos en formatos PDF y Excel, incluyendo datos como nombre, cantidad, categoría y precio, y permitir filtrarlos por fecha, categoría y nivel de stock.                                                                                   |
|RF011 | REGISTRO DE DEVOLUCIONES DE PRODUCTOS: El sistema debe registrar devoluciones de productos ingresando producto, cantidad y motivo, indicando si el producto se reincorpora al stock o se descarta, y generando un historial de devoluciones con fecha y usuario responsable.                                                                                   |
|RF012 | CONTROL DE ACCESO POR ROLES: El sistema debe permitir asignar roles (por ejemplo, "Administrador" y "Empleado") y restringir las acciones según el rol asignado, registrando un log de acciones críticas.                                                                                   |
|RF013 | GESTION DE USUARIOS Y PERMISOS: El sistema debe permitir la creación, edición y eliminación de usuarios, así como la asignación y modificación de roles, garantizando que solo usuarios autorizados puedan gestionar estas operaciones.                                                                                   |
|RF014 | EDICIÓN DE PRODUCTOS: El sistema debe permitir editar productos existentes (modificar nombre, código, categoría, cantidad, precio, imagen), validando la no duplicación de código y mostrando un mensaje de confirmación tras la actualización mediante un botón "Actualizar Producto".                                                                                  |
|RF015 | ELIMINACIÓN DE PRODUCTOS: El sistema debe permitir la eliminación de productos, solicitando confirmación antes de proceder, bloqueando la eliminación si existen transacciones asociadas, y ofreciendo una opción de "deshacer" durante un tiempo limitado.                                                                                   |
|RF016 | GESTION DE TRANSFERENCIAS DE INVENTARIO: El sistema debe permitir registrar transferencias de productos entre almacenes, generando un historial con detalles (fecha, hora, producto, cantidad, almacén de origen y destino, usuario), validando que la cantidad transferida no exceda el stock disponible, y permitiendo la edición o cancelación de transferencias en caso de error.                                                                                   |
|RF017 | GENERACIÓN DE ORDENES DE COMPRAS AUTOMATICAS: El sistema debe generar automáticamente órdenes de compra cuando el stock de un producto alcance un nivel mínimo, permitiendo revisar y ajustar la orden antes de su envío, y registrando la acción en un historial.                                                                                   |

# **REQUISITOS NO FUNCIONALES**
| **REQUISITO**                   | **NOMBRE**                                                                                                                                                 |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|RFN001 | RENDIMIENTO EN BUSQUEDA: La búsqueda de productos y la generación de reportes deben completarse en menos de 2 segundos en condiciones normales de operación.Con esto se garantiza una respuesta ágil al usuario y eficiencia en las operaciones diarias.                                                                                   |
|RNF002 | RENDIMIENTO EN CARGAS DE LISTAS: La carga de listas (por ejemplo, proveedores con más de 500 registros) no debe superar los 3 segundos.                                                                               |
|RNF003 | OPERACIONES SIMULTANEAS: El sistema debe procesar operaciones concurrentes sin afectar significativamente la velocidad de respuesta.                                                                                   |
|RNF004 | SEGURIDAD EN LA AUTENTICACION: La autenticación de usuarios debe realizarse mediante conexiones seguras (HTTPS) y el almacenamiento de contraseñas debe utilizar cifrado adecuado.                                                                                  |
|RNF005 | DISPONIBILIDAD: El sistema debe estar operativo al menos el 99.5% del tiempo, incluso durante picos de alta demanda.                                                                                   |
|RNF006 | CAPACIDAD DE USUARIOS CONCURRENTES: El sistema debe soportar al menos 50 usuarios simultáneos sin degradar el rendimiento.                                                                                   |
|RNF007 | RECUPERACION ANTE FALLOS: En caso de fallo, la recuperación del sistema no debe tardar más de 5 minutos.                                                                                   |
|RNF008 | USABILIDAD: La interfaz debe ser intuitiva, permitiendo a un usuario nuevo registrar un producto en menos de 3 minutos y realizar búsquedas y actualizaciones sin dificultades.                                                                                   |
|RNF009 | ACTUALIZACIÓN EN TIEMPO REAL: La vista del inventario debe actualizarse en tiempo real tras cada operación (registro, actualización, eliminación, transferencia).                                                                                   |
|RNF010 | INTEGRIDAD DE DATOS: Todas las validaciones deben asegurar que los datos ingresados sean consistentes, sin permitir duplicados o valores erróneos (por ejemplo, cantidades negativas o precios ≤ 0).                                                                                   |
|RNF011 | MINIMIZACIÓN DE COSTES OPERATIVOS: El uso de recursos de infraestructura (servidores, bases de datos) debe optimizarse para no exceder el presupuesto asignado, garantizando un equilibrio entre rendimiento y costo.                                                                                  |
|RNF012 | ESCALABILIDAD: El sistema debe ser escalable, soportando un crecimiento del 30% en la cantidad de productos y transacciones sin afectar el rendimiento.                                                                                   |
|RF013 | MANTENIBILIDAD: El código y la arquitectura deben estar documentados y seguir estándares de calidad, permitiendo actualizaciones sin interrumpir el servicio.                                                                                   |
|RF014 | INTERFAZ RESPONSIVA: El sistema debe permitir editar productos existentes (modificar nombre, código, categoría, cantidad, precio, imagen), validando la no duplicación de código y mostrando un mensaje de confirmación tras la actualización mediante un botón "Actualizar Producto".                                                                                  |
|RNF015 | INTEGRACIÓN EXTERNA: Las integraciones con sistemas externos, como proveedores de información o servicios logísticos, deben realizarse de forma confiable, utilizando protocolos seguros y garantizando tiempos de respuesta adecuados para que el flujo de información y operaciones en el inventario no se vea afectado.                                                                                  |
|RNF016 | GENERACIÓN DE REPORTE DE PRODUCTOS: La creación y descarga de reportes (PDF/Excel) debe realizarse sin afectar el rendimiento general del sistema.                                                                                   |
|RNF017 | EXPERIENCIA DE USUARIO: Deben mostrarse mensajes claros y retroalimentación visual inmediata, manteniendo una navegación fluida y comprensible.                                                                                  |
# **ESCENARIOS DE CALIDAD**
**ESCENARIO 1: RENDIMIENTO EN BÚSQUEDA**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuario que realiza una búsqueda de productos (por nombre, código o categoría).                                                                                  |
|ESTIMULO| Se inicia una búsqueda de productos con datos cargados en la base (ej. 10,000 registros).                                                                                 |
|ARTEFACTO| Módulo de búsqueda en el frontend y la API de consulta al backend.                                                                                 |
|AMBIENTE| Entorno de producción con carga normal de usuarios.                                                                                  |
|RESPUESTA| El sistema retorna los resultados de la búsqueda en menos de 2 segundos.                                                                                  |
|MEDIDA DE RESPUESTA| Tiempo de respuesta < 2 segundos en condiciones normales.                                                                                |                                                                         |
**ESCENARIO 2: CARGA DE LISTAS**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuario que solicita la lista completa de proveedores o productos masivos.                                                                                  |
|ESTIMULO| Se consulta una tabla con más de 500 registros en la base de datos.                                                                                 |
|ARTEFACTO| Módulo de “Lista de Proveedores” o “Lista de Productos” en el frontend y API de backend.                                                                                 |
|AMBIENTE| Entorno de producción con un número medio de usuarios concurrentes.                                                                                  |
|RESPUESTA| La lista se muestra al usuario en un tiempo máximo de 3 segundos.                                                                                  |
|MEDIDA DE RESPUESTA| Tiempo de carga < 3 segundos.                                                                                |                                                                         |

**ESCENARIO 3: OPERACIONES SIMULTANEAS**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Múltiples usuarios (hasta 50) realizando operaciones (registro, edición, consultas) al mismo tiempo.                                                                                  |
|ESTIMULO| Se producen varias transacciones simultáneas en la base de datos (por ejemplo, actualizaciones de stock).                                                                                 |
|ARTEFACTO| Módulo de concurrencia (ORM, transacciones) y capa de negocio.                                                                                 |
|AMBIENTE| Producción con carga pico.                                                                                  |
|RESPUESTA| El sistema procesa las operaciones sin bloqueos prolongados ni errores de concurrencia.                                                                                  |
|MEDIDA DE RESPUESTA| Latencia promedio se mantiene estable y sin conflictos en la base de datos.                                                                                |                                                                         |

**ESCENARIO 4: SEGURIDAD EN LA AUTENTICACIÓN**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuario que ingresa credenciales en el formulario de inicio de sesión.                                                                                  |
|ESTIMULO| Solicitud de autenticación para acceder a las funcionalidades del sistema.                                                                                 |
|ARTEFACTO| Módulo de autenticación (sesiones cifradas, validación de credenciales).                                                                                 |
|AMBIENTE| Producción, con conexión HTTPS y usuarios legítimos.                                                                                  |
|RESPUESTA| El sistema valida credenciales y otorga acceso seguro en menos de 2 segundos, bloqueando intentos no válidos.                                                                               |
|MEDIDA DE RESPUESTA| Tasa de errores de autenticación mínima y tiempo de respuesta < 2 segundos.                                                                                |       

**ESCENARIO 5: DISPONIBILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuarios que acceden al sistema en horarios críticos (ej. horario laboral).                                                                                  |
|ESTIMULO| Solicitudes normales de registro, consulta y actualizaciones durante todo el día.                                                                                 |
|ARTEFACTO| Infraestructura de servidores (app y base de datos).                                                                                 |
|AMBIENTE| Producción con carga promedio o alta.                                                                                 |
|RESPUESTA| El sistema se mantiene disponible sin interrupciones.                                                                               |
|MEDIDA DE RESPUESTA| Disponibilidad ≥ 99.5% en el período de monitoreo.                                                                                |                                                                       |

**ESCENARIO 6: CAPACIDAD DE USUARIOS CONCURRENTES**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Hasta 50 usuarios accediendo simultáneamente a funciones de registro, actualización y reportes.                                                                                 |
|ESTIMULO| Carga concurrente en el backend y la base de datos.                                                                                 |
|ARTEFACTO| Servidor de aplicaciones y capa de datos (PostgreSQL).                                                                                 |
|AMBIENTE| Entorno de producción en picos de uso.                                                                                |
|RESPUESTA| El sistema responde sin colapsar ni degradar excesivamente los tiempos de respuesta.                                                                               |
|MEDIDA DE RESPUESTA| Errores de timeout = 0 y tiempos de respuesta dentro de lo aceptable (< 3 segundos en promedio).                                                                                |                                                                       |

**ESCENARIO 7: RECUPERACIÓN ANTE FALLOS**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Un fallo de hardware o software que provoca la caída de la aplicación.                                                                                  |
|ESTIMULO| Interrupción inesperada del servidor principal.                                                                                 |
|ARTEFACTO| Infraestructura de alta disponibilidad (backups, scripts de recuperación).                                                                                 |
|AMBIENTE| Producción con respaldo y planes de contingencia.                                                                                 |
|RESPUESTA| El sistema se restablece y vuelve a estar operativo en menos de 5 minutos.                                                                               |
|MEDIDA DE RESPUESTA| Tiempo de recuperación < 5 minutos.                                                                               |                                                                       |

**ESCENARIO 8: USABILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuario sin conocimientos técnicos que intenta registrar un producto por primera vez.                                                                                 |
|ESTIMULO| Accede al formulario de registro de productos.                                                                                 |
|ARTEFACTO| Interfaz de usuario (frontend React).                                                                                 |
|AMBIENTE| Producción o entorno de pruebas con datos reales.                                                                                 |
|RESPUESTA| El usuario completa el registro en menos de 3 minutos sin ayuda externa.                                                                               |
|MEDIDA DE RESPUESTA| Tiempo promedio de registro < 3 minutos y < 2 interacciones de ayuda.                                                                                |                                                                       | 

**ESCENARIO 9: ACTUALIZACIÓN EN TIEMPO REAL**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Empleado que actualiza el stock de un producto (por ejemplo, entrada de 20 unidades).                                                                                  |
|ESTIMULO| Se realiza la actualización en el formulario correspondiente.                                                                                 |
|ARTEFACTO| Módulo de actualización de stock y capa de visualización en React.                                                                                 |
|AMBIENTE| Producción con varios usuarios conectados simultáneamente.                                                                                |
|RESPUESTA| El stock se refleja al instante en la lista de productos y en la vista de movimientos.                                                                              |
|MEDIDA DE RESPUESTA| Latencia de actualización < 1 segundo para reflejar el cambio.                                                                                |                                                                       |

**ESCENARIO 10: INTEGRIDAD DE DATOS**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuario que intenta ingresar una cantidad negativa o un precio nulo.                                                                                  |
|ESTIMULO| El formulario de registro/edición recibe valores no válidos.                                                                                 |
|ARTEFACTO| Validaciones en la capa de negocio y en la base de datos.                                                                                 |
|AMBIENTE| Producción con validaciones activas.                                                                                |
|RESPUESTA| El sistema rechaza la entrada y muestra un mensaje de error descriptivo, evitando la inconsistencia.                                                                               |
|MEDIDA DE RESPUESTA| Tasa de datos inválidos guardados = 0.                                                                               |                                                                       |

**ESCENARIO 11: MINIMIZACIÓN DE COSTES OPERATIVOS**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Carga de usuarios y operaciones en horas pico, bajo un presupuesto de infraestructura limitado.                                                                                  |
|ESTIMULO| Varias operaciones simultáneas (registro de productos, consultas, reportes) que incrementan el uso de CPU y RAM.                                                                                 |
|ARTEFACTO| Servidores de aplicación, base de datos y servicios de alojamiento.                                                                                 |
|AMBIENTE| Producción, con monitorización de costos en la nube o servidores locales.                                                                                |
|RESPUESTA| El sistema mantiene un uso de recursos estable sin incurrir en costos excesivos.                                                                               |
|MEDIDA DE RESPUESTA| El gasto en infraestructura no supera el presupuesto asignado y el uso de CPU/RAM se mantiene por debajo de umbrales críticos.                                                                               |                                                                       |

**ESCENARIO 12: DISPONIBILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Crecimiento de la base de productos y transacciones (30% más).                                                                                  |
|ESTIMULO| El formulario de registro/edición recibe valores no válidos.                                                                                 |
|ARTEFACTO| Arquitectura modular y base de datos PostgreSQL.                                                                                 |
|AMBIENTE| Producción o entorno de pruebas con alta carga simulada.                                                                                |
|RESPUESTA| El sistema sigue funcionando sin degradación significativa en los tiempos de respuesta.                                                                               |
|MEDIDA DE RESPUESTA| Tiempo de respuesta < 3 segundos, CPU y memoria dentro de parámetros normales.                                                                               |                                                                       |

**ESCENARIO 13: MANTENIBILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Equipo de desarrollo que introduce una nueva funcionalidad (ej. módulo de promociones).                                                                                  |
|ESTIMULO| Se implementan cambios en el código y se despliegan en producción.                                                                                |
|ARTEFACTO| Estructura del proyecto (backend Django, frontend React) y documentación técnica.                                                                                 |
|AMBIENTE| Entorno de staging y luego producción con usuarios activos.                                                                                |
|RESPUESTA| Los cambios se realizan y despliegan con interrupciones mínimas, gracias a la arquitectura modular.                                                                               |
|MEDIDA DE RESPUESTA| Tiempo de inactividad < 5 minutos y baja tasa de errores post-despliegue.                                                                               |                                                                       |

**ESCENARIO 14: INTERFAZ RESPONSIVA**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuarios que acceden desde distintos dispositivos (PC, tablet, móvil).                                                                                  |
|ESTIMULO| Cambio de resolución y tamaño de pantalla.                                                                                |
|ARTEFACTO| Interfaz en React con diseño responsivo.                                                                                 |
|AMBIENTE| Producción o pruebas con variedad de dispositivos.                                                                                |
|RESPUESTA| La interfaz se adapta sin pérdida de funcionalidad ni de legibilidad.                                                                               |
|MEDIDA DE RESPUESTA| Pruebas de usabilidad confirman visualización óptima en resoluciones clave (desktop, tablet, móvil).                                                                              |                                                                       |

**ESCENARIO 15: INTEGRACIÓN EXTERNA**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Servicios externos (proveedores de información, sistemas logísticos) que consultan o envían datos al sistema.                                                                                  |
|ESTIMULO| Se realizan llamadas a la API REST para intercambiar información de inventario.                                                                                 |
|ARTEFACTO| API RESTful desarrollada en Django, endpoints de integración.                                                                                 |
|AMBIENTE| Entorno de producción con conexión a servicios externos mediante protocolos seguros (HTTPS).                                                                               |
|RESPUESTA| Las integraciones se llevan a cabo sin errores, con tiempos de respuesta aceptables (< 3 seg).                                                                               |
|MEDIDA DE RESPUESTA| Tasa de fallos en integraciones = 0, latencia promedio < 3 segundos.                                                                               |         

**ESCENARIO 16: GENERACIÓN DE REPORTES**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Administrador que solicita un reporte de inventario en PDF/Excel.                                                                                  |
|ESTIMULO| Se ejecuta la generación de reportes con datos masivos (miles de productos).                                                                                 |
|ARTEFACTO| Módulo de reportes en backend, biblioteca de generación (por ejemplo, PDFKit o similar).                                                                                 |
|AMBIENTE| Producción con datos reales y alto volumen de productos.                                                                               |
|RESPUESTA| El reporte se crea y se descarga en pocos segundos sin bloquear al resto de usuarios.                                                                               |
|MEDIDA DE RESPUESTA| Tiempo de generación < 5 segundos, CPU < 70% de uso durante la operación.                                                                               |           

**ESCENARIO 17: EXPERIENCIA DE USUARIO **

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Empleado o administrador que realiza múltiples operaciones (búsqueda, registro, edición).                                                                                  |
|ESTIMULO| Interacción continua con la interfaz (formularios, menús, notificaciones).                                                                                 |
|ARTEFACTO| Interfaz React, componentes de UI, feedback visual (mensajes, alertas).                                                                                 |
|AMBIENTE| Producción con usuarios con distintos niveles de experiencia.                                                                              |
|RESPUESTA| El usuario recibe mensajes claros, retroalimentación inmediata y navegación intuitiva sin atascos.                                                                              |
|MEDIDA DE RESPUESTA| Tasa de satisfacción alta en encuestas o feedback, y mínimos reportes de confusión o errores de uso.                                                                               |                                                                       |