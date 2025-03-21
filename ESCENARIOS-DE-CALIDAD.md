# **ESCENARIOS DE CALIDAD**
**ESCENARIO 1: RENDIMIENTO EN BÚSQUEDA** - **HU006**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuario que realiza una búsqueda de productos (por nombre, código o categoría).                                                                                 |
|ESTIMULO| Se inicia una búsqueda de productos con datos cargados en la base (ej. 10,000 registros).                                                                                 |
|ARTEFACTO| Módulo de búsqueda en el frontend y la API de consulta al backend.|
|AMBIENTE| Entorno de producción en condiciones normales.                                                                                 |
|RESPUESTA| Los resultados se muestran en menos de 2 segundos.                                                                                  |
|MEDIDA DE RESPUESTA| Tiempo de respuesta < 2 segundos.                                                                                |                                                                         |

**ESCENARIO 2: CARGA DE LISTAS** - **HU006 & HU007**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuario que solicita la lista completa de proveedores o productos masivos.                                                                                  |
|ESTIMULO| Se consulta una tabla con más de 500 registros en la base de datos.                                                                                |
|ARTEFACTO| Módulo de “Lista de Proveedores” o “Lista de Productos” en el frontend y API de backend.                                                                                 |
|AMBIENTE| Entorno de producción con un número medio de usuarios concurrentes.                                                                                  |
|RESPUESTA| La lista se muestra al usuario en un tiempo máximo de 3 segundos.                                                                                  |
|MEDIDA DE RESPUESTA| Tiempo de carga < 3 segundos.                                                                                |                                                                         |

**ESCENARIO 3: OPERACIONES SIMULTANEAS** - **HU002 && HU003*

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Múltiples usuarios (hasta 50) realizando operaciones (registro, edición, consultas) al mismo tiempo.                                                                                  |
|ESTIMULO| Se producen varias transacciones simultáneas en la base de datos (por ejemplo, actualizaciones de stock).                                                                                |
|ARTEFACTO| Módulo de concurrencia (ORM, transacciones) y capa de negocio.                                                                                 |
|AMBIENTE| Producción con carga pico.                                                                                  |
|RESPUESTA| El sistema procesa las operaciones sin bloqueos prolongados ni errores de concurrencia.                                                                                  |
|MEDIDA DE RESPUESTA| Latencia promedio se mantiene estable y sin conflictos en la base de datos.                                                                                |                                                                         |

**ESCENARIO 5: DISPONIBILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuarios que operan en horarios pico.                                                                                  |
|ESTIMULO| Se realizan operaciones simultáneas de registro, actualización y consulta de productos.                                                                                |
|ARTEFACTO| Servidores y base de datos del sistema.                                                                                 |
|AMBIENTE| Entorno de producción con carga normal a alta.                                                                                  |
|RESPUESTA| El sistema se mantiene operativo durante el pico de carga.                                                                                  |
|MEDIDA DE RESPUESTA| Disponibilidad continua en condiciones de alto tráfico.                                                                                |                                                                         |





