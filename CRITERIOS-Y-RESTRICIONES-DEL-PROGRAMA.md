## 1. OBJETIVOS DE NEGOCIO
| **OBJETIVO**                    | **DESCRIPCIÓN**                                      
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|OBJN001 | El Objetivo Principal de nuestra plataforma de gestión de inventario de almacén es optimizar y automatizar los procesos de control de inventario en el almacén para reducir costos, minimizar errores operativos y brindar información precisa que facilite la toma de decisiones estratégicas.                                                                                |
|OBJN002 | Optimización de la Inversión Inicial y de Mantenimiento: Garantizar que los recursos asignados para el desarrollo y mantenimiento del sistema de inventario se utilicen de manera eficiente, equilibrando funcionalidad y costo, a fin de lograr un retorno de inversión favorable.                                                                              |
|OBJN003 | Reducción de Pérdidas y Errores Operativos: Disminuir los costos asociados a errores en la gestión del inventario (por ejemplo, productos obsoletos, devoluciones mal registradas o movimientos incorrectos) mediante controles y alertas en tiempo real que permitan acciones preventivas.                                                                            |
|OBJN004| Eficiencia en el Uso de Recursos: Implementar procesos y automatizaciones que optimicen la asignación de recursos (reduciendo tareas manuales y la dependencia de intervenciones humanas), lo cual se traduce en menores costos operativos y mayor productividad.                                                                              |
|OBJN005| Escalabilidad sin Incremento Excesivo de Costos: Diseñar una solución modular y escalable, de modo que la plataforma pueda crecer con las necesidades del negocio sin generar costos desproporcionados en infraestructura o mantenimiento, asegurando una evolución financiera sostenible.                                                             |
|OBJN006| Mejora en la Toma de Decisiones Financieras: Proporcionar reportes precisos y en tiempo real sobre el estado del inventario y las operaciones, facilitando la identificación de oportunidades para negociar mejores condiciones de compra, optimizar el reabastecimiento y reducir el costo total de propiedad del sistema.                                                                       |

---

## 2. RESTRICCIONES

### 2.1 RESTRICCIONES DE NEGOCIO

| **RESTRICCION**                    | **NOMBRE**         
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|RESNEG001| Tiempo de Entrega: El sistema debe estar operativo en un plazo máximo definido por la dirección (por ejemplo, 6 meses), alineándose con el plan de lanzamiento establecido.                                                                     |
|RESNEG002| Disponibilidad Mínima: Se requiere que la plataforma esté disponible al menos el 99.9% del tiempo para garantizar la continuidad de las operaciones de almacén.                                                                           |
|RESNEG003 | Escalabilidad de Usuarios: Debe soportar un incremento significativo en la cantidad de usuarios (por ejemplo, hasta un 50% más) sin comprometer el rendimiento o requerir rediseños mayores.                                                                                |
|RESNEG004 | Costos de Operación: El uso de infraestructura (servidores, bases de datos) debe optimizarse para no exceder el presupuesto asignado por la empresa.                                                                              |
|RESNEG005 | Cumplimiento Normativo: Se deben acatar las políticas internas de seguridad y, de ser aplicable, normativas como ISO 27001 o GDPR, asegurando la protección de datos y la trazabilidad de las operaciones.                                                                                 |

