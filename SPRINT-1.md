**HU001**
| **TAREA**                      | **Descripción**                                                                                                                                       |
|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Crear Modelo**               | Definir la clase `Producto` con campos: nombre, código único, categoría, cantidad y precio. Garantizar que el campo "código" sea único.               |
| **Crear Serializador**         | Implementar `ProductoSerializer` para convertir los datos de producto a JSON, incluyendo validaciones (valores positivos, unicidad del código).     |
| **Crear APIView**              | Desarrollar la vista (por ejemplo, `ProductoCreateView`) para manejar solicitudes de registro de productos y devolver mensajes de éxito o error.      |
| **Crear la Ruta**              | Configurar la URL que apunte a la APIView (ej. `path('api/productos/', ProductoCreateView.as_view())`).                                              |
| **Crear Componente Frontend**  | Diseñar el formulario de registro de productos con campos para nombre, código, categoría (dropdown), cantidad y precio, junto con botones Guardar y Cancelar. |
| **Crear Handler “Guardar”**    | Implementar la lógica para enviar los datos del formulario a la API, mostrando mensajes de confirmación ("Producto registrado correctamente") o error.|
| **Agregar Botón “Nuevo Producto”** | Incluir un botón en la interfaz principal que abra el formulario de registro de productos.                                                     |

