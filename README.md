# Análisis del ecosistema de aliados de Cashea

Extracción, normalización y análisis de 134 comercios aliados y 27 modelos de teléfono publicados en los canales públicos de Cashea (`cashea.app/tiendas` y `cashea.app/categorias/telefonos`). Trabajo independiente, no solicitado — julio 2026.

**Sin API, sin login, sin credenciales.** Todo el análisis parte de HTML público.

## Resultados clave

| Métrica | Valor |
|---|---|
| Comercios normalizados | 134 |
| Tiendas anunciadas pero no publicadas | 213 (brecha vs. el contador "347" del sitio) |
| Modelos de teléfono con precio | 27 |
| Defectos de calidad de datos documentados | 6 |
| Catálogo en gama económica o alta (polarización) | 88,8% |

## Hallazgos

1. **La red publicada es 2,6 veces menor que la anunciada.** El sitio muestra "Todas (347)" pero el HTML solo contiene 134 fichas — el contador es una etiqueta estática, no un conteo derivado del listado.
2. **Los comercios de compra recurrente (supermercados y farmacias, 32% de la red) son los que menos declaran ciudad** — justo el dato que más importaría para un modelo de riesgo o comportamiento.
3. **La red es Caracas con una cola larga**: 90% de los comercios que declaran ciudad están en Caracas; de la 4ª ciudad en adelante la presencia cae a un dígito.
4. **El catálogo de teléfonos no tiene clase media**: 88,8% de los modelos está en los extremos (bajo $250 o sobre $800); solo 3 de 27 modelos ocupan la banda intermedia.
5. **"Sin interés" es exacto en la cuota, no en el precio.** Si el ticket del aliado es mayor que su precio de contado, el costo real del crédito está en el precio, no en el financiamiento — y es medible SKU por SKU.

Detalle completo, tablas y metodología en [`Cashea-Analisis-Aliados-Portafolio.pdf`](./Cashea-Analisis-Aliados-Portafolio.pdf).

## Método

- **Fuentes:** HTML público de `cashea.app/tiendas` (20 jul 2026) y `cashea.app/categorias/telefonos` (21 jul 2026).
- **Proceso:** parseo del HTML, deduplicación, normalización de categorías y separadores de ciudad, derivación de gama y cobertura, y cálculo de los tres escenarios de cuotas (inicial 60/50/40% + 3 cuotas) — todo en Python (pandas, BeautifulSoup).
- **Calidad de datos:** cada corrección quedó documentada (qué se normalizó y qué se dejó igual, con criterio explícito) en vez de aplicarse en silencio.

## Archivos

- `Cashea-Analisis-Aliados-Portafolio.pdf` — informe completo con hallazgos, tablas y metodología.
- `Cashea_Tiendas_Aliadas.xlsx` — dataset de comercios normalizado.
- `Cashea_Productos_Telefonos.xlsx` — dataset de modelos de teléfono con precio y escenarios de cuotas.

## Limitaciones

El directorio cubre comercios, no productos; la muestra de precios cubre solo teléfonos y solo los modelos publicados en la web (el catálogo completo vive en la app). Los precios son una foto de un día; la comparación contra precio de contado (la métrica central propuesta) requiere una segunda fuente por SKU y no está incluida en este corte.

---
*Análisis independiente elaborado a partir de información pública, sin relación comercial ni acceso a sistemas de Cashea.*
