# Auditorías

Dos auditorías: la de producción (26/09/2026), abajo, y la [del 30/11/2026](#auditoría-del-30112026), al final.

## Auditoría de producción (26/09/2026)

Revisión completa del sistema antes del piloto, hecha como si se entregara al cliente. Cada hallazgo se comprobó ejecutándolo:
- en la app real, con los datos de muestra;
- sobre una base de **3 años simulados** (19,710 ventas, `test/perf/generar.js`).

La sección **Estado** dice qué se corrigió y dónde está la prueba.

### Lo que se verificó y está bien

- **Interfaz y núcleo conectados:**
  - todas las operaciones que pide la interfaz existen y todas las del núcleo se usan;
  - lo que expone el puente de la interfaz (`preload`) tiene quien lo atienda;
  - ningún botón queda sin acción y no hay código a medio hacer.
- **Sin errores de consola:** las pruebas de interfaz recorren todas las pantallas y fallan ante cualquier error.
- **Base de datos:** integridad y claves foráneas correctas. Sobre los 3 años cuadran:
  - existencia con sus movimientos;
  - saldos con sus pagos;
  - totales de venta con sus líneas;
  - efectivo esperado de cada cierre.
  No hay existencias negativas.
- **Permisos:** se comprueban en el núcleo, para cada operación y cada perfil.
- **Validaciones:** cantidades, montos, métodos de pago, descuentos y precios del vendedor.
- **Red, copias, migración, rendimiento y exportación a PDF y CSV:** todo verificado.
- **Datos sensibles:** ningún secreto en el repositorio. El registro de errores no guarda contraseñas ni la clave de red.

### Errores que había que corregir antes de producción

| # | Hallazgo | Evidencia | Estado |
|---|---|---|---|
| 3.1 | Una venta al por mayor de un producto sin precio por mayor salía en **RD$ 0** (y al detalle, con productos viejos en 0) | Venta de total 0 que bajó la existencia | **Corregido (1.2.0):** la venta se rechaza con "… no tiene precio por mayor"; el administrador puede escribir el precio. `test/auditoria.test.js`, `test/ui/auditoria.test.js` |
| 3.2 | Los reportes largos se **cortaban sin avisar** (ventas a 5,000 filas, movimientos a 2,000, flujo e historial a 3,000, cierres a 500) y sus totales salían mal | Ventas de 2024: 5,000 de 6,588, total RD$ 24.7 M en vez de RD$ 32.6 M | **Corregido (1.2.0):** el núcleo devuelve todas las filas. La pantalla muestra las primeras 1,000 con aviso y **Mostrar todas**; totales, CSV, PDF e impresión usan todas. El reporte del año coincide con Contabilidad. El año (6,570 ventas) se pinta en 0.24 s |
| 3.3 | **Anular una compra no devolvía el costo promedio** | Costo 100 → compra a 500 → 300 → anular → seguía en 300 | **Corregido (1.2.0):** vuelve al costo de antes, o se quita lo que aportó la compra si otra lo cambió después ([Reglas, 1](../producto/reglas-de-negocio.md#1-costo-de-cada-gorra-costo-promedio)) |
| 3.4 | **No se podía corregir** un abono, un pago a proveedor ni una entrada, depósito o retiro de caja | Única salida: anular la venta completa | **Corregido (1.2.0):** anulación por el administrador con motivo y movimiento contrario (RF-NUE-11, DT-28) |

### Seguridad

| # | Hallazgo | Estado |
|---|---|---|
| 4.1 | **El vendedor veía el costo de cada venta** en el detalle de un cliente (`customers.get → sales[].cost_total`) | **Corregido (1.2.0).** Una prueba recorre ahora todas las respuestas del vendedor buscando costos y ganancias |
| 4.2 | El vendedor puede registrar un "depósito al banco" que nadie compara con el banco | **Corregido (1.3.0):** **Depósitos por verificar** (Caja). El administrador marca cada depósito **En el banco** o **No llegó**; si no llegó, se descuenta del banco como dinero que salió del negocio. Aviso en el Inicio mientras haya depósitos sin revisar (DT-30) |
| 4.3 | La base y las copias externas no van cifradas (una memoria USB perdida expone los datos) | **Corregido en parte (1.3.0):** la copia externa se puede **proteger con contraseña** (AES-256, DT-35); se cifra en la PC y nunca pasa sin cifrar por la memoria. La base de la PC principal sigue sin cifrar: BitLocker y una cuenta de Windows con contraseña ([Seguridad](seguridad.md)) |
| 4.4 | Instalador y actualizaciones sin firma | **Pendiente del dueño:** certificado (DT-18), verificación en dos pasos en GitHub y proteger `main` |
| 4.5 | La ventana no bloquea la navegación fuera de la app | **Corregido (1.3.0):** ninguna ventana del programa puede ir a otra página ni abrir otra ventana |
| 4.6 | Un nombre que empieza con `=` se ejecuta como fórmula al abrir el CSV en Excel | **Corregido (1.3.0):** a los textos que empiezan con `=`, `+`, `-` o `@` se les antepone `'` |
| 4.7 | Contraseñas de 6 caracteres; las fotos se leen por la red sin sesión (sí con la clave) | **Corregido (1.3.0):** mínimo 8 caracteres al poner o cambiar una contraseña; las fotos piden sesión |

Pruebas: `test/controles.test.js`, `test/backup.test.js`, `test/network.test.js` y `test/ui/controles.test.js`.

### Mejoras

Todas **corregidas en la 1.3.0**. Las decisiones están en [Decisiones](../producto/decisiones.md) (DT-29 a DT-35) y las reglas en [Reglas de negocio](../producto/reglas-de-negocio.md).

| # | Hallazgo | Corrección |
|---|---|---|
| 2.1 | Al abrir la caja con menos de lo contado en el último cierre, no se pide motivo | Si el efectivo inicial no es lo contado al cerrar la última caja de esa PC, se pide el **motivo**. La diferencia queda en la caja, en el historial de cierres y en el historial de movimientos (DT-29) |
| 2.2 | Un producto desactivado con existencia sale del valor del inventario | Sigue contando en las unidades y el valor del inventario; al desactivarlo, la pantalla avisa cuántas unidades quedan (DT-32) |
| 2.3 | Se puede desactivar un cliente con deuda (también el vendedor) y venderle a crédito a un cliente desactivado | Solo el administrador desactiva o reactiva, y no si el cliente debe. A un cliente desactivado no se le vende. Los que ya estaban desactivados con deuda siguen en cuentas por cobrar (DT-31) |
| 2.4 | No hay límite de crédito ni aviso de deuda vencida al vender | **Límite de crédito** por cliente (0 = sin límite) y bloqueo de crédito a quien tiene deuda vencida (se puede apagar en Configuración). El vendedor no puede seguir; el administrador autoriza y queda en el historial (DT-31) |
| 2.5 | Fechas imposibles (`2026-02-31`), gastos con fecha futura y vencimientos anteriores a la venta | Toda fecha debe existir. Gastos, ingresos, aportes, compras, pagos y saldos iniciales no pueden ser futuros; un vencimiento no puede ser anterior a su fecha (DT-33) |
| 2.6 | Los textos largos se cortan sin avisar | Se rechazan con "… es demasiado largo: tiene N caracteres y el máximo es M" (DT-33) |
| 2.7 | Una compra a costo 0 baja el costo promedio sin pedir confirmación | Un costo 0, menor que la mitad o mayor que el doble del costo actual se confirma antes de guardar, y queda en el historial (DT-33) |
| 2.8 | El servidor acepta cualquier categoría de gasto | Solo las categorías de Configuración, también en otros ingresos (DT-33) |
| 2.9 | A 1,100 px de ancho, Gastos, Otros ingresos, Contabilidad y Caja se desbordan a lo ancho | Ninguna pantalla se desborda en la ventana mínima: los paneles laterales bajan debajo de la tabla y las tablas se compactan. Lo verifica una prueba de interfaz |
| 2.10 | El CSV usa comas: correcto con Windows en español de República Dominicana; con otra región, Excel lo muestra en una columna | El CSV usa el separador y los decimales de la **región de Windows de cada PC**. También se puede fijar en Configuración (DT-34) |
| 2.11 | La base no restringe los montos con `CHECK` (solo el núcleo los valida) | Reglas en la propia base (migración 5): montos mayores que cero, importes que cuadran y movimientos de inventario coherentes con la existencia. Si el núcleo dejara pasar un dato imposible, la base lo rechaza |

### Funciones que no existen

- **ITBIS, NCF y RNC del negocio en el recibo.** Quedaron fuera por DT-06; conviene confirmarlo con el contador.
- **Recibo de abono.**
- **Devolución parcial a proveedor** y notas de crédito.
- **Apartados** y saldo a favor del cliente.
- **Factura en PDF o por WhatsApp.**
- **Uso desde celular o tablet** (DP-09).

### Pruebas pendientes (en la tienda)

- Windows 10/11 real, con el antivirus de la tienda.
- Impresora de tickets (58 y 80 mm) y lector de código de barras reales.
- Red y firewall de la tienda.
- Actualizar de 1.2.0 a 1.3.0.
- Restaurar la copia externa en otra PC.
- Cortar la luz a mitad de una venta.
- Revisar el CSV en el Excel del dueño (con la región de Windows de la tienda).
- Restaurar una copia externa protegida con contraseña.
- Probar con el hardware real de la tienda.

Todas están en el [plan del piloto](../piloto/README.md) y la [lista de aceptación](../piloto/aceptacion.md).

## Auditoría del 30/11/2026

Revisión de lo que entró desde la auditoría de producción (versiones 1.4 a 1.9) y del repositorio, sobre `main` (`155094e`). No se cambió nada para auditar: los hallazgos se corrigieron después, en la 1.9.1.

**Lo que se verificó y está bien:**
- **Pruebas:** 108 de lógica, 31 de 33 de interfaz (las 2 que fallaron, abajo) y rendimiento con 3 años de datos: todo por debajo de 1 segundo (lo más lento, el dashboard ejecutivo de 3 años, 0.38 s).
- **Cuadre:** dos simulaciones al azar con dos cajas (administrador y vendedor), con 1,807 ventas en 132 días:
  - también hubo ventas en espera, devoluciones con y sin reingreso, anulaciones de ventas, compras y abonos, apartados, gastos, movimientos y cierres de caja;
  - cuadran la existencia con sus movimientos, lo pagado y el balance de cada venta y compra, lo esperado de cada cierre de caja, las cuentas por cobrar y la contabilidad;
  - las ventas en espera cobradas ya no están en espera;
  - la base queda íntegra y sin claves foráneas rotas.
  Un apartado vencido sigue "activo" hasta que se vende o se cancela, pero ya no aparta: es lo esperado (DT-39).
- **Seguridad:** todo texto que se muestra se escapa; la ventana está aislada (`contextIsolation`, `sandbox`, CSP sin scripts externos, sin navegación); cada operación del núcleo y del proceso principal revisa el perfil; la red sigue cifrada.
- **Actualizaciones:** el programa busca la versión marcada como "última" en GitHub (v1.9.0).

| # | Hallazgo | Estado |
|---|---|---|
| A1 | **El interruptor del CRM (DT-50) no estaba publicado:** la tienda seguía viendo el CRM | **Corregido (1.9.1)** |
| A2 | **No se podía publicar:** una prueba de interfaz pedía ventas "el mes anterior" en la base de muestra (agosto y septiembre de 2026) y falla desde noviembre. El CI corre las pruebas antes de armar el instalador | **Corregido (1.9.1):** la prueba acepta las dos formas de la comparación; las cifras las verifica `test/ejecutivo.test.js` con fechas simuladas |
| A3 | **Electron 44.4.5 con dos avisos de seguridad**, uno alto (certificados eMudhra comprometidos, GHSA-jr5w-w6x2-84p9) y uno moderado (GHSA-x562-297c-g43g) | **Corregido (1.9.1):** Electron 44.11.6 |
| A4 | **Venta en espera con un precio que cambió:** el vendedor no podía cobrarla ("Sólo el administrador puede cambiar el precio") | **Corregido (1.9.1):** el vendedor la retoma con el precio de hoy y un aviso; el administrador conserva el suyo. `test/novedades19.test.js` |
| A5 | **Otro proyecto en el repositorio** (el marcador, `marcador/`): no entra al instalador, pero publica su descarga en las mismas Releases que las actualizaciones. Hoy va marcada "no es la última"; si alguna vez se publicara sin esa marca, las PCs de la tienda dejarían de encontrar actualizaciones | **En curso:** se pasa a su propio repositorio |
| A6 | **`main` sin protección** en un repositorio público | **En curso:** protección de `main` |
| A7 | Instalador sin firma (sin certificado en el CI) | Pendiente del dueño (DT-18), como en la auditoría anterior |
| A8 | La prueba de red entre dos PCs (`test/ui/network.test.js`) falló 2 de 5 veces; repetida, pasa | Abierto: vigilar en el CI |
| A9 | Archivo que sobra en la raíz: `python_barcode-0.16.1-py3-none-any.whl` (228 KB) | Abierto |
| A10 | Avisos en herramientas de compilación (undici, fast-uri, minimatch); no van dentro del programa | Abierto, sin riesgo para la tienda |
