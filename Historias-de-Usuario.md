
Gestión de proveedores Historia de usuario: Como administrador del almacén, quiero registrar y gestionar proveedores para asegurarme de que los productos provienen de fuentes confiables.
Criterios de aceptación:

Debe permitir registrar el nombre, contacto y dirección del proveedor. Debe permitir actualizar y eliminar proveedores. Al registrar un producto, debe permitir asociarlo a un proveedor. Si se intenta eliminar un proveedor asociado a productos activos, debe mostrar una advertencia. 2. Registro de entradas de productos Historia de usuario: Como empleado del almacén, quiero registrar la entrada de productos para mantener actualizado el inventario.

Criterios de aceptación:

Debe permitir ingresar la cantidad recibida, el proveedor y la fecha de entrada. Debe aumentar automáticamente el stock del producto. Si el producto no existe en el sistema, debe permitir agregarlo. Debe mostrar un historial de entradas por producto. 3. Registro de salidas de productos Historia de usuario: Como empleado del almacén, quiero registrar la salida de productos para llevar control del inventario.

Criterios de aceptación:

Debe permitir seleccionar el producto y la cantidad que se retira. No debe retirar más productos de los que hay en stock. Debe registrar la fecha, usuario y motivo de la salida. Debe actualizar el stock automáticamente tras la salida. 4. Notificaciones de stock bajo Historia de usuario: Como administrador del almacén, quiero recibir notificaciones cuando un producto tenga stock bajo para reabastecerlo a tiempo.

Criterios de aceptación:

Debe permitir configurar un nivel mínimo de stock por producto. Cuando un producto alcance o baje del mínimo, debe enviar una alerta. Las alertas deben ser visibles en la plataforma y enviadas por correo (si está configurado). Debe mostrar un resumen de productos con stock bajo en el panel principal. 5. Historial de movimientos de inventario Historia de usuario: Como administrador, quiero ver un historial de movimientos de productos para hacer auditorías y análisis.

Criterios de aceptación:

Debe registrar todas las entradas y salidas de productos. Debe permitir filtrar por producto, usuario y fecha. Cada movimiento debe mostrar la cantidad, fecha y usuario que lo realizó. Debe exportarse en PDF o Excel. 6. Generación de códigos de barras Historia de usuario: Como administrador del almacén, quiero generar códigos de barras para identificar rápidamente los productos.

Criterios de aceptación:

Debe generar automáticamente un código de barras único para cada producto. Debe permitir imprimir etiquetas con código de barras. Debe escanear permitir códigos de barras para buscar productos. Si un código ya existe, debe mostrar un mensaje de error. 7. Gestión de ubicaciones dentro del almacén Historia de usuario: Como empleado del almacén, quiero asignar ubicaciones a los productos para encontrarlos fácilmente.

Criterios de aceptación:

Debe permitir asignar un pasillo, estante y nivel a cada producto. Debe mostrar la ubicación al buscar un producto. Debe permitir reubicar productos cuando sea necesario. Al mover un producto, debe registrar el cambio en el historial. 8. Realización de inventarios físicos Historia de usuario: Como administrador, quiero realizar inventarios físicos para verificar la exactitud del stock registrado.

Criterios de aceptación:

Debe escanear productos y comparar la cantidad con la registrada en el sistema. Debe generar un informe con discrepancias entre el stock real y el registrado. Si hay diferencias, debe permitir ajustes con justificación. Debe registrar la fecha y usuario que realizó el inventario. 9. Gestión de productos dañados o vencidos Historia de usuario: Como empleado del almacén, quiero registrar productos dañados o vencidos para que no se cuenten en el stock disponible.

Criterios de aceptación:

Debe permitir marcar productos como dañados o vencidos. Debe reducir el stock automáticamente al registrar estos productos. Debe registrar la causa y la evidencia (ej. foto o nota). Debe generar un informe de productos dañados o vencidos. 10. Integración con facturación Historia de usuario: Como administrador, quiero integrar el inventario con el sistema de facturación para actualizar el stock automáticamente tras una venta.

