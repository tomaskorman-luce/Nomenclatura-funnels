# Estandarización de nombres de funnel — Logitravel

Propuesta para **estandarizar cómo se nombran los pasos del funnel** en todas las líneas de negocio y para **codificar la segmentación** de tests A/B y estudios UX con un formato común.

- **Estado:** primera aproximación aprobada por stakeholders; ahora en fase de detalle (sublíneas, ESC, partners) para implementar en unos meses.
- **Autor:** Tomás Korman (CRO / UX).
- **Presentación online:** https://tomaskorman-luce.github.io/Nomenclatura-funnels/
- **Repositorio:** https://github.com/tomaskorman-luce/Nomenclatura-funnels

---

## 1. El problema

Cada línea de negocio nombra los pasos de su funnel a su manera:

- Los nombres de los trackers no siguen un patrón común (`CRU - 2-Disponibilidad`, `GV - 2-Disponibilidad`, `PAQ - V+H - 1-Disponibilidad`, `TRX - Vuelos - 1-Disponibilidad`, `HOT - 0 - Disponibilidad`…). La misma palabra designa pasos distintos y pasos equivalentes tienen nombres distintos.
- Los nombres que usan los **owners** de cada línea son aún más dispares. Ejemplos:
  - CRU: Searcher, Product, Quote, Price Summary, Checkout, Thank You.
  - GRV: a la configuración le llaman *Booking details* y al presupuesto *Presentación de precio*.
- La sección 02 de la presentación enseña esta situación tal como existe hoy, con el nombre del tracker y, debajo, el nombre del owner (`Owner: …`).

## 2. Por qué estandarizar (5 razones)

1. **Mejor asistencia de IA.** Un vocabulario común permite a la IA interpretar los pasos sin tener que adivinarlos.
2. **Matriz de implementaciones entre líneas.** Los pasos comparables facilitan replicar tests y analizar qué funciona en cada línea.
3. **Consolidación del reporting y los KPIs.** Un mismo código permite definir métricas una sola vez y aplicarlas a todas las líneas.
4. **Comparaciones más fiables.** Cada nombre identifica el mismo momento del funnel en todas las líneas.
5. **Estándar y onboarding.** Un diccionario común facilita mantener el criterio y formar a nuevas personas del equipo.

## 3. La propuesta

### 3.1 Criterio de nombrado: *user-centric*

Los nombres describen **lo que el usuario ve o hace**, no cómo cada línea organiza internamente su proceso. Este criterio aparece en las secciones 03 y 04 de la presentación.

### 3.2 Diccionario de 13 códigos de 3 letras

**Puntos de entrada** (previos al funnel trackeado):

| Código | Nombre | Definición |
|---|---|---|
| HOM | Home | Home del site. Buscador propio y productos destacados; salto directo a PDP posible. |
| CHO | Viajes Chollos | Landing de alto valor y tráfico que redirige directo a fichas de producto (PDP). |

**Pasos del funnel** (ESC pasa a ser el primer paso, como en el pipeline/roadmap de CRO Hub):

| Código | Nombre | Definición | Líneas |
|---|---|---|---|
| ESC | Escaparate | Landing/buscador previo al listado (categoría o campaña). | Todas salvo PAQ_CyE y PAQ_SES; en partners, según líneas contratadas |
| PLP | Listado de resultados | Listado de productos/opciones tras una búsqueda (incluye el searcher de Cruceros). Opcional en CRU/GRV/PAQ (entrada directa a PDP por campañas/orgánico); obligatorio en VUE/HOT. | Todas salvo HOM y CHO |
| PDP | Ficha de producto | Ficha de detalle de un crucero/paquete/hotel concreto. | CRU, GRV, PAQ, HOT, ACT, EPA, DIS (TRP no trackea este paso) |
| CFG | Configuración | Elegir cabina, habitación o fechas dentro de un producto ya abierto. | CRU, GRV, PAQ_CyE, PAQ_SES |
| TRA | Selección de transporte | Elegir vuelo/transporte dentro de un paquete. | PAQ_V+H, PAQ_F+H, PAQ_T+H, DIS |
| XTR | Extras | Complementos o add-ons del paquete. | PAQ_V+H, PAQ_F+H, PAQ_T+H, DIS, EPA |
| PRE | Presupuesto | Resumen o carrito antes de pagar. | CRU, GRV, PAQ, DIS, EPA (TRP, ACT y HOT no trackean este paso) |
| CHK | Checkout | Pago y datos del cliente. | Todas salvo HOM y CHO |
| WAI | Wait | Espera y confirmación tras la intención de pago. Puede derivar en confirmación (Thank You) o en error de pago (Payment error). | Todas salvo HOM y CHO |