**ESCENARIO 2: DISPONIBILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuarios que operan en horarios pico.                                                                                  |
|ESTIMULO| Se realizan operaciones simultáneas de registro, actualización y consulta de productos.                                                                                |
|ARTEFACTO| Servidores y base de datos del sistema.                                                                                 |
|AMBIENTE| Entorno de producción con carga normal a alta.                                                                                  |
|RESPUESTA| El sistema permanece operativo al menos el 99.5% del tiempo.                                                                                  |
|MEDIDA DE RESPUESTA| Uptime ≥ 99.5%.                                                                                |                                                                         |
**ESCENARIO 2: DISPONIBILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuarios que operan en horarios pico.                                                                                  |
|ESTIMULO| Se realizan operaciones simultáneas de registro, actualización y consulta de productos.                                                                                |
|ARTEFACTO| Servidores y base de datos del sistema.                                                                                 |
|AMBIENTE| Entorno de producción con carga normal a alta.                                                                                  |
|RESPUESTA| El sistema permanece operativo al menos el 99.5% del tiempo.                                                                                  |
|MEDIDA DE RESPUESTA| Uptime ≥ 99.5%.                                                                                |                                                                         |
**ESCENARIO 2: DISPONIBILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuarios que operan en horarios pico.                                                                                  |
|ESTIMULO| Se realizan operaciones simultáneas de registro, actualización y consulta de productos.                                                                                |
|ARTEFACTO| Servidores y base de datos del sistema.                                                                                 |
|AMBIENTE| Entorno de producción con carga normal a alta.                                                                                  |
|RESPUESTA| El sistema permanece operativo al menos el 99.5% del tiempo.                                                                                  |
|MEDIDA DE RESPUESTA| Uptime ≥ 99.5%.                                                                                |                                                                         |
**ESCENARIO 2: DISPONIBILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuarios que operan en horarios pico.                                                                                  |
|ESTIMULO| Se realizan operaciones simultáneas de registro, actualización y consulta de productos.                                                                                |
|ARTEFACTO| Servidores y base de datos del sistema.                                                                                 |
|AMBIENTE| Entorno de producción con carga normal a alta.                                                                                  |
|RESPUESTA| El sistema permanece operativo al menos el 99.5% del tiempo.                                                                                  |
|MEDIDA DE RESPUESTA| Uptime ≥ 99.5%.                                                                                |                                                                         |

**ESCENARIO 3: SEGURIDAD Y AUTENTICACION**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuario que intenta iniciar sesión.                                                                                  |
|ESTIMULO| Se envían credenciales a través de una conexión segura.                                                                                 |
|ARTEFACTO| Módulo de autenticación y gestión de sesiones.                                                                                |
|AMBIENTE| Entorno de producción con HTTPS activado.                                                                                  |
|RESPUESTA| El sistema valida las credenciales de forma segura y concede acceso en menos de 2 segundos; en caso de error, muestra un mensaje adecuado.                                                                                 |
|MEDIDA DE RESPUESTA| Tiempo de autenticación < 2 segundos y sin incidentes de seguridad.                                                                                |                                                                         |

**ESCENARIO 4: USABILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Usuario nuevo sin experiencia técnica.                                                                                  |
|ESTIMULO| Intenta registrar un producto mediante el formulario de la plataforma.                                                                                |
|ARTEFACTO| Interfaz de usuario (desarrollada en React).                                                                                 |
|AMBIENTE| Producción, con conexión HTTPS y usuarios legítimos.                                                                                  |
|RESPUESTA| El usuario completa el registro en menos de 3 minutos, recibiendo mensajes claros en caso de error.                                                                               |
|MEDIDA DE RESPUESTA| Tiempo promedio de registro < 3 minutos y alta satisfacción del usuario.                                                                               |       

