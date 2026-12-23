# Stock PDI — PA Perú

Reporte de stock y movimientos del PDI, centro L003. Sitio estático: no necesita servidor,
base de datos ni cuenta de ningún servicio.

## Qué hay aquí

    index.html        la aplicación completa (~75 KB)
    data/base.json    corte de stock, descripciones de material y reglas de área
    data/mov.json     historial de movimientos, con su área ya calculada
    data/areas.json   órdenes conocidas e histórico de áreas resueltas
    data/padres.json  orden -> ODM padre, del export ZPM010 (columna ODM Padre de movimientos)
    data/historico.json  movimientos del SAP anterior (15.05.2023 – 23.04.2026), congelados
    data/liquidaciones.json  tabla dinámica TD2 de BD_ZPM018_REPORTE (apartado LIQUIDACIONES)
    data/liquidaciones_base.json  Tabla16 completa, base del Excel que exporta LIQUIDACIONES
    .nojekyll         evita que GitHub Pages procese los archivos

La página carga `data/base.json` al abrir. `data/mov.json` (junto con `data/padres.json`) se trae
recién cuando alguien entra a la ventana de movimientos o descarga el Excel, y `data/areas.json`
solo al usar la ingesta.
Por eso el reporte abre rápido por más que crezca el historial.

## Publicar por primera vez

1. Crear un repositorio nuevo en GitHub.
2. Subir estos archivos respetando la carpeta `data/`.
3. En **Settings → Pages**, elegir *Deploy from a branch*, rama `main`, carpeta `/ (root)`, y guardar.
4. Al minuto queda en `https://USUARIO.github.io/REPOSITORIO/`.

## Actualizar el corte

1. Abrir el reporte y pulsar **Modo editor** (clave `PAPERU2026`).
2. En la ventana **Ingesta**, cargar los Excel de SAP: stock, movimientos y el export de
   órdenes IW39.
3. Pulsar **Publicar para todos**.

Con la publicación automática configurada (ver abajo), ese botón sube los tres archivos al
repositorio en un único commit y no hay nada más que hacer. Sin configurar, el mismo botón
descarga `base.json`, `mov.json` y `areas.json` para subirlos a mano a la carpeta `data/`.

GitHub redespliega solo en un minuto. Si el navegador muestra el corte viejo, un refresco
forzado (Ctrl+F5) lo resuelve.

## Publicación automática (opcional, recomendada)

Deja el ciclo en un solo clic. La página commitea a este repositorio usando un token
personal que se pega una vez en la ventana de Ingesta.

1. En GitHub: perfil → **Settings** → **Developer settings** (al final del menú).
2. **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
3. *Repository access*: **Only select repositories** → solo este repositorio.
4. *Permissions → Repository permissions*: **Contents** = **Read and write**. Nada más.
5. Copiar el token y pegarlo en la tarjeta **Publicación automática** de la ingesta, junto
   con usuario, repositorio y rama. **Probar conexión** verifica que funcione antes de usarlo.

Sobre el token, para decidir con criterio:

- Se guarda **solo en el navegador de quien lo pega** (localStorage). No está en el código,
  no viaja al repositorio, no lo ve nadie que abra el sitio.
- Alcance mínimo: escribir archivos en este repositorio y nada más. Si se filtrara, el daño
  posible se limita a este sitio estático.
- Tiene fecha de expiración: al vencer hay que generar uno nuevo y volver a pegarlo.
- Cualquiera que use ese navegador puede publicar. En una computadora compartida conviene
  usar **Borrar token** al terminar.
- Los tres archivos van en **un solo commit**, así el sitio nunca queda con unos datos
  nuevos y otros viejos.

## La columna Área

El reporte calcula el área de cada movimiento, sin fórmulas en Excel:

1. **Por orden.** Se busca la Orden en el export IW39. Su área sale del puesto de trabajo
   responsable; si ese puesto da **PREVENTIVO**, se mira el texto breve de la orden: si
   menciona ULE, COLGAJO, PODA, MENSULA o CRUCETA queda como **ULE**, si no como **CORTE**.
2. **Por documento.** Si el movimiento no tiene orden, o esa orden no está en el IW39, se
   busca el número de documento en el histórico de áreas ya resueltas. Ese histórico lo
   construye el propio reporte: cada vez que resuelve un documento por orden, lo congela.
   Por eso no hay que mantenerlo a mano.
3. **Por texto de cabecera.** Excepciones sueltas, con coincidencia exacta.

Las tres tablas de reglas —puesto de trabajo, palabras de ULE y textos de cabecera— se editan
en la misma ventana de ingesta.

Un movimiento cuya orden todavía no aparece en ningún IW39 queda sin área y se muestra con un
guión. Se resuelve solo en cuanto se suba un IW39 que la incluya: al publicar se recalcula
**todo** el historial, no solo lo nuevo.

