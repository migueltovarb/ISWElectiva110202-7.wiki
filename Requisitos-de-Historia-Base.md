HU001 – Historia de Usuario Base ID: HU001 Título: Registro Productos Descripción: Como administrador, quiero registrar nuevos productos PARA mantener actualizado el inventario. Puntos de Historia de Usuario: 3 Sumatoria de Horas: 12

Actividades:

Tarea-1: Formulario de registro – 2 h Tarea-2: Validaciones obligatorias – 2 h Tarea-3: Verificar duplicados en la base de datos – 1 h Tarea-4: Endpoints para guardar productos – 2 h Tarea-5: Confirmación de registro – 1 h Tarea-6: Pruebas unitarias – 1 h Tarea-7: Pruebas de integración – 2 h Tarea-8: Documentación – 1 h HU002 – Historia de Usuario Base ID: HU002 Título: Actualización de Stock Descripción: Como empleado, quiero modificar la cantidad de productos en inventario PARA reflejar cambios en el stock de forma apropiada. Puntos de Historia de Usuario: 5 Sumatoria de Horas: 16

Actividades:

Tarea-1: Interfaz de actualización – 2 h Tarea-2: Lógica para cambiar cantidad – 2 h Tarea-3: Validar no permitir negativos – 2 h Tarea-4: Registrar fecha y usuario – 2 h Tarea-5: Alertas de stock mínimo – 2 h Tarea-6: Transacciones seguras en la BD – 2 h Tarea-7: Pruebas (simultaneidad) – 2 h Tarea-8: Documentación – 2 h HU003 – Historia de Usuario Base ID: HU003 Título: Notificación de stock bajo Descripción: Como administrador, quiero recibir alertas cuando un producto tenga stock bajo PARA tomar acciones oportunas y evitar desabastecimientos. Puntos de Historia de Usuario: 3 Sumatoria de Horas: 12

Actividades:

Tarea-1: Definir umbral de stock en la BD – 2 h Tarea-2: Configurar disparador/alerta al alcanzar el umbral – 2 h Tarea-3: Mostrar alerta en la plataforma (notificación visual) – 2 h Tarea-4: Implementar envío de correo electrónico – 2 h Tarea-5: Pruebas unitarias e integración – 2 h Tarea-6: Documentar configuración y uso – 2 h HU004 (Versión 1) – Historia de Usuario Base ID: HU004 Título: Gestión de usuarios y permisos Descripción: Como administrador, quiero gestionar los usuarios y sus permisos PARA controlar el acceso y las acciones en la plataforma. Puntos de Historia de Usuario: 5 Sumatoria de Horas: 20

Actividades:

Tarea-1: Crear tablas “Usuarios” y “Roles” en la BD – 3 h Tarea-2: Formulario para alta/baja de usuarios – 3 h Tarea-3: Lógica para asignar/revocar permisos – 3 h Tarea-4: Endpoints de administración de usuarios – 3 h Tarea-5: Validar duplicados y campos obligatorios – 2 h Tarea-6: Middleware para bloquear accesos no válidos – 2 h Tarea-7: Pruebas de roles y permisos – 3 h Tarea-8: Documentar el proceso – 1 h HU004 (Versión 2) – Historia de Usuario Base ID: HU004 Título: Gestión de usuarios y permisos Descripción: Como administrador, quiero gestionar los usuarios y sus permisos PARA controlar el acceso y las acciones en la plataforma. Puntos de Historia de Usuario: 3 Sumatoria de Horas: 12

Actividades:

Tarea-1: Revisar configuración de roles – 2 h Tarea-2: Ajustar permisos de acceso – 2 h Tarea-3: Notificar acceso denegado – 1 h Tarea-4: Crear logs de acciones críticas – 2 h Tarea-5: Pruebas con distintos roles – 2 h Tarea-6: Documentar configuración de permisos – 1 h Tarea-7: Bloquear intentos repetidos – 1 h Tarea-8: Correcciones finales – 1 h HU005 – Historia de Usuario Base ID: HU005 Título: Auditoría de inventario Descripción: Como auditor, quiero consultar los registros de entradas y salidas PARA verificar la exactitud de los movimientos de inventario. Puntos de Historia de Usuario: 3 Sumatoria de Horas: 12

Actividades:

Tarea-1: Crear tabla/historial de auditoría en la BD – 2 h Tarea-2: Implementar filtros (fecha, usuario, tipo) – 2 h Tarea-3: Diseñar vista o reporte de auditoría – 2 h Tarea-4: Bloquear edición de registros pasados ​​– 1 h Tarea-5: Pruebas unitarias – 2 h Tarea-6: Integración con otros módulos – 1 h Tarea-7: Restringir accesos (solo auditor/administrador) – 1 h Tarea-8: Documentar – 1 h HU006 – Historia de Usuario Base ID: HU006 Título: Búsqueda y Filtrado de Productos Descripción: Como usuario, quiero buscar productos por nombre, código o categoría PARA localizar rápidamente la información de un artículo. Puntos de Historia de Usuario: 5 Sumatoria de Horas: 18

Actividades:

Tarea-1: Implementar campo de búsqueda con autocompletado – 3 h Tarea-2: Programar lógica de coincidencia parcial/exacta – 3 h Tarea-3: Mostrar resultados (nombre, código, stock) – 2 h Tarea-4: Implementar recarga asíncrona (AJAX) – 3 h Tarea-5: Controlar paginación – 2 h Tarea-6: Pruebas de rendimiento – 2 h Tarea-7: Validar seguridad (inyección SQL) – 2 h Tarea-8: Documentar – 1 h HU007 – Historia de Usuario Base ID: HU007 Título: Generación de reportes de inventario Descripción: Como administrador, quiero generar reportes de inventario PARA evaluar el estado del stock de manera precisa. Puntos de Historia de Usuario: 5 Sumatoria de Horas: 16

Actividades:

Tarea-1: Diseñar plantilla de reporte (PDF/Excel) – 3 h Tarea-2: Implementar filtros (fecha, categoría, stock) – 3 h Tarea-3: Incluir datos relevantes (nombre, cantidad, categoría, precio) – 2 h Tarea-4: Agregar botón de descarga – 2 h Tarea-5: Pruebas de formato e integración – 2 h Tarea-6: Optimizar generación de reportes – 2 h Tarea-7: Restringir acceso a administradores – 1 h Tarea-8: Documentar – 1 h HU008 – Historia de Usuario Base ID: HU008 Título: Generación de reportes de inventario Descripción: Como encargado de almacén, quiero registrar devoluciones de productos PARA mantener un control de los productos retomados. Puntos de Historia de Usuario: 3 Sumatoria de Horas: 12

Actividades:

Tarea-1: Crear formulario de devoluciones – 2 h Tarea-2: Conectar formulario con la BD (tabla “Devoluciones”) – 2 h Tarea-3: Determinar si el producto vuelve a stock o se descarta – 2 h Tarea-4: Guardar historial con fecha y usuario – 2 h Tarea-5: Pruebas unitarias – 2 h Tarea-6: Implementar seguridad (roles autorizados) – 1 h Tarea-7: Notificar área correspondiente – 1 h (Si se requiere ajustar, sumar 0 o 1 h extra para llegar a 12) HU009 – Historia de Usuario Base ID: HU009 Título: Registro de devoluciones de productos Descripción: Como administrador, quiero gestionar permisos PARA que solo usuarios autorizados puedan modificar el inventario. Puntos de Historia de Usuario: 5 Sumatoria de Horas: 16