### 2.2 RESTRICCIONES DE USUARIO
| **RESTRICCION**                    | **NOMBRE**         
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[RESTU001](https://github.com/migueltovarb/ISWElectiva110202-7/issues/30) | FACILIDAD DE USO                                                                               |
|[RESTU002](https://github.com/migueltovarb/ISWElectiva110202-7/issues/31) | ACCESO MULTIPLATAFORMA                                                                               |
|[RESTU003](https://github.com/migueltovarb/ISWElectiva110202-7/issues/32) | ROLES Y PERMISOS CLAROS                                                                                 |
|[RESTU004](https://github.com/migueltovarb/ISWElectiva110202-7/issues/33) | RETROALIMENTACIÓN INMEDIATA                                                                             |


### 2.3 RESTRICCIONES DE CALIDAD
| **RESTRICCION**                    | **NOMBRE**         
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[RESCAL001](https://github.com/migueltovarb/ISWElectiva110202-7/issues/34) | RENDIMIENTO EN OPERACIONES CLAVE                                                                             |
|[RESCAL002](https://github.com/migueltovarb/ISWElectiva110202-7/issues/35) | ACTUALIZACIÓN EN TIEMPO REAL                                                                                |
|[RESCAL003](https://github.com/migueltovarb/ISWElectiva110202-7/issues/36) | SEGURIDAD DE LA INFORMACIÓN                                                                                 |
|[RESCAL004](https://github.com/migueltovarb/ISWElectiva110202-7/issues/37) | MANTENIBILLIDAD                                                                              |
|[RESCAL005](https://github.com/migueltovarb/ISWElectiva110202-7/issues/38) | SOPORTE DE CRECIMIENTO EN INVENTARIO                                                                           |

## 2.4 RESTRICCIONES TECNOLOGICÁS
### 2.4.1 INFRAESTRUCTURA

| **RESTRICCION**                    | **NOMBRE**         
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[RESTECH001](https://github.com/migueltovarb/ISWElectiva110202-7/issues/39) | SERVIDORES                                                                             |
|[RESTECH002](https://github.com/migueltovarb/ISWElectiva110202-7/issues/40) | BASE DE DATOS                                                                               |
|[RESTECH003](https://github.com/migueltovarb/ISWElectiva110202-7/issues/41) | ALMACENAMIENTO EN LA NUBE                                                                               |



### 2.4.2 TECNOLOGÍAS DE DESARROLLO
| **RESTRICCION**                    | **NOMBRE**         
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[RESTECH004](https://github.com/migueltovarb/ISWElectiva110202-7/issues/42) | BACKEND                                                                            |
|[RESTECH005](https://github.com/migueltovarb/ISWElectiva110202-7/issues/43) | FRONTEND                                                                              |
|[RESTECH006](https://github.com/migueltovarb/ISWElectiva110202-7/issues/44) | API REST                                                                               |

### 2.4.2 SEGURIDAD
| **RESTRICCION**                    | **NOMBRE**         
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[RESTECH007](https://github.com/migueltovarb/ISWElectiva110202-7/issues/45) | AUTENTICACIÓN                                                                            |
|[RESTECH008](https://github.com/migueltovarb/ISWElectiva110202-7/issues/46) | CIFRADO DE DATOS SENSIBLES                                                                           |
|[RESTECH009](https://github.com/migueltovarb/ISWElectiva110202-7/issues/47) | PROTECCIÓN CONTRA INYECCIÓN SQL                                                                               |
|[RESTECH010](https://github.com/migueltovarb/ISWElectiva110202-7/issues/48) | GESTIÓN DE CONEXIONES SEGURAS                                                                             |

### 2.4.3 GESTIÓN DE CONCURRENCIA
| **RESTRICCION**                    | **NOMBRE**         
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[RESTECH011](https://github.com/migueltovarb/ISWElectiva110202-7/issues/49) | AUTENTICACIÓN                                                                            |
|[RESTECH012](https://github.com/migueltovarb/ISWElectiva110202-7/issues/50) | CIFRADO DE DATOS SENSIBLES                                                                           |

### 2.4.4 COMPATIBILIDAD Y RENDIMIENTO EN LA INTERFAZ
| **RESTRICCION**                    | **NOMBRE**         
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[RESTECH013](https://github.com/migueltovarb/ISWElectiva110202-7/issues/51) | NAVEGADORES MODERNOS                                                                            |
|[RESTECH014](https://github.com/migueltovarb/ISWElectiva110202-7/issues/52) | TIEMPOS DE RESPUESTA                                                                             |
|[RESTECH015](https://github.com/migueltovarb/ISWElectiva110202-7/issues/53) | DISEÑO RESPONSIVO                                                                              |