## La columna ODM Padre

Cruza la Orden de cada movimiento con el export **ZPM010** (columnas *ODM Padre* y *ODM Hija*),
como un BUSCARV:

- Si la orden es una **ODM hija**, muestra su ODM padre. La fila del ZPM010 sin hija es la propia
  orden padre, que apunta a sí misma.
- **Solo aplica a las ODM que empiezan con 8.** Las demás órdenes, y todo el histórico del SAP
  anterior (otra numeración), muestran **No aplica** — también en el CSV y el Excel.
- Si una ODM 8… no está en ningún ZPM010 cargado, queda con guión.
- Se ve en la tabla de movimientos (también sirve el buscador), en el CSV de lo filtrado y en el
  Excel general. No se guarda dentro de `mov.json`: se calcula al mostrar, así un ZPM010 nuevo
  corrige también los movimientos viejos.
- Se carga en la ingesta, tarjeta **Export ZPM010 · ODM padre**. **Acumula**: agrega las órdenes
  nuevas y actualiza las que cambiaron de padre; las que ya no vienen se conservan.
- `data/padres.json` solo se commitea cuando se carga un ZPM010; publicar stock o movimientos no
  lo toca.

## Reglas de la ingesta

- Se descarta toda fila cuyo código de material empiece con **S** (materiales de servicio),
  en stock y en movimientos.
- El **stock reemplaza**: cada corte pisa al anterior.
- Los **movimientos acumulan**: solo se agregan las filas que aún no están, comparando fila
  completa. Volver a subir el mismo archivo agrega cero.
- No hacen falta tablas dinámicas ni tablas de Excel: basta la hoja con los datos. El
  encabezado se busca en cualquier hoja, dentro de las primeras 30 filas.

## Columnas que deben venir en los Excel

**Stock:** Material · Centro · Almacén · Stock especial · Número de stock especial ·
Unidad medida base · Libre utilización · Valor libre util. (opcional: si el export no la trae,
el stock se carga igual con valor 0 en todas las posiciones y los montos en S/ salen en 0)

**Órdenes (IW39):** Orden · Texto breve · Pto.tbjo.responsable

**ZPM010 (ODM padre):** ODM Padre · ODM Hija

**Movimientos:** Documento material · Fecha contabiliz. · Clase de movimiento · Centro ·
Almacén · Material · Descripción material · Un.medida de entrada · Ctd.en UM entrada ·
Impte.mon.local · Orden · Texto clase de mov. · Nombre del usuario · Referencia ·
Texto cab.documento

Si falta alguna, la ingesta dice cuál y no genera nada.

## Almacén → área

| Almacén | Área |
|---|---|
| C113 | COMERCIAL |
| C313 | COMERCIAL |
| E113 | EMERGENCIA BT/MT/AP |
| F113 | FÍSICO |
| M113 | MTTO BT/MT/AP |
| O113 | OBRAS BT/MT/AP |

## Apartado LIQUIDACIONES

Arriba de todo hay un selector **STOCK-PDI / LIQUIDACIONES**. La página abre siempre en STOCK-PDI.
LIQUIDACIONES muestra la tabla dinámica **TD2** de `BD_ZPM018_REPORTE.xlsx` (SharePoint): suma de
Monto servicio por responsabilidad y estado, frente a jefe responsable y área.
`data/liquidaciones.json` se carga recién al entrar al apartado.

**Filtros.** Sobre la tabla hay un filtro por campo (responsabilidad, estado, jefe responsable, área),
como el de Excel: se marcan varios ítems a la vez y "(Seleccionar todo)" marca o desmarca todos.
La tabla, los totales y las tarjetas se recalculan en la página. Al abrir, los filtros son los de la
TD2 (los ítems que la TD2 oculta llevan la marca "oculto en TD2"); "Filtros de la TD2" vuelve a ellos.
No se guarda nada entre visitas.

**Copiar tabla** copia la tabla como se ve (filtros aplicados, sin los estados de las responsabilidades
plegadas) para pegarla como tabla en Excel, Outlook, Teams o Word. En Excel los montos quedan como
números con formato `#,##0.00`, los jefes combinados sobre sus áreas y los totales en negrita.

**Exportar Excel** descarga un .xlsx con dos hojas: **TD2**, una tabla dinámica de verdad (mismo
diseño tabular, estilo y formato `S/ #,##0.00` que la TD2, con los filtros y plegados de la página), y
**Base**, Tabla16 completa como tabla de Excel (valores; las fórmulas del libro no viajan), que es el
origen de la tabla dinámica. Al habilitar la edición Excel la actualiza desde Base y se puede filtrar,
mover campos o ver el detalle con doble clic. La base sale de `data/liquidaciones_base.json`, que se
descarga recién al exportar.