> **Actualización (2026-12-01):** HOM y CHO no tienen pasos de funnel. Son línea y página a la vez (`ALL|ALL|HOM|HOM|ALL`) y ya no se asignan a ESC; ver 3.2.2.

**Páginas transversales** (no son pasos del funnel; ver 3.2.1):

| Código | Nombre | Definición | Línea |
|---|---|---|---|
| LOG | Login | Inicio de sesión y registro del usuario. Se puede llegar desde cualquier línea y en cualquier punto del recorrido. | TRV |
| ACC | Mi cuenta | Área personal del usuario (account / my account): datos personales y reservas. | TRV |

Líneas de negocio, en el orden del CSV: **CRU** (Cruceros), **GRV** (Grandes Viajes), **PAQ** (Paquetes), **TRP** (Transportes, con VUE, TRE, TRF, COC y FER), **HOM** (Home), **CHO** (Chollos), **DIS** (Disney), **EPA** (Escapadas), **ACT** (Actividades), **TRV** (Transversales) y **HOT** (Hoteles).

### 3.2.2 Entradas sin funnel: HOM y CHO (sección 03)

HOM y CHO eran las únicas líneas con un solo paso (ESC), y las 7 celdas restantes de la matriz eran «No aplica». Ahora son **páginas de entrada sin funnel**: línea y página a la vez, sin pasos.

- **Segmentación:** `ALL|ALL|HOM|HOM|ALL` y `ALL|ALL|CHO|CHO|ALL`. El tracker no cambia (no lleva página).
- **Sección 03:** en lugar de una matriz de 2 filas × 9 columnas, dos tarjetas («Sin pasos de funnel»). ESC queda solo para el Escaparate de los productos.
- **Eventos (sección 08):** un único evento por página, sin número ni paso: `HOM - Home`, `CHO - Chollos`.
- **Buscador de Home:** se mide en el funnel del producto (PLP en adelante); un test sobre él es un test de `HOM` con una acción como `CLIC - Buscar`.
- **Histórico:** lo registrado como `HOM|ESC` en AB Tasty y el Hub no se renombra; el roadmap lo lee como entrada sin funnel.

### 3.2.1 Transversales (sección 05)

`TRV` agrupa las páginas que cruzan todas las líneas. No tiene sublíneas, y sus páginas **no son pasos del funnel**: no se añaden a la cabecera ESC → PLP → PDP → CFG → TRA → XTR → PRE → CHK → WAI ni a los eventos de funnel (sección 08), así que el funnel sigue en 9 pasos. En la web tienen sección propia (05), con una **grilla de tarjetas** (código, nombre, qué es y código de segmentación) en lugar de una matriz de pasos, y no aparecen en la matriz de la sección 03. En el código, `TRV` no está en `CATALOG` sino en un catálogo aparte, `TRANSVERSALES`: añadir una página transversal nueva es una línea más ahí, y aparece sola en la grilla, en el diccionario (04), en el desplegable de página del constructor (06) y en los contadores. `TRV` sigue siendo una línea válida del campo LINEA.

| Página | Código de segmentación de ejemplo |
|---|---|
| `LOG` Login | `ALL\|ALL\|TRV\|LOG\|ALL` |
| `ACC` Mi cuenta | `ALL\|ALL\|TRV\|ACC\|ALL` |

- **Línea y página van juntas:** estas páginas se usan con la línea `TRV`. `CRU|LOG` no tiene sentido, porque no pertenecen a ninguna línea.
- **Por qué `ACC`:** tres letras como el resto, sin choque con ningún código de línea o página. Descartados `CTA` (mezcla de idiomas), `PER` y `MYA` (menos claros). Se parece a `ACT` (Actividades), pero van en campos distintos (LINEA y PAGINA).
- **La lista puede crecer:** una página transversal nueva se añade en el diccionario y en la sección 05, sin tocar el funnel.

### 3.3 Vista comparativa (sección 03)

