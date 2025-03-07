TITULO: Registro Productos - HU001
DESCRIPCION: COMO Administrador QUIERO Registrar nuevos productos PARA Mantener actualizado el inventario
Puntos de Historia de Usuario asignados a la historia: 3
Sumatoria de Horas: 12
Actividades:
Task-1: Formulario de Registro (2h)
Task-2: Validaciones obligatorias (1h)
Task-3: Verificar duplicados en BD (2h)
Task-4: Endpoints para guardar (1h)
Task-5: Confirmación de registro (1h)
Task-6: Pruebas unitarias (1.5h)
Task-7: Pruebas de integración (4h)
Task-8: Documentar (1h)
![image](https://github.com/user-attachments/assets/e4b31413-2098-4bea-984c-7f77e535f754)
TITULO: Actualización de Stock - HU002
DESCRIPCION: COMO Empleado QUIERO Modificar la cantidad de productos en inventario PARA Reflejar cambios en el stock
Puntos de Historia de Usuario asignados a la historia: 5
Sumatoria de Horas: 16
Actividades:
Task-1: Interfaz de actualización (2h)
Task-2: Lógica para cambiar cantidad (1h)
Task-3: Válidar no permitir negativos (2h)
Task-4: Registrar fecha y usuario (1h)
Task-5: Alerta de stock mínimo (1h)
Task-6: Transacciones seguras en BD (3h)
Task-7: Pruebas de simultaneidad (5h)
Task-8: Documentar (1h)
![image](https://github.com/user-attachments/assets/22b91b79-4cd6-4c0f-9da4-c3bb2d7d7821)
HU003
Título: Notificación de stock bajo
Descripción: COMO Administrador QUIERO Recibir alertas cuando un producto tenga stock bajo PARA Tomar acciones oportunas y evitar desabastecimientos
Puntos de Historia de Usuario asignados a la historia: 2
Sumatoria de Horas: 12
Actividades:
Task-1: Definir umbral de stock para producto en la base de datos (3h)
Task-2: Configurar disparador/alerta al llegar al umbral (2h)
Task-3: Mostrar alerta dentro de la plataforma o panel o notificación visual (2h)
Task-4: Implementar envío de correo electrónico con detalle del producto (1h)
Task-5: Pruebas unitarias e integración (2h)
Task-6: Documentar la configuración y uso de las notificaciones (2h)
![image](https://github.com/user-attachments/assets/f13e596b-d0f6-45bd-8f36-69a820636f49)
HU004
Título: Gestión de usuarios y empleados
Descripción: COMO Administrador QUIERO Gestionar los usuarios y sus permisos PARA Controlar el acceso y las acciones en la plataforma
Puntos de Historia de Usuario asignados a la historia: 4,5
Sumatoria de Horas: 12
Actividades:
Task-1: Revisar configuración de roles (2h)
Task-2: Ajustar permisos de acceso (1h)
Task-3: Notificaciones de acceso denegado (2h)
Task-4: Logs de acciones críticas (1h)
Task-5: Pruebas con distintos roles (1h)
Task-6: Documentar configuración de permisos (2h)
Task-7: Bloqueo de intentos repetidos (2h)
Task-8: Correcciones finales (1h)
HU005
Título: Auditoría de inventario
Descripción: COMO Auditor QUIERO Consultar los registros de entradas y los registros de salidas PARA Verificar la exactitud de los movimientos de inventario
Puntos de Historia de Usuario asignados a la historia: 3
Sumatoria de Horas: 12
Actividades:
Task-1: Tabla/historial de auditoría BD (1h)
Task-2: Filtrar por fecha, usuario y movimiento (1h)
Task-3: Vista/reporte de auditoría (3h)
Task-4: Bloquear edición de registros pasados (1h)
Task-5: Pruebas unitarias o creación de registros (1h)
Task-6: Integración con stock y devoluciones (2h)
Task-7: Acceso solo para auditor/administrador (2h)
Task-8: Documentar (1h)

![image](https://github.com/user-attachments/assets/e89d4ad8-0e43-46e7-82ed-d64c85ab0051)
HU006
Título: Búsqueda y Filtrado de Productos
Descripción: COMO Usuario del Sistema QUIERO Buscar productos por nombre, código o categoría PARA Localizar rápidamente la información de un artículo
Puntos de Historia de Usuario asignados a la historia: 5
Sumatoria de Horas: 20
Actividades:
Task-1: Campo de búsqueda con autocompletado (3h)
Task-2: Lógica coincidencia parcial/exacta (2h)
Task-3: Mostrar resultados como nombre, código y stock (2h)
Task-4: Evitar recarga (2h)
Task-5: Paginación de resultados (1h)
Task-6: Pruebas de rendimiento (3h)
Task-7: Validar seguridad (4h)
Task-8: Documentar (1h)

![image](https://github.com/user-attachments/assets/36aa5c41-997a-460e-92f9-1545cec08c99)
HU007
Título: Generación de reportes de inventario
Descripción: COMO Administrador QUIERO Generar reportes de inventario PARA Evaluar el estado del stock
Puntos de Historia de Usuario asignados a la historia: 2
Sumatoria de Horas: 18
Actividades:
Task-1: Plantilla de reporte PDF/Excel (3h)
Task-2: Filtros(fecha, categoría, stock) (2h)
Task-3: Datos: nombre, cantidad, categoría, precio (2h)
Task-4: Botón de descarga (3h)
Task-5: Pruebas de formato e integración (2h)
Task-6: Optimizar para grandes volúmenes (2h)
Task-7: Restringir a administradores (1h)
Task-8: Documentar (1h)
![image](https://github.com/user-attachments/assets/fec84323-f709-4af8-b34f-432ce6d39d6d)

HU008
Título: Generación de devoluciones
COMO Encargado de almacén QUIERO Registrar devoluciones de productos PARA Mantener un control de los productos retomados
Puntos de Historia de Usuario asignados a la historia: 3
Sumatoria de Horas: 16
Actividades:
Task-1: Formulario de devoluciones (2h)
Task-2: Conexión con BD (tabla de "Devoluciones") (1h)
Task-3: Decidir si vuelve a stock o se descarta (1h)
Task-4: Historial con fecha y usuario (1h)
Task-5: Pruebas unitarias (1h)
Task-6: Seguridad (solo roles autorizados) (2h)
Task-7: Notificaciones (si aplica) (3h)
Task-8: Documentar (1h)
![image](https://github.com/user-attachments/assets/7810dfad-55c6-4b81-90f7-f085cfe80e52)

HU009
Título: Registro de devoluciones de productos
Descripción: COMO Administrador QUIERO Gestionar permisos PARA Solo usuarios autorizados puedan modificar el inventario
Puntos de Historia de Usuario asignados a la historia: 5
Sumatoria de Horas: 20
Actividades:
Task-1: Crear roles (Admin, Empleado, Auditor, etc.) (2h)
Task-2: Validar acciones según rol (1h)
Task-3: Bloquear accesos no autorizados (2h)
Task-4: Pruebas unitarias (permisos) (3h)
Task-5: Pruebas de integración (roles múltiples) (1h)
Task-6: Logs de accesos denegados (3h)
Task-7: Documentar roles y permisos (2h)
Task-8: Ajustes finales (2h)
![image](https://github.com/user-attachments/assets/cf1f27c0-263e-4bf9-a625-776ee024ec91)
HU010
Título: Gestión de usuarios y permisos
Descripción: COMO Administrador QUIERO Registrar automáticamente cada entrada y salida de productos PARA Mantener un historial detallado del inventario
Puntos de Historia de Usuario asignados a la historia: 5
Sumatoria de Horas: 11
Actividades:
Task-1: Trigger/evento para registrar movs (3h)
Task-2: Logs con fecha, usuario y cantidad (1h)
Task-3: Interfaz de historial (1h)
Task-4: Bloquear edición manual del historial (2h)
Task-5: Pruebas unitarias e integración (1h)
Task-6: Documentar uso y mantenimiento (2h)
![image](https://github.com/user-attachments/assets/84ed98d2-cc93-4864-854e-6e8d062ba4aa)

HU011
Título: Gestión de proveedores
Descripción: COMO Administrador QUIERO Registrar y gestionar proveedores PARA Tener un control de las fuentes de productos
Puntos de Historia de Usuario asignados a la historia: 3
Sumatoria de Horas: 20
Actividades:
Task-1: Tabla Proveedores (nombre, contacto, pago) (2h)
Task-2: Interfaz para alta/baja/edición (2h)
Task-3: Asociar productos a proveedores (3h)
Task-4: Historial de compras por proveedor (1h)
Task-5: Restricción: no eliminar con órdenes activas (3h)
Task-6: Pruebas unitarias (CRUD proveedores) (2h)
Task-7: Integración con órdenes de compra (5h)
Task-8: Documentar proceso (2h)
![image](https://github.com/user-attachments/assets/989a4863-9df0-452d-a4e1-78a3e5dc43dd)

HU012
Título: Control de Lotes y Fechas de Vencimiento
Descripción: COMO Administrador QUIERO Registrar fotos y fechas de vencimiento PARA Asegurar que los productos más antiguos se distribuyan primero y se optimice la rotación
Puntos de Historia de Usuario asignados a la historia: 4
Sumatoria de Horas: 14
Actividades:
Task-1: Agregar campos "lote" y "vencimiento" en BD (2h)
Task-2: Formulario para ingreso de lote (1h)
Task-3: Filtro por fecha de vencimiento (2h)
Task-4: Alertas de productos próximos a vencer (1h)
Task-5: Aplicar FIFO en la salida de productos (1h)
Task-6: Pruebas (varios lotes) (4h)
Task-7: Documentar uso de lotes (3h)

![image](https://github.com/user-attachments/assets/a1f8bdf6-d596-453d-8f84-c1b44bae65f6)

HU013
Título: Gestión de Transferencias de inventario
Descripción: COMO Administrador QUIERO Registrar las transferencias de inventario entre almacenes PARA Mantener actualizado el stock y optimizar la distribución de productos
Puntos de Historia de Usuario asignados a la historia: 5
Sumatoria de Horas: 20
Actividades:
Task-1: Módulo de transferencias (origen, destino) (4h)
Task-2: Historial de transferencias (2h)
Task-3: Actualizar stock en almacén origen/destino (4h)
Task-4: Validar no exceder stock disponible (3h)
Task-5: Pruebas unitarias e integración (2h)
Task-6: Documentar la configuración y uso de las notificaciones (3h)
Task-7: Notificar responsables de cada almacén (1h)
Task-8: Documentar flujo (1h)
![image](https://github.com/user-attachments/assets/b56f0c6c-158a-4eb7-9074-e893c88d0292)

HU014
Título: Gestión de Proveedores Obsoletos o Descontinuados
Descripción: COMO Administrador QUIERO Marcar productos obsoletos o descontinuados PARA Evitar su venta o distribución y mantener un catálogo actualizado
Puntos de Historia de Usuario asignados a la historia: 3
Sumatoria de Horas: 12
Actividades:
Task-1: Campo de estado (disponible/obsoleto) (4h)
Task-2: Interfaz para marcar obsoletos (2h)
Task-3: Excluir obsoletos del catálogo (2h)
Task-4: Reporte de obsoletos (1h)
Task-5: Pruebas (marcar/desmarcar) (1h)
Task-6: Documentar (2h)

![image](https://github.com/user-attachments/assets/24283474-7d12-4af2-95fd-3fbce16339a5)

HU015
Título: Control de Consumo Interno
Descripción: COMO Administrador QUIERO Llevar un control del consumo interno de productos PARA Evitar pérdidas innecesarias y mejorar la gestión de recursos
Puntos de Historia de Usuario asignados a la historia: 3
Sumatoria de Horas: 10
Actividades:
Task-1: Tabla/historial de auditoría BD (1h)
Task-2: Filtrar por fecha, usuario y movimiento (1h)
Task-3: Vista/reporte de auditoría (2h)
Task-4: Bloquear edición de registros pasados (1h)
Task-5: Pruebas unitarias o creación de registros (0.5h)
Task-6: Integración con stock y devoluciones (1.5h)
Task-7: Acceso solo para auditor/administrador (2h)
Task-8: Documentar (1h)
![image](https://github.com/user-attachments/assets/6e0e2a1c-6ed0-41c8-b065-7f8b7cfa044e)

HU016
Título: Gestión de Devoluciones por Cliente
Descripción: COMO Administrador QUIERO Registrar devoluciones de productos por parte de los clientes PARA Tener un control adecuado del inventario y mejorar la trazabilidad
Puntos de Historia de Usuario asignados a la historia: 4
Sumatoria de Horas: 14
Actividades:
Task-1: Formulario para devoluciones (cantidad, motivo) (2h)
Task-2: Opción de reincorporar o descartar el producto (1h)
Task-3: Opción de reincorporar o descartar el producto (2h) (en la tabla aparece repetido, posiblemente un error de duplicado)
Task-4: Reporte mensual de devoluciones (2h)
Task-5: Pruebas unitarias (motivos variados) (1h)
Task-6: Pruebas de integración con stock y facturación (2h)
Task-7: Documentar el proceso (4h)
![image](https://github.com/user-attachments/assets/e3a675c1-b4bf-43da-8512-ec6acf634044)

HU017
Título: Generación de órdenes de Compra Automáticas
Descripción: COMO Administrador QUIERO Generar órdenes de compra automáticas cuando el stock de un producto llegue a un nivel bajo PARA Mantener
Puntos de Historia de Usuario asignados a la historia: 2
Sumatoria de Horas: 16
Actividades:
Task-1: Definir niveles de stock mínimo en BD (3h)
Task-2: Lógica para disparar orden automática (2h)
Task-3: Interfaz para revisar y ajustar órdenes (2h)
Task-4: Notificar proveedores (correo, PDF, etc.) (3h)
Task-5: Integración con módulo de proveedores/facturación (2h)
Task-6: Documentar proceso (2h)
Task-7: (1h, sin descripción en la tabla)
Task-8: (1h, sin descripción en la tabla)



![image](https://github.com/user-attachments/assets/84f32b26-5476-4720-ae02-0962c0d635ab)





