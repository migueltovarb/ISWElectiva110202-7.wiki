REGISTRO DE PRODUCTOS - HU001
Descripción:
Como administrador, quiero registrar nuevos productos para mantener actualizado el inventario.

Criterios de aceptación:
	1.	El sistema debe permitir ingresar nombre, código único, categoría, cantidad y precio.
	2.	Debe validar que el código no esté duplicado.
	3.	No debe aceptar cantidades negativas.
	4.	Debe confirmar el registro exitoso.

![image](https://github.com/user-attachments/assets/56a91fb1-cd02-4b1e-96d9-bbbc9bd2f922)

![image](https://github.com/user-attachments/assets/7dc35d09-2851-4c11-991b-7c7bfe64a32b)


ACTUALIZACION DE STOCK - HU002

Descripción:
Como empleado, quiero modificar la cantidad de productos en inventario para reflejar cambios en el stock.

Criterios de aceptación:
	1.	Debe permitir aumentar o disminuir la cantidad de un producto existente.
	2.	No debe permitir valores negativos en el stock.
	3.	Debe registrar la fecha y usuario de cada modificación.
	4.	Debe generar alertas si el stock está por debajo del mínimo.

![image](https://github.com/user-attachments/assets/a7014319-f672-412c-801c-92efda3b844f)

![image](https://github.com/user-attachments/assets/a4bf4f91-af4f-4483-a0c3-ca7e03ee32ba)

NOTIFICACION DE STOCK BAJO - HU003

Descripción:
Como administrador, quiero recibir alertas cuando un producto tenga stock bajo para gestionar oportunamente el reabastecimiento.

Criterios de aceptación:
	1.	Se debe definir un umbral mínimo de stock por producto.
	2.	Cuando un producto alcance el umbral, el sistema debe generar una notificación.
	3.	Las alertas deben mostrarse en la plataforma y enviarse por correo electrónico.

![image](https://github.com/user-attachments/assets/afd27cd1-28b7-4cce-bf50-9d695ab4d707)

![image](https://github.com/user-attachments/assets/6132aaa2-545b-43a8-9c10-76f79797833a)

GESTION DE USUARIOS Y PERMISOS - HU004
Descripción:
Como administrador, quiero gestionar los usuarios y sus permisos para controlar el acceso y las acciones en la plataforma.

Criterios de aceptación:
	1.	Se deben definir roles como administrador, encargado de inventario y auditor.
	2.	Los usuarios deben autenticarse con usuario y contraseña.
	3.	Los permisos deben restringir acceso a ciertas funciones según el rol.

![image](https://github.com/user-attachments/assets/99448ca2-4ab5-4f22-9896-26ad36a185ba)

![image](https://github.com/user-attachments/assets/30a7ceb3-93b2-4202-a8f0-eafff76a690e)

AUDITORIA DE INVENTARIO - HU005
Descripción:
Como auditor, quiero consultar los registros de entradas y salidas para verificar la exactitud de los movimientos de inventario.

Criterios de aceptación:
	1.	Se debe permitir filtrar registros por fecha, usuario y producto.
	2.	Los registros deben incluir detalles como cantidad, fecha y usuario que realizó la acción.
	3.	No se debe permitir la edición de registros pasados.



![image](https://github.com/user-attachments/assets/45b43a0a-4ff1-46c4-9a98-c0a904932833)
![image](https://github.com/user-attachments/assets/05cba23d-260e-42ad-908b-7cc1dccc10b6)


BUSQUEDA Y FILTRADO DE PRODUCTOS - HU006
Descripción:
Como usuario del sistema, quiero buscar productos por nombre, código o categoría para localizar rápidamente la información de un artículo.

Criterios de aceptación:
	1.	El sistema debe permitir búsquedas por coincidencia parcial o exacta.
	2.	Los resultados deben mostrar nombre, código, stock y ubicación en almacén.
	3.	La búsqueda debe ser rápida y sin recargar la página.

![image](https://github.com/user-attachments/assets/cd8283bf-8e8d-4ac3-a0e8-1d5a67dab209)
![image](https://github.com/user-attachments/assets/25c10e23-ebd7-46ac-91a5-8ca38089ff1d)


GENERACIÓN DE REPORTES DE INVENTARIO - HU007

Descripción:
Como administrador, quiero generar reportes de inventario para evaluar el estado del stock.

Criterios de aceptación:
	1.	Debe generar reportes en formatos PDF y Excel.
	2.	Debe incluir nombre, cantidad, categoría y precio de los productos.
	3.	Debe permitir filtrar por fecha, categoría y nivel de stock.

![image](https://github.com/user-attachments/assets/87deebe1-87fa-4c94-af52-991c24f2c2d4)
![image](https://github.com/user-attachments/assets/2ed508dc-58d0-44f7-beaa-821541aec493)


REGISTRO DE DEVOLUCIONES DE PRODUCTOS - HU008

Descripción:

Como encargado de almacén, quiero registrar devoluciones de productos para mantener un control de los productos retornados.

Criterios de aceptación:
	1. Se debe registrar el producto devuelto, cantidad y motivo de la devolución.
	2. Debe quedar registrado si el producto vuelve al stock o se descarta.
	3. Se debe guardar un historial de devoluciones con fecha y usuario responsable.


![image](https://github.com/user-attachments/assets/59895895-6986-46f7-b104-3fb52507854a)
![image](https://github.com/user-attachments/assets/5ad3a92a-2914-40e7-ba3c-6046710f72b2)

CONTROL DE ACCESO POR ROLES - HU009
Descripción:
Como administrador, quiero gestionar permisos para que solo usuarios autorizados puedan modificar el inventario.

Criterios de aceptación:
	1.	Debe permitir asignar roles (Administrador, Empleado).
	2.	Los empleados solo pueden visualizar productos y actualizar stock.
	3.	Solo los administradores pueden agregar o eliminar productos.
	4.	El sistema debe bloquear intentos de acceso no autorizados.
![image](https://github.com/user-attachments/assets/0a4fa1c5-3875-451b-893e-e8dd1b0525b4)
![image](https://github.com/user-attachments/assets/bdd81ba5-1a44-432d-9da6-30d8fd1ede98)

REGISTRO DE MOVIMIENTOS DE INVENTARIO - HU010
Descripción:
Como administrador, quiero registrar automáticamente cada entrada y salida de productos para mantener un historial detallado del inventario.

Criterios de aceptación:
	1.	Cada vez que se agregue o retire un producto, el sistema debe registrar la acción.
	2.	Los registros deben incluir fecha, usuario y cantidad modificada.
	3.	No se deben permitir modificaciones manuales en el historial.

![image](https://github.com/user-attachments/assets/e8b065b3-bea1-417e-9cf6-5322a67492a1)
![image](https://github.com/user-attachments/assets/f7b0ef4e-35d4-4a13-80b8-23afc32492f9)

GESTION DE PROVEEDORES - HU011

Descripción: Registrar y gestionar proveedores para tener un control de las fuentes de productos.

Criterios de aceptación:
	1.	Permitir registrar nombre, contacto y condiciones de pago de cada proveedor.
	2.	Asociar productos a proveedores.
	3.	Posibilitar editar o eliminar proveedores.
	4.	Generar un historial de compras por proveedor.
	5.	Restringir la eliminación de un proveedor si tiene órdenes de compra activas.

![image](https://github.com/user-attachments/assets/ac9e091c-8c64-41f8-94a0-d0f2b514966e)
![image](https://github.com/user-attachments/assets/3db4b0d6-f74f-42fe-9160-fb2fb0f4ef40)

CONTROL DE LOTES Y FECHAS DE VENCIMIENTO - HU012

Descripción: Registrar lotes y fechas de vencimiento para asegurar que los productos más antiguos se distribuyan primero.

Criterios de aceptación:
	1.	Permitir registrar el lote y la fecha de vencimiento al ingreso de productos.
	2.	Filtrar productos por fecha de vencimiento.
	3.	Alertar cuando un producto se acerque a su fecha de vencimiento.
	4.	Aplicar automáticamente la metodología FIFO (First In, First Out) en la gestión del inventario.

![image](https://github.com/user-attachments/assets/f230cc7f-f6c4-4735-96da-464688a66444)
![image](https://github.com/user-attachments/assets/46c0b79f-44b2-4803-8617-062e86278cf7)

GESTION DE TRANSFERENCIAS DE INVENTARIO - HU013

Descripción: Registrar las transferencias de inventario entre almacenes para mantener actualizado el stock.

Criterios de aceptación:
	1.	Permitir registrar transferencias de productos entre almacenes.
	2.	Generar historial de transferencias entre almacenes.
	3.	Mostrar el stock disponible en cada almacén en tiempo real.

![image](https://github.com/user-attachments/assets/78f6499f-bf75-41b3-ade4-cf7c70338c3f)
![image](https://github.com/user-attachments/assets/8b755b98-51ce-44e9-a978-760c58886b37)

GESTION DE PRODUCTOS OBSOLETOS O DESCONTINUADOS - HU014

Descripción: Marcar productos obsoletos o descontinuados para evitar su venta o distribución.

Criterios de aceptación:
	1.	Permitir marcar productos como “descontinuados” u “obsoletos”.
	2.	Excluir productos descontinuados del catálogo de ventas.
	3.	Generar un reporte de productos obsoletos o descontinuados.
![image](https://github.com/user-attachments/assets/c9ec94b5-455b-40f6-84d9-33b1e831d678)
![image](https://github.com/user-attachments/assets/1cc8e794-f964-4376-8f33-66aed77050a8)

CONTROL DE CONSUMO INTERNO - HU015
Descripción: Llevar un control del consumo interno de productos para evitar pérdidas innecesarias.

Criterios de aceptación:
	1.	Registrar el consumo interno de productos (por ejemplo, para oficinas o mantenimiento).
	2.	Identificar el usuario o área responsable del consumo.
	3.	Generar un reporte mensual del consumo interno.

![image](https://github.com/user-attachments/assets/a3df36ac-4666-4405-a8bf-4123d7744a72)
![image](https://github.com/user-attachments/assets/b673fcc9-3d67-4d20-834d-67a99af194a0)

GESTION DE DEVOLUCION POR CLIENTES - HU016

Descripción: Registrar devoluciones de productos por parte de los clientes para tener un control adecuado del inventario.

Criterios de aceptación:
	1.	Registrar devoluciones con detalles como cantidad, motivo y estado del producto.
	2.	Permitir reincorporar los productos devueltos al inventario o descartarlos.
	3.	Generar un reporte mensual de devoluciones.

![image](https://github.com/user-attachments/assets/fbc7cdd8-d157-4760-aeb6-5e91a3c7f096)

![image](https://github.com/user-attachments/assets/74aefcb6-82a4-477e-b6d0-bbfde5757ff2)



GENERACION DE ORDENES DE COMPRA AUTOMATICAS - HU017

Descripción: Generar órdenes de compra automáticas cuando el stock de un producto llegue a un nivel bajo.

Criterios de aceptación:
	1.	Definir niveles de stock mínimo para cada producto.
	2.	Generar una orden de compra automáticamente cuando el stock esté bajo.
	3.	Permitir revisar y ajustar las órdenes antes de enviarlas a los proveedores.

![image](https://github.com/user-attachments/assets/f112c270-5459-4284-a6f5-13a91b5e322c)

![image](https://github.com/user-attachments/assets/0b87ebbc-475f-4629-9355-7747f6363170)



