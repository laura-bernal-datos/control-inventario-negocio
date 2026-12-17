# Control de inventario y caja para un negocio de cigarrillos y cerveza

Herramienta en Excel que diseñé para un pequeño negocio de venta al detal de cigarrillos y cerveza. El negocio llevaba 2 a 3 años vendiendo sin un registro confiable: no se sabía cuánto se ganaba de verdad, la plata no cuadraba y se retiraban ganancias "a ojo". Con este archivo se empezó a hacer un **conteo semanal** de mercancía y dinero que muestra, semana a semana, cuánto se vendió, cuánto ganó el negocio y si falta o sobra plata. Lleva un mes en prueba.

> **Datos de demostración.** Los montos de dinero y los precios de este archivo están modificados en una proporción fija, y los nombres de proveedores y personas están anonimizados. La estructura, las fórmulas y el comportamiento del negocio (semanas con faltantes, semanas que cuadran) se conservan, pero ninguna cifra corresponde a la real.

## El problema

- No había inventario: no se sabía cuánta mercancía había ni cuánta se vendía.
- La plata de la caja no cuadraba con las ventas, y nadie sabía si faltaba o sobraba.
- Las ganancias se retiraban sin saber cuánto era realmente ganancia y cuánto era plata para volver a surtir.

## La solución

Una vez por semana se cuenta la mercancía (bodega, vitrina y nevera) y la plata de cada caja (billetes, monedas y billeteras digitales). Con eso el archivo calcula:

```
Vendido = inventario anterior + compras − inventario actual
Ganancia del negocio = ventas − costo de lo vendido
Plata que debería haber = plata anterior + ventas − pedidos pagados ± otros movimientos
Diferencia = plata contada − plata que debería haber   (negativo = falta plata)
```

### Hojas del archivo

| Hoja | Para qué sirve |
| --- | --- |
| INICIO | Instrucciones de uso, en lenguaje sencillo |
| PANEL | Tablero del mes: ventas, ganancia, diferencia de caja por semana y ganancia por producto, con gráficos |
| MI SEMANA | Resumen del último conteo: cuánto se vendió, si cuadra la plata y cuánto separar |
| CONTEO CIGARRILLOS / CONTEO CERVEZA | Conteo semanal de mercancía y de plata |
| COMPRAS CIGARRILLOS / COMPRAS CERVEZA | Registro de cada pedido: proveedor, cantidad y costo |
| PRECIOS / PRODUCTOS | Precios de venta con fecha de vigencia y catálogo de productos |
| DINERO | Movimientos de plata fuera de las ventas: préstamos, pagos, retiros |
| PRUEBA | La cuenta paso a paso de cada semana, para verificar los cálculos |
| SEMANAS / CALCULO / HISTORICO | Cálculos internos por semana y por producto, e histórico de compras desde 2024 |

### Decisiones de diseño

- **Pensado para alguien que no maneja Excel:** cada hoja dice para qué sirve, qué hacer y qué no tocar. Solo se escribe en celdas de colores; lo demás se calcula solo.
- **Validaciones y listas desplegables** para productos, proveedores y tipos de movimiento, para evitar errores de escritura.
- **Alertas automáticas:** "falta plata", "sobra plata", "faltó contar algún producto" o "un producto da negativo".
- **Separación de cajas:** cigarrillos y cerveza se controlan por separado, porque se surten con plata distinta.

## Qué muestra

**Noviembre (inicio de la prueba):** en las primeras semanas la caja de cigarrillos daba diferencias negativas, es decir, faltaba plata frente a lo vendido. El conteo semanal permitió ver en qué semanas pasaba y cuadrar la caja.

![Panel de noviembre](imagenes/panel_noviembre.png)

**Diciembre:** con el registro de compras y de movimientos de dinero, las diferencias se volvieron pequeñas y el negocio sabe cuánto gana y cuánto puede retirar sin quedarse sin plata para surtir.

![Panel de diciembre](imagenes/panel_diciembre.png)

![Resumen de la semana](imagenes/mi_semana.png)

## Archivos

| Archivo | Contenido |
| --- | --- |
| [`Control_Inventario_DEMO.xlsx`](Control_Inventario_DEMO.xlsx) | El archivo completo con datos de demostración |
| [`imagenes/`](imagenes/) | Capturas del panel y del resumen semanal |

## Herramientas

Excel (SUMIFS, INDEX, COUNTIFS, validación de datos, formato condicional, gráficos) · Diseño de tableros · Control de inventarios · Conciliación de caja

## Siguiente paso

Cuando el registro tenga más meses de historia, la idea es pasar estos datos a una base de datos y hacer el tablero en Power BI.

---
**Laura Stefania Bernal Castillo** · [Portafolio](https://laura-bernal-datos.github.io) · [LinkedIn](https://www.linkedin.com/in/laura-bernal-se/)