**ESCENARIO 5: MANTENIBILIDAD Y ESCALABILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Aumento del 30% en la cantidad de productos y transacciones.                                                                                  |
|ESTIMULO| Se simula un incremento en la carga de datos en el sistema.                                                                                 |
|ARTEFACTO| Arquitectura modular y base de datos PostgreSQL.                                                                                |
|AMBIENTE| Entorno de pruebas con alta carga simulada.                                                                                 |
|RESPUESTA| El sistema responde sin degradar significativamente los tiempos de respuesta y el uso de recursos se mantiene dentro de los límites aceptables.                                                                               |
|MEDIDA DE RESPUESTA| Tiempo de respuesta y uso de CPU/memoria dentro de los parámetros definidos, sin interrupciones o caídas notables.                                                                               | 
**ESCENARIO 5: MANTENIBILIDAD Y ESCALABILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Aumento del 30% en la cantidad de productos y transacciones.                                                                                  |
|ESTIMULO| Se simula un incremento en la carga de datos en el sistema.                                                                                 |
|ARTEFACTO| Arquitectura modular y base de datos PostgreSQL.                                                                                |
|AMBIENTE| Entorno de pruebas con alta carga simulada.                                                                                 |
|RESPUESTA| El sistema responde sin degradar significativamente los tiempos de respuesta y el uso de recursos se mantiene dentro de los límites aceptables.                                                                               |
|MEDIDA DE RESPUESTA| Tiempo de respuesta y uso de CPU/memoria dentro de los parámetros definidos, sin interrupciones o caídas notables.                                                                               | 
**ESCENARIO 5: MANTENIBILIDAD Y ESCALABILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Aumento del 30% en la cantidad de productos y transacciones.                                                                                  |
|ESTIMULO| Se simula un incremento en la carga de datos en el sistema.                                                                                 |
|ARTEFACTO| Arquitectura modular y base de datos PostgreSQL.                                                                                |
|AMBIENTE| Entorno de pruebas con alta carga simulada.                                                                                 |
|RESPUESTA| El sistema responde sin degradar significativamente los tiempos de respuesta y el uso de recursos se mantiene dentro de los límites aceptables.                                                                               |
|MEDIDA DE RESPUESTA| Tiempo de respuesta y uso de CPU/memoria dentro de los parámetros definidos, sin interrupciones o caídas notables.                                                                               | 
**ESCENARIO 5: MANTENIBILIDAD Y ESCALABILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Aumento del 30% en la cantidad de productos y transacciones.                                                                                  |
|ESTIMULO| Se simula un incremento en la carga de datos en el sistema.                                                                                 |
|ARTEFACTO| Arquitectura modular y base de datos PostgreSQL.                                                                                |
|AMBIENTE| Entorno de pruebas con alta carga simulada.                                                                                 |
|RESPUESTA| El sistema responde sin degradar significativamente los tiempos de respuesta y el uso de recursos se mantiene dentro de los límites aceptables.                                                                               |
|MEDIDA DE RESPUESTA| Tiempo de respuesta y uso de CPU/memoria dentro de los parámetros definidos, sin interrupciones o caídas notables.                                                                               | 
**ESCENARIO 5: MANTENIBILIDAD Y ESCALABILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Aumento del 30% en la cantidad de productos y transacciones.                                                                                  |
|ESTIMULO| Se simula un incremento en la carga de datos en el sistema.                                                                                 |
|ARTEFACTO| Arquitectura modular y base de datos PostgreSQL.                                                                                |
|AMBIENTE| Entorno de pruebas con alta carga simulada.                                                                                 |
|RESPUESTA| El sistema responde sin degradar significativamente los tiempos de respuesta y el uso de recursos se mantiene dentro de los límites aceptables.                                                                               |
|MEDIDA DE RESPUESTA| Tiempo de respuesta y uso de CPU/memoria dentro de los parámetros definidos, sin interrupciones o caídas notables.                                                                               | 
**ESCENARIO 5: MANTENIBILIDAD Y ESCALABILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Aumento del 30% en la cantidad de productos y transacciones.                                                                                  |
|ESTIMULO| Se simula un incremento en la carga de datos en el sistema.                                                                                 |
|ARTEFACTO| Arquitectura modular y base de datos PostgreSQL.                                                                                |
|AMBIENTE| Entorno de pruebas con alta carga simulada.                                                                                 |
|RESPUESTA| El sistema responde sin degradar significativamente los tiempos de respuesta y el uso de recursos se mantiene dentro de los límites aceptables.                                                                               |
|MEDIDA DE RESPUESTA| Tiempo de respuesta y uso de CPU/memoria dentro de los parámetros definidos, sin interrupciones o caídas notables.                                                                               | 
**ESCENARIO 5: MANTENIBILIDAD Y ESCALABILIDAD**

| **ELEMENTO**                    | **DESCRIPCION**                                                                                                                                                       |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FUENTE | Aumento del 30% en la cantidad de productos y transacciones.                                                                                  |
|ESTIMULO| Se simula un incremento en la carga de datos en el sistema.                                                                                 |
|ARTEFACTO| Arquitectura modular y base de datos PostgreSQL.                                                                                |
|AMBIENTE| Entorno de pruebas con alta carga simulada.                                                                                 |
|RESPUESTA| El sistema responde sin degradar significativamente los tiempos de respuesta y el uso de recursos se mantiene dentro de los límites aceptables.                                                                               |
|MEDIDA DE RESPUESTA| Tiempo de respuesta y uso de CPU/memoria dentro de los parámetros definidos, sin interrupciones o caídas notables.                                                                               | 
         