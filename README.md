# Análisis de ventas Superstore (2014-2017)

Análisis exploratorio de las ventas de una cadena minorista de productos de oficina, muebles y tecnología en Estados Unidos. El objetivo fue identificar qué impulsa la rentabilidad del negocio y dónde se pierde dinero, a partir de 9.993 líneas de pedido de cuatro años.

**Herramientas:** Excel (limpieza, validación y análisis) · Power BI (modelo, medidas DAX y dashboard)

![Dashboard - Resumen](imagenes/resumen.png)

---

## Resumen ejecutivo

Entre 2014 y 2017 el negocio creció y se volvió más rentable: las ventas aumentaron un 51,5% y la ganancia un 88,6%, con un margen que pasó de 10,2% a 12,7%. Sin embargo, en 2017 el margen bajó 0,7 puntos porcentuales, la única caída del período.

**Principales hallazgos**

- **Los descuentos mayores al 20% son la principal fuente de pérdidas.** Generaron pérdidas por $135.364, equivalentes al 32% de la ganancia obtenida en el resto de las ventas. Todas las subcategorías son rentables cuando se venden sin descuento.
- **El impacto se concentra en productos y regiones específicas.** Tables, Machines y Binders acumulan el 73% de esas pérdidas, y la región Central tiene el margen más bajo (7,9%): sin descuento gana prácticamente lo mismo que West, la región más rentable, pero pierde más del triple con descuentos mayores al 20%.
- **Las ventas son estacionales.** Septiembre, noviembre y diciembre son los meses de mayor venta en los cuatro años, y concentran el 42,9% de las ventas totales.

**Recomendaciones**

1. Establecer un tope de 20% en los descuentos, aplicándolo con prioridad en Furniture y en la región Central.
2. Planificar stock y personal para la temporada alta, y evaluar si en esos meses se pueden reducir los descuentos sin afectar el volumen de ventas.
3. Investigar la caída del margen en 2017.

Estos datos no permiten estimar cuántas ventas se perderían al reducir los descuentos, por lo que se sugiere aplicar los cambios de forma gradual y medir su impacto.

---

## Preguntas de negocio

El análisis simula un pedido de la gerencia: *"Las ventas crecen, pero queremos saber dónde enfocar el próximo año"*.

1. ¿Cómo evolucionaron las ventas y la ganancia en el tiempo? ¿Hay estacionalidad?
2. ¿Qué categorías y subcategorías generan más ganancia, y cuáles pierden dinero?
3. ¿Qué regiones rinden mejor y peor?
4. ¿Los descuentos están ayudando o destruyendo la rentabilidad?
5. ¿Qué segmento de clientes es el más valioso?

---

## Dashboard

El dashboard de Power BI tiene tres páginas, ordenadas según la historia del resumen ejecutivo, con filtros por año, región y categoría.

| Página | Qué muestra |
|---|---|
| **Resumen** | Indicadores principales, margen por rango de descuento y evolución anual |
| **Dónde se pierde** | Ganancia por subcategoría y rango de descuento (matriz con formato condicional) y ganancia por región |
| **Temporada y clientes** | Ventas por mes y año, y ganancia por cliente según segmento |

![Dashboard - Dónde se pierde](imagenes/donde_se_pierde.png)

![Dashboard - Temporada y clientes](imagenes/temporada_clientes.png)

Los títulos de los gráficos afirman la conclusión de cada uno. Los que dependen de los filtros se calculan con medidas DAX, para que sigan siendo ciertos con cualquier selección.

- Archivo de Power BI: [`dashboard/superstore_dashboard.pbix`](dashboard/superstore_dashboard.pbix)
- Versión en PDF (no requiere Power BI): [`dashboard/superstore_dashboard.pdf`](dashboard/superstore_dashboard.pdf)

---

## Datos

