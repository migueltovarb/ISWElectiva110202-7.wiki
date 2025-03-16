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

## 2. RESTRICCIONES

### 2.1 RESTRICCIONES DE NEGOCIO

| **RESTRICCION**                    | **NOMBRE**         
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[RESNEG001](https://github.com/migueltovarb/ISWElectiva110202-7/issues/25) | TIEMPO DE ENTREGA                                                                                |
|[RESNEG002](https://github.com/migueltovarb/ISWElectiva110202-7/issues/26) | DISPONIBILIDAD MÍNIMA                                                                                  |
|[RESNEG003](https://github.com/migueltovarb/ISWElectiva110202-7/issues/27) | ESCALABILIDAD DE USUARIOS                                                                                  |
|[RESNEG004](https://github.com/migueltovarb/ISWElectiva110202-7/issues/28) | COSTOS DE OPERACIÓN                                                                               |
|[RESNEG005](https://github.com/migueltovarb/ISWElectiva110202-7/issues/29) | CUMPLIMIENTO NORMATIVO                                                                                  |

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



### 2.4.2 Tecnologías de Desarrollo
| **RESTRICCION**                    | **NOMBRE**         
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[RESTECH004](https://github.com/migueltovarb/ISWElectiva110202-7/issues/42) | BACKEND                                                                            |
|[RESTECH005](https://github.com/migueltovarb/ISWElectiva110202-7/issues/43) | FRONTEND                                                                              |
|[RESTECH006](https://github.com/migueltovarb/ISWElectiva110202-7/issues/44) | API REST                                                                               |

### 2.4.2 Seguridad
| **RESTRICCION**                    | **NOMBRE**         
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[RESTECH007](https://github.com/migueltovarb/ISWElectiva110202-7/issues/45) | AUTENTICACIÓN                                                                            |
|[RESTECH008](https://github.com/migueltovarb/ISWElectiva110202-7/issues/46) | CIFRADO DE DATOS SENSIBLES                                                                           |
|[RESTECH009](https://github.com/migueltovarb/ISWElectiva110202-7/issues/47) | PROTECCIÓN CONTRA INYECCIÓN SQL                                                                               |
|[RESTECH0010](https://github.com/migueltovarb/ISWElectiva110202-7/issues/48) | GESTIÓN DE CONEXIONES SEGURAS                                                                             |

### 2.4.3 Gestión de Concurrencia
- Transacciones: El ORM de Django manejará las transacciones para asegurar que múltiples usuarios puedan operar simultáneamente sin generar conflictos en la base de datos.
- Bloqueos y Consistencia: Cuando se realicen operaciones críticas (como actualización de stock), se garantizará la consistencia de los datos.

### 2.4.4 Compatibilidad y Rendimiento en la Interfaz
- Navegadores Modernos: La aplicación React será compatible con Chrome, Firefox y Edge en sus versiones más recientes.
- Tiempos de Respuesta: Las búsquedas de inventario deberán completarse en menos de 2 segundos para mantener la eficiencia operativa.
- Diseño Responsivo: La interfaz se adaptará a distintos tamaños de pantalla (desktop, tablet, móvil) sin sacrificar usabilidad.



