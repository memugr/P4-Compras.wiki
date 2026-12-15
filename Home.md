# Documentación del Sistema de Compras (`compras.js`)

Bienvenido a la Wiki oficial del proyecto. Aquí encontrarás la referencia técnica de las clases implementadas y el flujo de ejecución del sistema de carrito de compras en JavaScript.

---

## Índice de Contenidos
1. [Clase `Producto`](#1-clase-producto)
2. [Clase `Carrito`](#2-clase-carrito)
3. [Clase `Usuario`](#3-clase-usuario)
4. [Funcionamiento Final (`compras.js`)](#4-funcionamiento-final-comprasjs)

---

## 1. Clase `Producto`

Representa un artículo individual disponible para la compra, almacenando su información básica y permitiendo calcular su costo subtotal.

### Propiedades
| Propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| `nombre` | `string` | Nombre identificador del producto. |
| `precio` | `number` | Precio unitario del producto. |
| `cantidad` | `number` | Cantidad de unidades seleccionadas. |

### Métodos
* **`constructor(nombre, precio, cantidad)`**: Inicializa una nueva instancia de `Producto`.
* **`calcularTotal()`**: Multiplica `precio * cantidad` y devuelve el importe total (`number`) de ese producto.

---

## 2. Clase `Carrito`

Gestiona la colección de productos seleccionados antes de concretar una compra.

### Propiedades
| Propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| `productos` | `Array<Producto>` | Lista que almacena las instancias de `Producto` añadidas. |

### Métodos
* **`constructor()`**: Inicializa el carrito con un arreglo `productos` vacío.
* **`agregarProducto(producto)`**: Añade una instancia de `Producto` al arreglo `productos`.
* **`calcularTotalCarrito()`**: Recorre todos los productos almacenados utilizando `.reduce()` y suma el resultado de `calcularTotal()` de cada uno.
* **`vaciarCarrito()`**: Restablece el arreglo `productos` a un estado vacío (`[]`).

---

## 3. Clase `Usuario`

Modela al cliente que interactúa con la tienda. Cada usuario posee su propio carrito de compras asociado.

### Propiedades
| Propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| `nombre` | `string` | Nombre del cliente. |
| `correo` | `string` | Dirección de correo electrónico del cliente. |
| `carrito` | `Carrito` | Instancia única de `Carrito` asignada automáticamente al crear el usuario. |

### Métodos
* **`constructor(nombre, correo)`**: Crea el usuario e instancia automáticamente un `new Carrito()`.
* **`agregarProductoAlCarrito(producto)`**: Delega la inserción del producto al método `agregarProducto()` de su carrito.
* **`finalizarCompra()`**: Calcula el total acumulado del carrito, imprime el recibo de compra por consola en euros (`€`) y vacía el carrito del usuario.

---

## 4. Funcionamiento Final (`compras.js`)

Al ejecutar el archivo principal, se simula un flujo completo de compra paso a paso:

1. **Creación de productos:** Se instancian dos objetos de tipo `Producto`:
   * `producto1`: Laptop (`1200€` × `1` unidad = `1200€`).
   * `producto2`: Mouse (`20€` × `2` unidades = `40€`).
2. **Registro de usuario:** Se crea la instancia `usuario` (*Juan*, `juan@example.com`), lo que genera automáticamente su carrito vacío.
3. **Adición al carrito:** Se agregan `producto1` y `producto2` al carrito del usuario mediante `agregarProductoAlCarrito()`.
4. **Cierre de compra:** Al invocar `usuario.finalizarCompra()`, el sistema suma ambos subtotales (`1240€`), muestra el mensaje de confirmación en consola y deja el carrito vacío para futuras compras.

### Salida esperada en consola
```text
Usuario Juan ha realizado una compra por un total de 1240€