
# Objetivos de Negocio

* Optimización de la Inversión Inicial y de Mantenimiento:
  Garantizar que los recursos asignados para el desarrollo, implementación y mantenimiento del sistema de gestión de inventario se utilicen de manera eficiente, buscando un equilibrio entre funcionalidad y costo para obtener un retorno de inversión favorable.

* Reducción de Pérdidas y Errores Operativos:
  Minimizar los costos asociados a errores en la gestión del inventario—como pérdidas por productos obsoletos, devoluciones mal registradas o movimientos incorrectos—al implementar controles robustos y alertas en tiempo real que permitan actuar de manera preventiva.

* Eficiencia en el Uso de Recursos:
  Implementar procesos y automatizaciones que optimicen la asignación y uso de recursos (por ejemplo, reducción de tiempo invertido en tareas manuales y disminución de la dependencia de intervenciones humanas), lo que se traduce en una reducción de los costos operativos y una mejora en la productividad.

* Escalabilidad sin Incremento Excesivo de Costos:
  Diseñar la solución de forma modular y escalable, de modo que la plataforma pueda crecer y adaptarse a las necesidades del negocio sin generar costos desproporcionados en infraestructura o mantenimiento, asegurando una evolución financiera sostenible a largo plazo.

* Mejora en la Toma de Decisiones Financieras:
  A través de reportes precisos y en tiempo real, facilitar el análisis del estado del inventario y las operaciones, lo que permite identificar oportunidades para negociar mejores condiciones de compra, optimizar el reabastecimiento y reducir el costo total de propiedad del sistema.1. Incrementar la base de clientes en un 15%
## 2. Restricciones

El desarrollo del sistema se sujetará a las siguientes restricciones, en línea con los requerimientos y la naturaleza de la plataforma de gestión de inventario de almacén:

### Restricciones de Negocio
- **Tiempo de Entrega:** El sistema debe estar operativo en un plazo máximo definido por la dirección (por ejemplo, 6 meses), alineándose con el plan de lanzamiento establecido.
- **Disponibilidad Mínima:** Se requiere que la plataforma esté disponible al menos el 99.9% del tiempo para garantizar la continuidad de las operaciones de almacén.
- **Escalabilidad de Usuarios:** Debe soportar un incremento significativo en la cantidad de usuarios (por ejemplo, hasta un 50% más) sin comprometer el rendimiento o requerir rediseños mayores.
- **Costos de Operación:** El uso de infraestructura (servidores, bases de datos) debe optimizarse para no exceder el presupuesto asignado por la empresa.
- **Cumplimiento Normativo:** Se deben acatar las políticas internas de seguridad y, de ser aplicable, normativas como ISO 27001 o GDPR, asegurando la protección de datos y la trazabilidad de las operaciones.

### Restricciones de Usuario
- **Facilidad de Uso:** La interfaz debe ser intuitiva y permitir que un usuario sin formación técnica realice tareas básicas (registro de productos, actualización de stock, etc.) en pocos pasos.
- **Acceso Multiplataforma:** El sistema debe poder utilizarse en navegadores modernos (Chrome, Firefox, Edge) y dispositivos móviles, sin necesidad de instalar software adicional.
- **Roles y Permisos Claros:** Cada usuario debe operar dentro de su rol (administrador, empleado, auditor), evitando acciones no autorizadas y manteniendo la coherencia con las historias de usuario relacionadas con gestión de permisos.
- **Retroalimentación Inmediata:** Operaciones como registro de productos o notificaciones de stock bajo deben reflejarse de forma clara en la interfaz, reduciendo la curva de aprendizaje.

### Restricciones de Calidad
- **Rendimiento en Operaciones Clave:** Las búsquedas de productos y la generación de reportes deben completarse en menos de 3 segundos en condiciones normales, garantizando la eficiencia operativa descrita en las historias de usuario.
- **Actualización en Tiempo Real:** Cambios en el inventario (entradas, salidas, devoluciones) deben verse reflejados al instante para mantener la integridad de la información y cumplir con los requisitos de notificación de stock bajo.
- **Seguridad de la Información:** Se implementarán prácticas de cifrado de contraseñas, protección contra inyección SQL y manejo seguro de sesiones, en consonancia con las exigencias de confidencialidad y los roles definidos.
- **Mantenibilidad:** El diseño y la arquitectura deben permitir la incorporación de nuevas funcionalidades (por ejemplo, integración con otros sistemas de almacén) sin interrupciones prolongadas del servicio.
- **Soporte de Crecimiento en Inventario:** El sistema debe tolerar un aumento sustancial en el número de productos y movimientos (por ejemplo, 30% adicional) sin degradar la experiencia de uso ni el tiempo de respuesta.


#  Restricciones de Tecnología
* Lenguajes y Frameworks

* El backend se desarrollará en Python 3.x utilizando Django.
* La interfaz de usuario se implementará con React, asegurando que sea responsiva y moderna.
* Base de Datos Relacional

* Se utilizará PostgreSQL como sistema de gestión de bases de datos para garantizar integridad y buen rendimiento en la gestión de inventarios.
* Seguridad de la Aplicación

* Se implementarán prácticas de seguridad propias de Django, como el cifrado de contraseñas (usando bcrypt o Argon2), protección contra inyección SQL y gestión de sesiones seguras.
* Gestión de Concurrencia

* Se utilizará el manejo de transacciones del Django ORM para asegurar que múltiples usuarios puedan operar simultáneamente sin conflictos en la base de datos.
* Compatibilidad y Rendimiento en la Interfaz

* La aplicación React deberá ser compatible con los navegadores modernos (Chrome, Firefox y Edge en sus últimas versiones) y garantizar tiempos de respuesta de búsqueda en el inventario en menos de 2 segundos para mantener la eficiencia operativa. 