Criterios de aceptación:

Debe reducir el stock de los productos vendidos tras emitir una factura. Si un producto se vende y no hay stock suficiente, debe mostrar un mensaje de error. Debe permitir ver el detalle de ventas por producto. Debe registrar la fecha y usuario de cada venta.

Historias de Usuario base HU001 – Historia de Usuario Base ID: HU001 Título: Registro Productos Descripción: Como administrador, quiero registrar nuevos productos PARA mantener actualizado el inventario. Puntos de Historia de Usuario: 3 Sumatoria de Horas: 12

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

Actividades:

Tarea-1: Crear y asignar roles (Administrador, Empleado, Auditor) – 3 h Tarea-2: Validar acciones según rol – 2 h Tarea-3: Bloquear accesos no autorizados – 2 h Tarea-4: Pruebas unitarias de permisos – 2 h Tarea-5: Pruebas de integración (varios roles) – 3 h Tarea-6: Crear logs de accesos denegados – 2 h Tarea-7: Documentar roles y permisos – 1 h Tarea-8: Ajustes finales – 1 h HU0010 – Historia de Usuario Base ID: HU0010 Título: GESTIÓN DE USUARIOS Y PERMISOS (Historial) Descripción: Como administrador, quiero registrar automáticamente cada entrada y salida de productos PARA mantener un historial detallado del inventario. Puntos de Historia de Usuario: 4 Sumatoria de Horas: 14

Actividades:

Tarea-1: Implementar trigger/evento para movimientos de registrador – 3 h Tarea-2: Configurar logs con fecha, usuario y cantidad – 2 h Tarea-3: Diseñar interfaz para consultar el historial – 2 h Tarea-4: Bloquear edición manual del historial – 2 h Tarea-5: Pruebas unitarias e integración integración – 3 h Tarea-6: Documentar uso y mantenimiento – 2 h HU011 – Historia de Usuario Base ID: HU011 Título: Gestión de proveedores Descripción: Como administrador, quiero registrar y gestionar proveedores PARA tener un control confiable de las fuentes de productos y facilitar la toma de decisiones en compras. Puntos de Historia de Usuario: 5 Sumatoria de Horas: 20

Actividades:

Tarea-1: Crear tabla “Proveedores” en la BD (nombre, contacto, condiciones de pago) – 3 h Tarea-2: Desarrollar interfaz para alta/baja/edición – 3 h Tarea-3: Asociar productos a proveedores en la BD – 3 h Tarea-4: Implementar historial de compras por proveedor – 3 h Tarea-5: Validar restricción para eliminar proveedores con órdenes activas – 3 h Tarea-6: Pruebas unitarias (CRUD proveedores) – 3 h Tarea-7: Pruebas de integración con módulo de órdenes – 3 h Tarea-8: Documentar proceso – 2 h HU012 – Historia de Usuario Base ID: HU012 Título: Control de Lotes y Fechas de Vencimiento Descripción: Como administrador, quiero registrar lotes y fechas de vencimiento PARA asegurar que los productos más antiguos se distribuyan primero y optimizar la rotación del inventario. Puntos de Historia de Usuario: 4 Sumatoria de Horas: 14

Actividades:

Tarea-1: Agregar campos “lote” y “vencimiento” en la BD – 2 h Tarea-2: Crear formulario para ingreso de lote – 2 h Tarea-3: Implementar filtro por fecha de vencimiento – 2 h Tarea-4: Configurar alertas de productos próximos a vencer – 2 h Tarea-5: Aplicar FIFO en la salida de productos – 2 h Tarea-6: Realizar pruebas con múltiples lotes – 2 h Tarea-7: Documentar el uso de lotes – 2 h HU013 – Historia de Usuario Base ID: HU013 Título: Gestión de Transferencias de Inventario Descripción: Como administrador, quiero registrar las transferencias de inventario entre almacenes PARA mantener actualizado el stock y optimizar la distribución de productos. Puntos de Historia de Usuario: 5 Sumatoria de Horas: 18

