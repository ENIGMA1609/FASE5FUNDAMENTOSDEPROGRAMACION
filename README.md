# FASE5FUNDAMENTOSDEPROGRAMACION
Solución del Problema 2 de Fundamentos de Programación.
# 🍽️ Sistema Interactivo de Pedidos para un Restaurante

Proyecto académico desarrollado en **Python** para la asignatura **Fundamentos de Programación (Fase 5: Evaluación Final POA)** de la **Universidad Nacional Abierta y a Distancia (UNAD)**[cite: 2]. El sistema gestiona el catálogo de productos de un restaurante mediante una matriz, permite armar pedidos en consola, aplica descuentos promocionales por categoría y genera la factura detallada[cite: 2].

## 📋 Descripción

El programa presenta un menú interactivo en consola con cuatro opciones principales para consultar los artículos disponibles, añadir productos al pedido (acumulando cantidades si un código ya fue seleccionado), calcular los descuentos vigentes y emitir el resumen final de compra[cite: 2].

### Catálogo de productos
| Código | Producto | Categoría | Precio Base |
| :--- | :--- | :--- | ---: |
| `1` | BATIDO DE PROTEINA | SALUDABLE | $25,000 |
| `2` | JUGO DE FRUTA | BEBIDA | $35,000 |
| `3` | SANDWICH DE ATÚN | COMIDA | $8,000 |
| `4` | ENSALADA | SALUDABLE | $18,000 |
| `5` | PASTA | COMIDA | $30,000 |
| `6` | CAFE | BEBIDA | $6,000 |

### Promoción activa
* **15 % de descuento** aplicado automáticamente a todos los productos pertenecientes a la categoría **`SALUDABLE`** (`BATIDO DE PROTEINA` y `ENSALADA`), sin restricción de monto mínimo[cite: 2].

## 🚀 Funcionalidades

1. **Consultar productos:** Despliega la tabla formateada del menú con código, nombre, categoría, precio base y las condiciones de la promoción activa[cite: 2].
2. **Agregar producto al pedido:** Valida que el código exista en la matriz, que la cantidad sea un número entero mayor a cero y agrupa las unidades si el producto ya se encuentra en el pedido[cite: 2].
3. **Ver factura:** Calcula por cada ítem el valor base, el descuento aplicado y el valor final, totalizando subtotal, descuentos acumulados y total a pagar[cite: 2].
4. **Finalizar pedido:** Comprueba que el pedido contenga al menos un producto, imprime la factura definitiva y finaliza la ejecución del sistema[cite: 2].

## 🛠️ Requisitos y ejecución

* **Python