Las filas pasan a ser equivalentes columna a columna: ESC → PLP → PDP → CFG → TRA → XTR → PRE → CHK → WAI, con la misma cabecera que el pipeline/roadmap de CRO Hub (https://tomaskorman-luce.github.io/cro-roadmap/). La sección 03 se divide en tres bloques; las celdas vacías indican que esa fila no trackea ese paso.

- **Líneas y sublíneas** (CRU, GRV, PAQ, TRP, HOT, DIS, EPA, ACT; HOT va antes de Disney), con una fila por sublínea. Sublínea principal de PAQ: `PAQ_V+H`; de TRP: `TRP_VUE`. Sublíneas de TRP: `VUE`, `TRE`, `TRF` (Transfers), `COC` (Alquiler coches) y `FER` (Ferries). Disney (azul marino), Escapadas (verde) y Actividades (turquesa) están aquí, con su propio color: son líneas de producto con funnel propio.
- **Entradas** (HOM, CHO), en el orden del CSV, cada una con su propio color (HOM gris, CHO rojo). Son los puntos de entrada de mayor volumen y tráfico, por eso no se agrupan como «menor volumen». `TRV` (Transversales) ya **no está en esta matriz** (desde el 2026-11-04): no tiene pasos de funnel y sus páginas (`LOG`, `ACC`) se describen en la sección 05.
- **Partners** (MEL, AIR, PAW, BAL, ELB): **una fila por línea contratada**, con el funnel de esa línea. Por Aventura tiene dos filas (`PAQ_V+H` y `PAQ_T+H`) y Balearia otras dos (`PAQ_F+H` y `HOT`). En cada fila el partner y la línea son dos píldoras contiguas (`MEL-` y `PAQ_V+H`, con el color de la línea), y debajo del nombre va el nombre de la sublínea. Cada fila usa exactamente los mismos pasos que la misma línea en Logitravel, incluida la marca de PLP opcional en `PAQ_V+H`. Cada partner tiene su propio color (MEL violeta, AIR azul, PAW magenta, BAL turquesa, ELB marrón) para ver de un vistazo qué filas son suyas; Liverpool usa verde. Es una vista informativa: el partner no es línea ni sublínea, se identifica por el prefijo del ID (ver 3.6).
- **Otro negocio: Liverpool (LIV)**, en un bloque aparte. No es partner ni línea de Logitravel; contrata todas las líneas y se muestra la unión de todos los funnels. Su tratamiento en el ID y en el código de segmentación está por definir.

Presentación: todas las filas de estas matrices tienen la misma altura; la etiqueta «Principal» va junto al nombre de la sublínea y la columna de nombres es más ancha para que no se partan textos como «Alquiler coches».

Fuente de datos: `Funnels nombres consolidación - Linea-sublinea-funnel (3).csv` (en Downloads), versión cargada el 2026-10-22. Se respeta su orden de líneas y sublíneas, y sus nombres (`Transfers`, `Alquiler coches`). Cambios respecto a la versión (2): se añade la línea **`TRV` (Transversales)**, `TRP_VUE` deja de tener PRE (ESC, PLP, CHK y WAI, como el resto de TRP) y el orden de las otras líneas pasa a HOM, CHO, DIS, EPA, ACT, TRV. Desde la versión (2), Ferries es sublínea de Transporte (`TRP_FER`).

Puntos del CSV que se muestran tal cual: `HOM` y `CHO` solo tienen ESC (sin CHK ni WAI); `PAQ_CyE` y `PAQ_SES` no tienen ESC; la URL de Ferries sigue con typo en el CSV (`www.logitravelcom/ferries/`), en el HTML está corregida. El CSV revisado ya trae las correcciones que antes se hacían a mano (`PAQ_T+H` como `PAQ_V+H`, PLP y CHK en `TRP_TRE` y `TRP_TRF`, sin WAI en `HOM` y `CHO`).

**Paquetes propios y terceros:** `PAQ_CyE` (Caribe y Exóticos) y `PAQ_SES` (Salidas Especiales) son paquetes de terceros. En la matriz se muestran con «Terceros» en la línea de subtítulo (junto a «Paquetes»). En el selector de línea/sublínea del constructor (sección 05) los terceros cuelgan del grupo `PAQ_TER` y los propios (`PAQ_V+H`, `PAQ_F+H`, `PAQ_T+H`) del grupo `PAQ_OWN`; `PAQ_ALL` incluye los dos. Los grupos no son un funnel ni aparecen en la matriz: son atajos de lista. Elegir un grupo es excluyente con sus sublíneas, y si se marcan todas las sublíneas o los dos grupos el selector los sustituye por `PAQ_ALL`.

### 3.4 Código de segmentación (sección 06)

Formato de 5 elementos separados por `|`:

```
SEGMENTO | DISPOSITIVO | LINEA[_SUBLINEA] | PAGINA | PAIS
```

| Campo | Valores |
|---|---|
| SEGMENTO | ALL, NEW (nuevo), REC (recurrente), IDE (identificado: con sesión iniciada o reconocido sin sesión; es un eje distinto de NEW/REC) |
| DISPOSITIVO | ALL, DES, TAB, MOB, APP (app de Logitravel) |
| LINEA[_SUBLINEA] | ALL; CRU, HOM, CHO, HOT, DIS, EPA, ACT, TRV (solas); `GRV_ALL`, `GRV_COM`, `GRV_CIR`, `GRV_RUT`; `PAQ_ALL`, `PAQ_OWN`, `PAQ_TER`, `PAQ_V+H`, `PAQ_F+H`, `PAQ_T+H`, `PAQ_CyE`, `PAQ_SES`; `TRP_ALL`, `TRP_VUE`, `TRP_TRE`, `TRP_TRF`, `TRP_COC`, `TRP_FER` (los partners no van aquí: ver 3.6) |
| PAGINA | ALL + los 13 códigos del diccionario (los 11 de página y funnel, más `LOG` y `ACC`, que solo se combinan con la línea `TRV`) |
| PAIS | ALL, ES, PT, IT, FR, DE |

Cada campo admite **varios valores separados por coma**. Ejemplo: `NEW|DES,TAB|CRU,PAQ_V+H,F+H|PLP|PT,ES,FR`.

**Sublíneas en el campo LINEA:**

- **Líneas con una sola sublínea o ninguna** (CRU, HOT, DIS, EPA, ACT, HOM, CHO, TRV): solo el código de línea. No admiten `_ALL` (`CRU_ALL` es inválido).
- **Líneas con varias sublíneas** (GRV, PAQ, TRP): nunca van solas. Llevan siempre sufijo: una sublínea (`TRP_VUE`), un grupo (`PAQ_OWN`) o todas (`GRV_ALL`). `GRV`, `PAQ` y `TRP` sueltos son inválidos.
- **Varias sublíneas de una línea:** coma y prefijo una sola vez, p. ej. `PAQ_V+H,F+H`; grupos y sublíneas se pueden mezclar (`PAQ_OWN,CyE`). Con varias líneas: `CRU,PAQ_V+H,F+H,TRP_VUE`.
- **Sin redundancia:** no se combina un código con otro que ya lo incluye (`PAQ_ALL,PAQ_V+H`, `PAQ_OWN,V+H`); el selector lo evita y colapsa a `PAQ_ALL` si se marcan los dos grupos.

**Decisiones de nomenclatura (2026-10-26):**

- **Claridad antes que brevedad.** La sublínea siempre lleva su línea (`TRP_VUE`, nunca `VUE`) y no hay alias (`pack`, `GRB`, `B+H`). El prefijo dice la línea, permite filtrar por `TRP_` y evita choques futuros entre códigos de línea y de sublínea.
- **GRV, PAQ y TRP nunca van solas.** La línea sola no distingue «toda la línea» de «se olvidó la sublínea» y cambiaría de significado si se añade una sublínea. En los datos antiguos `PAQ` valía V+H: un `PAQ` suelto es anterior a esta nomenclatura y no se reinterpreta.
- **`_ALL` = todas las sublíneas de la línea**, solo en GRV, PAQ y TRP. Misma idea que `ALL` en segmento, dispositivo y país. Se escribe siempre, también en GRV (que casi siempre se testea entero), para no tener una excepción que recordar.
- **Paquetes:** grupos `PAQ_OWN` (propios: V+H, F+H, T+H) y `PAQ_TER` (terceros: CyE, SES); `PAQ_ALL` es la suma. Los grupos son atajos de las listas que el campo ya admite.
- **Tres letras en todo código de sublínea y grupo** (`OWN`, `TER`, `ALL`, `VUE`, `COM`…). Descartados: `PRO` (en el negocio es producción) y `PROP` (rompía la regla de tres letras).
- **Trackers:** sublínea concreta (`TRP_VUE`), porque miden un evento real; `_ALL` o grupo solo si el elemento es idéntico en todas. La segmentación de un test sí usa `_ALL` o grupos según el alcance de la variante.
- **Registros antiguos:** no se reinterpretan ni se renombran; la nomenclatura nueva se aplica a lo que se cree desde ahora. Equivalencias: `GV` → `GRV_ALL`, `GV - Combinados` → `GRV_COM`, `PAQ - V+H` → `PAQ_V+H`, `TTOO` → `PAQ_TER`, `TRANS`/`TRX` → `TRP_ALL`, `TRANS - VUE`/`TRX - Vuelos` → `TRP_VUE`.

La sección 06 de la web recoge todo esto: reglas, tabla de valores posibles (generada del mismo catálogo que el selector), decisiones, ejemplos válidos e inválidos y equivalencias antiguas.

La presentación incluye un **constructor interactivo** (desplegables multiselección con botón *Copiar*).

**Por qué añadir un 5º elemento (PAGINA):**

- *Mejor asistencia de IA:* con `ALL|ALL|ALL|PDP|ALL` la pregunta ya lleva incorporada la página; sin ella hay que adivinarla.
- *Vista al vuelo:* se entiende en qué página se ejecutó el test solo leyendo su nombre.
- *Automatización en CRO Hub:* con el código creado mediante selectores, solo hay que rellenar el nombre del test; el resto de campos relacionados se autorrellena a partir de los valores seleccionados.
- *Evita colisiones de nombre:* dos tests simultáneos en la misma línea y dispositivo pero en páginas distintas quedan diferenciados.

### 3.5 Convención de trackers en AB Tasty (sección 07)

El tracker mide una acción dentro de una variante ya montada, por eso **no lleva página, país ni partner** (la campaña ya aporta esa segmentación). Reutiliza los códigos de línea y dispositivo:

```
LINEA[_SUBLINEA] | DISPOSITIVO | ACCION - Nombre
```

Ejemplos: `PAQ_V+H|ALL|CLIC - Copiar promocode`, `CRU|MOB|HOVER - Saldo monedero`, `TRP_VUE|DES|CLIC - Interacción resumen de precios`.

Reglas:

- En GRV, PAQ y TRP el tracker lleva la **sublínea concreta**; `_ALL` o un grupo solo si el elemento es idéntico en todas. La línea sola es inválida.
- El nombre va siempre **hardcodeado** como string literal, nunca concatenado con datos que cambien (precio, código promo).
- `ACCION` no se limita a `CLIC`: también `VIEW`, `HOVER`, etc.
- **Sin dedupe** por defecto: AB Tasty ya separa visitantes de sesiones en su reporting.
- **Sin partner:** el tracker no identifica al partner, ni como prefijo ni en el nombre, porque la campaña ya lo aporta. El partner se identifica solo en el prefijo del ID de la hipótesis (`MEL-0254`); la línea del tracker usa la nomenclatura de funnel (`PAQ_V+H`).

### 3.6 Partners: decidido (prefijo del ID, sin línea PAR)

En el CSV los partners cuelgan de una línea PAR, pero cada partner contrata líneas distintas (paquetes, hoteles, ambas o todas) y su funnel es el de esas líneas. Opciones consideradas:

- **Opción A (descartada): partner como sublínea de PAR** (`PAR_MEL`, `PAR_AIR`, `PAR_PAW`, `PAR_BAL`, `PAR_ELB`, `PAR_LIV`). Encaja con el CSV y con el formato `LINEA[_SUBLINEA]`, sin campos nuevos. Contra: el nombre no dice qué producto se probó; eso lo da PAGINA y la tabla de líneas contratadas.
- **Opción B (descartada): mantener la línea de producto y añadir un campo CANAL** (`LOGI`, `MEL`, `AIR`…). Un test en Melia (`PAQ_V+H`) sería comparable con el mismo test en Logitravel. Contra: sexto campo y cambio de formato.

- **Opción C (la elegida): el partner va en el prefijo del ID de la hipótesis, no en el código de segmentación ni en el nombre.** En CRO Hub el ID hoy es `LOGI-0253`; para un partner sería `MEL-0254` o `PAW-0256`. El prefijo se elige con selector al crear la hipótesis, así que no hay texto libre. El código de segmentación no cambia y su campo LINEA sigue llevando la línea de producto (p. ej. `PAQ_V+H`), de modo que un test en Melia queda como `MEL-0254` con `…|PAQ_V+H|…`. Es lo que buscaba la Opción B (partner y producto por separado) sin añadir un sexto campo. Un texto libre en el nombre (`Melia`, `MEL`, `Meliá`…) no se puede filtrar ni agrupar de forma fiable, por eso se descartó esa vía.

**Opinión:** buena decisión, con cuatro condiciones para que sirva para medir.

1. **Un campo propio derivado del prefijo.** El Hub debe guardar el canal como campo separado al crear la hipótesis, no extraerlo después del texto del ID.
2. **Numeración global.** Los ejemplos (`LOGI-0253` → `MEL-0254` → `PAW-0256`) sugieren una secuencia compartida entre prefijos. Conviene mantenerla, para que el número sea único sin el prefijo y no aparezcan dos `0042`.
3. **Códigos de partner iguales a los del diccionario:** `MEL`, `AIR`, `PAW`, `BAL`, `ELB`, `LIV` (y `LOGI` para Logitravel). En el mensaje se escribió `MELIA`; hay que elegir una forma y mantenerla.
4. **Regla para tests que cruzan canales.** Un ID solo tiene un prefijo. Hace falta decidir qué prefijo lleva un test que corre en Logitravel y en un partner a la vez, o en varios partners que comparten plataforma.

Al replicar un test de Logitravel en un partner (tipo *Iteración* en el Hub) se genera un ID nuevo con el prefijo del partner; la comparación entre canales se hace por línea, página y nombre, no por el ID.

Consecuencia: **`PAR` deja de existir como línea y como valor del campo LINEA**. Un test en un partner usa la nomenclatura de funnel de la línea que contrata (`PAQ_V+H`, `PAQ_F+H`, `HOT`…), igual que en Logitravel, y el partner queda en el prefijo del ID. Las filas de partners de la sección 03 se mantienen solo como vista del funnel heredado; el constructor del HTML ya no ofrece `PAR_xxx`.

Ejemplo: `LOGI-0253` y `MEL-0254` pueden compartir `ALL|DES|PAQ_V+H|PDP|ALL`; solo cambia el prefijo del ID.

Normalización aplicada a la columna "Líneas contratadas" del CSV: `F+H` → `PAQ_F+H`, `PAQ V+H` → `PAQ_V+H`, `HOT` sin cambios.

**Liverpool queda fuera de los partners:** es otro negocio (contrata todas las líneas). Los prefijos de ID `MEL`, `AIR`, `PAW`, `BAL` y `ELB` siguen siendo de partners; qué prefijo y qué código de segmentación lleva Liverpool está pendiente de decidir.

## 4. Decisiones tomadas en la discusión

- Se habla de **"estandarización"** (no "homogeneización") en todo el documento. El nombre de archivo original conserva "homogeneizacion".
- El paso que antes se llamaba *Selección* pasa a ser **CFG – Configuración**.
- El paso que antes era *Confirmación* pasa a ser **WAI – Wait**.
- La sección 02 muestra los nombres de los owners **debajo** de los nombres de tracker existentes.
- Se añade el criterio **user-centric** (no business-centric) en las secciones 03 y 04.
- Las 5 razones de la sección 01 se acortan a **una línea cada una**.
- Flujo de trabajo: se edita en local y se hace push a GitHub solo cuando se pide expresamente.
- **(Fase de detalle)** ESC (escaparate) pasa de punto de entrada a primer paso del funnel, para coincidir con el pipeline/roadmap.
- **(Fase de detalle)** Se añaden sublíneas al código de segmentación (`LINEA[_SUBLINEA]`). Líneas principales: CRU, GRV, PAQ, TRP, HOT; sublíneas principales: `PAQ_V+H` y `TRP_VUE`.
- **(Fase de detalle)** Regla de códigos: un código solo puede repetirse entre campos (LINEA, SUBLÍNEA, PAGINA) si designa lo mismo (`CHO` y `HOM` son línea y página a la vez). Si designa cosas distintas, se renombra. Aplicado: línea Escapadas `ESC` → `EPA` (`ESC` queda para el paso Escaparate); línea Transportes `TRA` → `TRP` (`TRA` queda para el paso Selección de transporte; `TRX` descartado por uso en transaccional); sublínea Transfers `TRA` → `TRF`.
- **(CSV revisado, 2026-10-22)** Ferries deja de ser línea y pasa a sublínea de Transporte (`TRP_FER`). Las filas siguen el orden del CSV y los nombres de sublínea son `Transfers` y `Alquiler coches`.
- **(2026-10-23)** Reorganización de la sección 03: Disney, Escapadas y Actividades pasan al bloque de líneas y sublíneas (junto a CRU, GRV, PAQ, TRP y HOT). El antiguo bloque «Otras líneas, de menor volumen» desaparece, porque HOM y CHO tienen más volumen que DIS/EPA/ACT; ahora se llama «Entradas y transversales» y agrupa HOM, CHO y TRV. En el HTML, el catálogo marca estas tres con `cross: true` (ya no existe `main`).
- **(Fase de detalle)** El partner se registra en el prefijo del ID de la hipótesis en CRO Hub (`LOGI-0253` → `MEL-0254`, `PAW-0256`), elegido con selector al crearla, y no en el nombre libre ni en el código de segmentación (Opción C; ver 3.6). La matriz de la sección 03 muestra los partners con una fila por línea contratada (2026-10-22); Liverpool pasa a un bloque aparte por ser otro negocio, no un partner.

- **(2026-11-04)** Se añaden las páginas transversales `LOG` (Login) y `ACC` (Mi cuenta), ambas con la línea `TRV`. No son pasos del funnel: tienen sección propia en la web (05 · Transversales) y el funnel se mantiene en 9 pasos. `TRV` sale de la matriz de la sección 03 (que queda con HOM y CHO como entradas) y sus páginas se muestran en una grilla de tarjetas, pensada para ir añadiendo más; no genera eventos en la sección 08. Las secciones siguientes se renumeran: segmentación pasa a 06, trackers a 07 y eventos a 08. El diccionario pasa de 11 a 13 códigos.

## 5. Documentos asociados

| Documento | Ubicación | Para qué sirve |
|---|---|---|
| Presentación HTML (autocontenida) | `web/index.html` en esta carpeta · original de trabajo en `Downloads/funnel-naming-proposal/propuesta-homogeneizacion-funnels.html` | Documento de la propuesta (secciones 01–08). Es un único archivo, se abre en el navegador. |
| Presentación publicada | https://tomaskorman-luce.github.io/Nomenclatura-funnels/ | Versión pública vía GitHub Pages (rama `main`, raíz). |
| Repositorio GitHub | https://github.com/tomaskorman-luce/Nomenclatura-funnels | Contiene solo `index.html` (el nombre que exige GitHub Pages). |
| Fuente única para las skills | `.claude/skills/_nomenclatura/nomenclatura.md` | Códigos de línea, sublínea, dispositivo y paso, más la tabla de equivalencias con los códigos antiguos. **Si cambia la nomenclatura, se actualiza solo este fichero.** Lo referencian `cro-configuracion-wingify` (trackers `TRP_VUE\|DES\|CLIC - …`), `cro-test-analyzer`, `cro-hipotesis-ab` y `cro-newsletter`. Integrado el 2026-10-26. |

### Editor local (solo en localhost)

La presentación incluye un editor de texto en la página (contenteditable + botón para copiar el HTML resultante). Solo se activa en `localhost` / `127.0.0.1` / `file://`; en la URL pública está inactivo. Para el servidor de vista previa local existe la configuración `funnel-proposal` en `.claude/launch.json` (python `http.server` en el puerto 8791 sirviendo la carpeta de Downloads).

## 6. Siguiente paso

~~Integrar el diccionario de códigos y la convención de nombres en la skill `cro-configuracion-wingify`~~ (hecho el 2026-10-26: `SKILL.md`, sección «Trackers», y `_nomenclatura/nomenclatura.md` como fuente única compartida por las skills). La skill usa `DES`/`TAB`/`MOB` como dispositivo, `TRP_VUE` para vuelos y ya no usa `PART_xx`, `DESK` ni `TRANS`.

## 7. Puntos abiertos

- **Partnerships:** decidido que el partner va en el prefijo del ID (Opción C, ver 3.6). Liverpool ya no cuenta como partner (es otro negocio): falta decidir su prefijo de ID y cómo se codifica en la segmentación. Falta (1) fijar la numeración global y los códigos de prefijo (`MEL`, `AIR`, `PAW`, `BAL`, `ELB`, `LOGI`), (2) la regla para tests que cruzan canales y (3) migrar el tracker real `PART_AE|ALL|CLIC - Copiar promocode` de la cuenta de AB Tasty a la nomenclatura de funnel (la skill ya avisa de que es un tracker antiguo y no lo renombra sola); el ejemplo de la sección 06 ya se sustituyó por `PAQ_V+H|ALL|CLIC - Copiar promocode`.
- **CSV (3) ya cargado** (2026-10-22). `TRV` (Transversales) ya tiene definición y sección propia (05) con `LOG` y `ACC` (2026-11-04). `TRV` ya no está en la matriz de la sección 03 (decidido el 2026-11-04) y la sección 08 no genera eventos para ella. Queda por listar el resto de páginas transversales que existan. `TRV` tampoco aparece aún en la sección 02. Quedan por confirmar los puntos de 3.3 (`HOM`/`CHO` sin CHK/WAI, `PAQ_CyE`/`PAQ_SES` sin ESC) y las sublíneas de Escapadas, Disney y las líneas menores.
- **Sección 02 («Los funnels hoy»)** sigue mostrando solo las 5 líneas originales con sus nombres de tracker; no se ha ampliado a sublíneas.
- **Push hecho el 2026-10-22** (commit `2a7d9ee` en `main`): `index.html` publicado con el CSV (3), TRV, partners por línea y Liverpool aparte. El README no se sube al repositorio. Segundo push el 2026-10-22: colores propios por partner y por línea de «Otras líneas» en la sección 03.
- **Push hecho el 2026-10-23** (commit `8b3cb44` en `main`): reorganización de la sección 03 (DIS/EPA/ACT dentro de líneas y sublíneas, HOT antes de DIS; bloque «Entradas y transversales» con HOM, CHO y TRV) y partners con dos píldoras (partner + línea).
- **Próximos pasos (anotado el 2026-10-21):**
  1. ~~Cargar el CSV revisado~~ (hecho el 2026-10-22 en `web/index.html` y este README). Nota: el CSV sigue usando `ESC`/`TRA` como códigos de línea en la fuente original; el HTML mantiene los renombrados (`EPA`, `TRP`, `TRF`).
  2. **Revisión** del HTML y del README por parte de Tomás.
  3. Solo tras esa revisión, **push** a GitHub (`index.html` en la raíz del repositorio, rama `main`), cuando se pida expresamente.
  4. ~~`PAQ` = paquetes propios, sin terceros~~ (sustituido el 2026-10-26): `PAQ` solo ya no existe como código; ahora `PAQ_OWN` (propios), `PAQ_TER` (terceros) y `PAQ_ALL`. Aplicado en `web/index.html` y en este README (ver 3.4). Pendiente solo: revisar si algún test ya publicado con `PAQ` se lanzó sobre CyE/SES y anotarlo; los registros antiguos no se reinterpretan.
  5. ~~Push de la sección 05 ampliada~~ (hecho el 2026-10-26, commit `19a445b` en `main`): GRV/PAQ/TRP con sufijo, `_ALL`, `PAQ_OWN`/`PAQ_TER`, reglas, ejemplos y equivalencias. Verificado en la URL pública. La copia de `Downloads/funnel-naming-proposal` sigue desactualizada.

- **WAI (resuelto):** definición unificada en el diccionario y en el tooltip: espera y confirmación tras la intención de pago, que puede derivar en confirmación (Thank You) o en error de pago (Payment error). Pendiente de push a GitHub.
- El editor local no se ha verificado visualmente en la vista previa de la app (las herramientas de navegador no estaban disponibles); el botón de copiar tiene un fallback añadido que no ha sido reconfirmado.
- El archivo y la URL de trabajo aún conservan "homogeneizacion" en el nombre.
- Mantener sincronizadas las copias (Downloads, `web/index.html`, repositorio): ahora mismo son idénticas.