Actividades:

Tarea-1: Crear módulo de transferencias (origen, destino, producto, cantidad) – 3 h Tarea-2: Registrar historial de transferencias (fecha, responsable) – 3 h Tarea-3: Actualizar stock en almacén origen y destino – 3 h Tarea-4: Validar que no se exceda el stock disponible – 2 h Tarea-5: Realizar pruebas unitarias e integración – 3 h Tarea-6: Diseñar interfaz para ver y filtrar transferencias – 2 h Tarea-7: Notificar a responsables de almacén – 1 h Tarea-8: Documentar el flujo – 1 h HU014 – Historia de Usuario Base ID: HU014 Título: Gestión de Productos Obsoletos o Descontinuados Descripción: Como administrador, quiero marcar productos obsoletos o descontinuados PARA evitar su venta o distribución y mantener un catálogo actualizado. Puntos de Historia de Usuario: 3 Sumatoria de Horas: 12

Actividades:

Tarea-1: Agregar campo de estado (disponible/obsoleto) en la BD – 2 h Tarea-2: Desarrollar interfaz para marcar productos – 2 h Tarea-3: Excluir productos obsoletos del catálogo – 2 h Tarea-4: Generar reporte de productos obsoletos – 2 h Tarea-5: Realizar pruebas (marcar/desmarcar) – 2 h Tarea-6: Documentar el procedimiento – 2 h HU015 – Historia de Usuario Base ID: HU015 Título: Control de Consumo Interno Descripción: Como administrador, quiero llevar un control del consumo interno de productos PARA evitar pérdidas innecesarias y mejorar la gestión de recursos. Puntos de Historia de Usuario: 3 Sumatoria de Horas: 10

Actividades:

Tarea-1: Crear formulario para registrador consumo interno – 2 h Tarea-2: Descontar stock al confirmar consumo – 2 h Tarea-3: Guardar registro (fecha, área, cantidad) – 2 h Tarea-4: Generar reporte mensual de consumo – 2 h Tarea-5: Realizar pruebas (simulaciones) – 1 h Tarea-6: Documentar el proceso – 1 h HU016 – Historia de Usuario Base ID: HU016 Título: Gestión de Devoluciones por Clientes Descripción: Como administrador, quiero registrar devoluciones de productos por parte de los clientes PARA tener un control adecuado del inventario y mejorar la trazabilidad. Puntos de Historia de Usuario: 4 Sumatoria de Horas: 14

Actividades:

Tarea-1: Crear formulario para registrador devoluciones – 3 h Tarea-2: Configurar opción para reincorporar o descartar el producto – 2 h Tarea-3: Guardar registro con fecha y detalle – 2 h Tarea-4: Generar reporte mensual de devoluciones – 2 h Tarea-5: Realizar pruebas unitarias (motivos variados) – 2 h Tarea-6: Integrar con módulos de stock y facturación – 2 h Tarea-7: Documentar el proceso – 1 h HU017 – Historia de Usuario Base ID: HU017 Título: Generación de Órdenes de Compra Automáticas Descripción: Como administrador, quiero generar órdenes de compra automáticas PARA asegurar el reabastecimiento oportuno y evitar quiebres de stock. Puntos de Historia de Usuario: 5 Sumatoria de Horas: 16

Actividades:

Tarea-1: Definir niveles de stock mínimo en la BD – 3 h Tarea-2: Implementar lógica para disparar órdenes automáticamente – 3 h Tarea-3: Crear interfaz para revisar y ajustar órdenes – 3 h Tarea-4: Configurar notificaciones a proveedores (correo, PDF, etc.) – 2 h Tarea-5: Realizar pruebas con productos en stock mínimo – 2 h Tarea-6: Integrar con módulo de proveedores/facturación – 2 h Tarea-7: Documentar el proceso – 1 h