- **Fuente:** dataset público *Sample Superstore*(https://www.kaggle.com/datasets/naveenkumar20bps1137/sample-superstore), publicado en Kaggle. Es un dataset de ejemplo creado por Tableau, no datos de una empresa real.
- **Tamaño original:** 9.994 registros y 19 columnas.
- **Período:** 03/01/2014 al 30/12/2017 (fecha de pedido).
- **Granularidad:** cada fila es un producto dentro de un pedido. Un mismo `order_id` puede repetirse; por eso hay 9.993 líneas, pero 5.009 pedidos y 793 clientes.

---

## Proceso

### 1. Validación

Antes de analizar, se verificó la calidad de cada columna.

| Chequeo | Resultado | Acción |
|---|---|---|
| Tipos numéricos | Correctos | Ninguna |
| Fechas | Mal interpretadas por la configuración regional (formato mes/día/año leído como día/mes/año) | Corregidas y validadas |
| Valores vacíos | Ninguno | Ninguna |
| Duplicados | 1 fila duplicada (error de carga) | Eliminada |
| Rangos numéricos | Valores atípicos válidos: descuentos de hasta 80% y pérdidas de hasta $6.600 en una venta | Se conservan |
| Coherencia de fechas | Tiempo de envío de 0 a 7 días; ningún envío anterior al pedido | Ninguna |
| Valores categóricos | Sin errores; `Country` tiene un solo valor | Columna eliminada |

### 2. Limpieza

- **Fechas:** Excel con configuración regional argentina interpretó mal las fechas del CSV: las de día mayor a 12 quedaron como texto, y el resto, con día y mes invertidos. Se corrigieron con *Texto en columnas* y se validaron de dos formas: comparando contra el archivo original y verificando que la diferencia entre envío y pedido quedara entre 0 y 7 días (validación cruzada).
- **Duplicado:** las filas con `row_id` 3406 y 3407 eran idénticas en pedido, producto, cantidad y monto. Se eliminó la copia (3407) como error de carga. El `row_id` no se renumeró, para conservar la trazabilidad con el dataset original.
- **Columnas:** se eliminó `Country` (un solo valor) y se estandarizaron los nombres a *snake_case* en inglés.

### 3. Columnas calculadas

| Columna | Fórmula | Para qué |
|---|---|---|
| `shipping_days` | `ship_date - order_date` | Validar las fechas |
| `order_year`, `order_month` | Año y mes del pedido | Evolución y estacionalidad |
| `profit_result` | Ganancia / Sin ganancia / Pérdida | Clasificar cada venta |
| `discount_range` | Sin descuento / 1% a 20% / 21% a 50% / Más de 50% | Analizar el efecto de los descuentos |

Una decisión de método: el margen nunca se calculó fila por fila ni se promedió, porque eso le da el mismo peso a una venta de $1 que a una de $20.000. El margen de cada grupo es **suma de ganancia / suma de ventas**.

### 4. Análisis

Las tablas se construyeron primero con tablas dinámicas y después se reconstruyeron con fórmulas `SUMAR.SI.CONJUNTO` y `CONTAR.SI.CONJUNTO`, para que cada número se pueda rastrear hasta los datos. Las cifras se validaron comparando ambos métodos.

### 5. Dashboard

Modelo en Power BI con medidas DAX (no columnas) para todos los totales y porcentajes, de modo que respondan a cualquier filtro.

```
Total Sales = SUM(Ventas[sales])
Total Profit = SUM(Ventas[profit])
Profit Margin = DIVIDE([Total Profit], [Total Sales])
Discount Loss = CALCULATE([Total Profit], Ventas[discount] > 0.2)
Profit per Customer = DIVIDE([Total Profit], DISTINCTCOUNT(Ventas[customer_id]))
```

---

## Hallazgos por pregunta

### 1. Evolución y estacionalidad

| Año | Ventas | Ganancia | Margen |
|---|---|---|---|
| 2014 | $483.966 | $49.556 | 10,2% |
| 2015 | $470.533 | $61.619 | 13,1% |
| 2016 | $609.206 | $81.795 | 13,4% |
| 2017 | $733.215 | $93.439 | 12,7% |

- En 2015 las ventas cayeron un 2,8%, pero la ganancia subió un 24,3%.
- En 2017 las ventas crecieron un 20,4%, pero la ganancia solo un 14,2%, y el margen bajó 0,7 puntos.
- Septiembre, noviembre y diciembre son los tres meses de mayor venta en los cuatro años (42,9% del total). Enero y febrero son los más débiles todos los años (6,7%).

### 2. Categorías y subcategorías

- **Technology** es la categoría más fuerte: 36,4% de las ventas y la mayor ganancia ($145.455), con un margen de 17,4%. Copiers es la subcategoría que más ganancia deja ($55.618).
- **Furniture** genera el 32,3% de las ventas, pero solo el 6,4% de la ganancia (margen de 2,5%).
- Tres subcategorías cierran con pérdida: **Tables** (-$17.725), **Bookcases** (-$3.473) y **Supplies** (-$1.189).

### 3. Regiones

| Región | % de las ventas | % de la ganancia | Margen |
|---|---|---|---|
| West | 31,6% | 37,9% | 14,9% |
| East | 29,5% | 32,0% | 13,5% |
| South | 17,1% | 16,3% | 11,9% |
| Central | 21,8% | 13,9% | 7,9% |

Sin descuento, Central y West ganan prácticamente lo mismo ($76.125 y $76.503). La diferencia aparece en las ventas con descuento: Central pierde $52.392 con descuentos mayores al 20%, más del triple que West ($16.015).

### 4. Descuentos

| Rango de descuento | Margen | Ventas con pérdida |
|---|---|---|
| Sin descuento | 29,5% | 0,0% |
| 1% a 20% | 11,9% | 13,8% |
| 21% a 50% | -19,7% | 91,6% |
| Más de 50% | -119,2% | 100,0% |

En el dataset no existen descuentos entre 20% y 30%: el quiebre de rentabilidad ocurre entre esos dos valores. Con descuentos mayores al 50%, el negocio pierde $1,19 por cada dólar vendido.

Supplies es un caso particular: es rentable sin descuento ($1.718), pero pierde $2.907 incluso con descuentos de hasta 20%. Su margen es tan bajo que no soporta ni siquiera descuentos moderados.

### 5. Segmentos de clientes

| Segmento | % de las ventas | Margen | Clientes | Ganancia por cliente |
|---|---|---|---|---|
| Consumer | 50,6% | 11,5% | 409 | $328 |
| Corporate | 30,7% | 13,0% | 236 | $390 |
| Home Office | 18,7% | 14,0% | 148 | $408 |

Consumer es el segmento más grande, pero el menos rentable. Un cliente de Home Office deja un 24% más de ganancia que uno de Consumer. La diferencia no se explica por los descuentos, que se distribuyen de forma casi idéntica en los tres segmentos.

---

## Limitaciones

- Es un dataset de ejemplo, no datos reales de una empresa.
- No se detalla qué costos incluye la columna `profit` ni hay datos de costos, por lo que se habla de "ganancia según el dataset", no de ganancia neta.
- No hay datos de inventario, precios de lista ni comportamiento de los clientes ante cambios de precio: no se puede estimar cuántas ventas se perderían al reducir los descuentos.
- Los resultados muestran relaciones, no causas. Por ejemplo, los descuentos altos podrían aplicarse a productos que ya eran poco rentables.

---

## Diccionario de datos

Dataset limpio (`datos/procesados/superstore_limpio.xlsx`, tabla `Ventas`).

| Columna | Tipo | Descripción |
|---|---|---|
| `row_id` | Entero | Identificador de la fila en el dataset original |
| `order_id` | Texto | Identificador del pedido |
| `order_date` | Fecha | Fecha del pedido |
| `ship_date` | Fecha | Fecha de envío |
| `ship_mode` | Texto | Modo de envío |
| `customer_id` | Texto | Identificador del cliente |
| `segment` | Texto | Segmento del cliente: Consumer, Corporate, Home Office |
| `city` | Texto | Ciudad |
| `state` | Texto | Estado |
| `region` | Texto | Región: Central, East, South, West |
| `product_id` | Texto | Identificador del producto |
| `category` | Texto | Categoría del producto |
| `sub_category` | Texto | Subcategoría del producto |
| `product_name` | Texto | Nombre del producto |
| `sales` | Decimal | Total facturado en la línea (USD) |
| `quantity` | Entero | Unidades vendidas |
| `discount` | Decimal | Descuento aplicado (0 a 0,8) |
| `profit` | Decimal | Ganancia de la línea (USD) |
| `shipping_days` | Entero | Días entre el pedido y el envío |
| `order_year` | Entero | Año del pedido |
| `order_month` | Entero | Mes del pedido (1 a 12) |
| `profit_result` | Texto | Ganancia, Sin ganancia o Pérdida |
| `discount_range` | Texto | Sin descuento, 1% a 20%, 21% a 50% o Más de 50% |

---

## Estructura del repositorio

```
proyecto-01-ventas-superstore/
├── README.md
├── datos/
│   ├── crudos/sample_superstore.csv          → dataset original, sin modificar
│   └── procesados/superstore_limpio.xlsx     → dataset limpio
├── analisis/superstore_analisis.xlsx         → tablas de análisis y conclusiones por pregunta
├── dashboard/
│   ├── superstore_dashboard.pbix             → reporte de Power BI
│   ├── superstore_dashboard.pdf              → reporte exportado
│   └── tema_oscuro_v2.json                   → tema de colores del reporte
└── imagenes/                                 → capturas del dashboard
```
## Contacto 
| Nombre: Alejo Orozco Medina
| Gmail: alejoorozco2026@gmail.com
| Linkedin: https://www.linkedin.com/in/alejo-orozco-medina-aa761130b/
