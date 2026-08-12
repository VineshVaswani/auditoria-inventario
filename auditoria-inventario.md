---
name: auditoria-inventario
description: Audita la rotación de un inventario cruzando el export de ventas con el de stock por sucursal, y entrega un informe HTML con la rotación anual, los quiebres proyectados, el capital sin rotar, el sobrestock y las variantes que no venden porque nunca llegaron al mostrador. Úsala cuando haya que revisar un inventario, saber qué reponer, detectar plata detenida en bodega, decidir qué comprar y qué dejar de comprar, o entender por qué un producto "no se vende" — aunque el usuario solo diga "mira mi stock", "qué compro este mes", "tengo mucha plata en bodega" o "este producto no rota". Funciona con exports de Bsale, Shopify, Defontana, Bsale POS o cualquier CSV/Excel que tenga SKU, cantidad y fecha.
---

# Auditoría de rotación de inventario

Responde la pregunta que ningún reporte de ventas responde solo: **de todo lo que compraste, qué está devolviendo el dinero y qué lo tiene detenido.**

## Qué necesitas del usuario

Dos archivos. Si falta alguno, pídelo antes de correr nada.

**1. Ventas** (CSV o Excel) con al menos: SKU, cantidad, fecha. Ideal si trae producto, variante y costo.
En Bsale: Reportes → Ventas → Reporte dinámico → exportar. Pide el período más largo disponible; menos de 6 meses hace que los cálculos de velocidad sean poco fiables, y debes advertirlo.

**2. Stock actual** (CSV o Excel) con al menos: SKU y stock. Ideal si trae sucursal, costo unitario y precio.
En Bsale: Inventario → Stock actual → todas las sucursales.

## Cómo correrlo

```bash
python scripts/analizar.py \
  --ventas ruta/ventas.csv \
  --stock ruta/stock.xlsx \
  --negocio "Nombre del negocio" \
  --salida informe-inventario.html
```

Opciones:

| Flag | Para qué |
|---|---|
| `--mostrar-montos` | Incluye montos de venta, costo y capital. **Apagado por defecto** — el informe sale con unidades, días y porcentajes. Actívalo solo si el usuario lo pide explícitamente. |
| `--excluir "Línea A,Línea B"` | Saca líneas que distorsionan el análisis: productos recién llegados, líneas descontinuadas, o las que no se venden en ese canal por decisión propia. |
| `--salida` | Ruta del HTML. Por defecto `informe-inventario.html`. |

El script autodetecta los nombres de columna, tolera acentos, resuelve los apóstrofos que Shopify pone delante de los SKU, maneja coma decimal, y encuentra la fila de encabezado cuando el Excel trae filas de filtros arriba.

## Antes de entregar el informe: pregunta esto

Los números salen siempre, pero pueden mentir por razones que solo el dueño conoce. **Pregunta antes de sacar conclusiones:**

1. **¿Hay líneas que llegaron hace menos de 3 meses?** Van a aparecer como "cero ventas" y no significa nada. Excluirlas con `--excluir`.
2. **¿Hay líneas que a propósito no se venden en este canal?** Igual: excluirlas o el informe acusa un problema inexistente.
3. **¿Hay colores con más de un código?** Si el mismo color tiene dos SKU, el nuevo aparece sin historia. El script agrupa por producto + color normalizado para mitigarlo, pero conviene confirmarlo.
4. **Los ceros de stock en una sucursal, ¿son reales o un tema de cómo se registran los traspasos?**

Sin estas respuestas el informe se ve impecable y puede estar equivocado. Preguntar primero es parte del trabajo.

## Qué contiene el informe

**01 · Rotación anual.** Cuántas veces gira el inventario al año, y cuántos días tarda un peso en volver a caja. Referencia: un retail sano gira entre 4 y 6 veces (60 a 90 días). Bajo 2 veces al año hay sobrecompra estructural, y esa suele ser la conclusión más importante de todo el informe.

**02 · Quiebres proyectados.** Variantes que se agotan en 21 días o menos, con fecha estimada, calculadas sobre la velocidad de los últimos 60 días. Son las únicas que están vendiendo *y* a punto de faltar: la reposición prioritaria.

**03 · Sin ventas en el período.** Colores con stock que no vendieron ni una unidad. No los declares muertos antes de leer el punto 05.

**04 · Sobrestock.** Variantes que sí venden pero tienen más de 12 meses de cobertura. Aquí suele estar la mayor parte del capital detenido — más que en el punto 03, y es lo que la gente no mira porque "sí se vende".

**05 · Presencia en el punto de venta.** Compara el porcentaje de variantes que vendieron cero según tengan o no stock en el local principal. Cuando la brecha es grande, el informe lo señala: *el reporte de ventas se está autoconfirmando*. Un producto que no llega al mostrador no vende; como no vende, el informe de rotación lo marca como muerto; como está marcado como muerto, nadie lo repone. Son falsos negativos, y es el hallazgo que ninguna plataforma entrega sola porque requiere cruzar dos fuentes y hacer una pregunta que a nadie se le ocurre hacer.

Requiere stock separado por sucursal. Con una sola ubicación, el bloque se omite.

**06 · Qué hacer.** Acciones concretas derivadas de lo que efectivamente salió, no una lista genérica.

## Lo que este análisis NO puede hacer

Dilo abiertamente si el usuario lo pide, en vez de entregar algo inventado:

- **Estacionalidad.** Necesita dos temporadas completas. Con un año o menos no se puede separar "sube en invierno" de "el negocio creció".
- **Sustitución entre productos.** Requiere saber *cuándo* estuvo quebrado cada SKU. Un archivo de stock es una foto de hoy, no un histórico. Se vuelve posible si el usuario empieza a guardar un snapshot semanal.
- **Predicción de demanda.** El cálculo de quiebre asume que el ritmo de los últimos 60 días se mantiene. No es un pronóstico.

## Al presentar los resultados

Lidera con la rotación: es la métrica que un dueño entiende sin explicación y la que ordena todo lo demás. Los quiebres son urgentes pero chicos; el sobrestock es grande pero lento. Y si el punto 05 muestra brecha, ese es el hallazgo que cambia decisiones, porque significa que los reportes en los que el negocio se venía apoyando estaban sesgados.

Si el usuario va a compartir el informe fuera de su empresa, recuérdale que por defecto no lleva montos, pero sí nombres de productos y volúmenes.
