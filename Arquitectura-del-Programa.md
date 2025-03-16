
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

# Restricciones de Negocio
Las restricciones de negocio son limitaciones impuestas por la empresa o el mercado que afectan el desarrollo y mantenimiento del software. Algunas relacionadas con los escenarios de calidad pueden ser:

* Tiempo de Respuesta para Usuarios Finales:

* El sistema debe procesar y responder a solicitudes críticas (como generación de reportes o consultas de datos) en menos de 3 segundos, para garantizar una buena experiencia de usuario.
* Disponibilidad del Sistema:

* La plataforma debe estar operativa el 99.9% del tiempo, asegurando continuidad en los servicios esenciales.
* Cumplimiento Normativo:

* La aplicación debe cumplir con normas de seguridad y privacidad como ISO 27001 o GDPR, para proteger los datos de los usuarios.
* Soporte de Crecimiento Empresarial:

* El sistema debe ser escalable, soportando incrementos del 50% en usuarios sin afectar el rendimiento.
* Reducción de Costos Operativos:

* Se debe optimizar el uso de infraestructura para minimizar costos en servidores y bases de datos.