El JSON trae Tabla16 (la fuente de la TD2) agrupada por esos 4 campos con todos sus ítems, incluidos
los ocultos: `items` (ítems de cada campo en el orden de la TD2), `ocultos` (filtros de la TD2) y
`datos` (`[fila1, fila2, col1, col2, monto]`, con índices de `items`).

Lo publica `publicar_liquidaciones.py` (carpeta BDZPM018_AUTO de la PC de automatización): abre el
libro en solo lectura, actualiza la TD2 en memoria, comprueba que con los filtros de la TD2 cada celda
y el Total general salgan iguales a la TD2, y commitea `liquidaciones.json` y `liquidaciones_base.json`
en un mismo commit. La publicación de stock desde la
página no toca este archivo.

## Advertencias

- **Un sitio en GitHub Pages es público.** Cualquiera con la URL ve los valores de stock,
  sin contraseña, y también puede descargar `data/liquidaciones_base.json` (Tabla16 completa:
  órdenes, contratistas, inspectores y montos). GitHub Pages no admite control de acceso salvo en planes Enterprise, y la
  clave del modo editor solo oculta la ventana de ingesta: no protege los datos.
- La clave del modo editor tampoco autoriza a publicar: sin token, el botón solo descarga
  archivos. Quien tiene el token es quien publica.
- La carga de archivos por la web de GitHub admite hasta **25 MB por archivo**. A unos
  120 bytes por movimiento, eso alcanza para cerca de 200 mil filas de historial. Pasado ese
  punto hay que subir con `git` desde la computadora.
- La página usa SheetJS desde cdnjs para leer y escribir Excel, así que la ingesta y la
  descarga de Excel necesitan internet. Ver el reporte no lo necesita.


## Histórico congelado (SAP anterior)

`data/historico.json` guarda 42,651 movimientos del 15.05.2023 al 23.04.2026, tomados de la
hoja DATA MOV. del Excel «CONTROL DE MATERIALES - PA PERÚ». Son del sistema anterior (centro
EE00, almacén EEMT, códigos de material de 6 dígitos), por eso no se cruzan con el stock actual.

- **Solo lectura.** La ingesta nunca lo lee, lo reemplaza ni lo borra: ni al acumular, ni al
  recalcular áreas, ni con «Reemplazar el historial completo». La publicación automática solo
  commitea `base.json`, `mov.json` y `areas.json`, así que este archivo queda intacto.
  La única forma de cambiarlo es editarlo directamente en el repositorio.
- **Dónde se ve.** Base de movimientos → filtro **Origen**: *Actual*, *Histórico SAP anterior*
  o *Todo*. Las filas históricas van marcadas con **HIST**. El CSV descarga lo filtrado y el
  Excel general suma una hoja «Histórico SAP anterior».
- **Área.** Viene fija de la columna ÁREA del Excel histórico, llevada a las áreas del reporte:
  OBRAS / OBRAS PAN → OBRAS · EBT → EBT · EMT → EMT · ULE → ULE · MP / PREVENTIVO → PREVENTIVO ·
  CONEXIONES / CONEXIONES PAN / MNTO CNX / NORMALIZACIÓN / TOTALIZADOR(ES) / SMART METER → COMERCIAL ·
  OBRAS AP → OBRAS AP. El valor original queda guardado y se ve al pasar el mouse por el área.
  Dos filas de PRUEBA (un consumo y su anulación, neto cero) quedan sin área.
- **Columnas solo del histórico** (lo nuevo no las trae):
  - **Tipo instalación** (Libreto de Medida, Distinta WIN, SAP Estándar, Anulación distinta WIN):
    columna y filtro propios, visibles con Origen = Histórico o Todo.
  - **Referencia + LCL**: la Referencia del Excel absorbe la columna LCL, unidas con « | »
    (ej. `TOTA.SMART-FEBRO | LCL-6300991548`). El LCL numérico va como `LCL-630…`; los textos
    de periodo (ej. `AGOSTO-2024`) quedan tal cual. Se puede buscar un LCL en el buscador.
- **Texto clase de mov.** no existía en el histórico: se derivó de la clase (261 SM para orden,
  262 DM para orden, 221 SM para proyecto).


## Clases de movimiento

Solo cuentan consumos y devoluciones: **261** SM para orden, **262** DM para orden,
**221** SM para proyecto y **222** DM para proyecto. Cualquier otra clase (561 entrada inicial
de stock, 101/102 recepciones, 301/309/311/312/343/641 traslados…) se descarta al leer el
Excel —la ingesta muestra cuántas filas de cada clase quitó—, al cargar el historial publicado
y al publicar. La lista está en `CLASES_OK` dentro de `index.html`.
