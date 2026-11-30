# Objetivos

Hoja de ruta de CAPS Shop hacia producción. El trabajo se hace **por objetivos**:

1. **Un objetivo a la vez**, con meta, entregables y criterio de terminado claros.
2. **Cada objetivo se entrega en uno o más pull requests** revisados. No se une nada con CI en rojo.
3. **Al terminar un objetivo** se actualizan [Requisitos](requisitos.md), [Decisiones](decisiones.md), el manual si cambió algo visible, y el [CHANGELOG](../../CHANGELOG.md).
4. **Las decisiones pendientes** de un objetivo se resuelven **antes** de empezar a programarlo.

## Estado actual (versión 1.9.1)

**Lo que está listo:**
- Todas las funciones pedidas: inventario, compras, ventas, clientes, cuentas, gastos, caja, contabilidad, dashboard, 15 reportes, usuarios e historial ([Requisitos](requisitos.md), 102 de 103 cumplen) y los 9 requisitos nuevos (O5).
- Varias computadoras en red, cada una con su caja (O2), con la red cifrada (O3).
- Pruebas automáticas en cada cambio, en Linux y Windows (O3):
  - 108 de lógica, migración, respaldos, permisos, red, actualizaciones, importación, etiquetas, conteo, publicación, dashboard ejecutivo, modelos, apartados, CRM, Excel, catálogos de productos y las correcciones y controles de la auditoría;
  - 33 de interfaz con la app real;
  - rendimiento con 3 años de datos;
  - el instalador instalado de verdad.
- Registro de errores y **Guardar diagnóstico** (O3).
- Actualizaciones con aviso desde GitHub y copia diaria fuera de la PC, con fotos (O4).
- Interfaz más rápida y moderna (1.8), ventas en espera, Ctrl + K, reposición, alertas y modo oscuro (1.9).
- Guía de soporte y recuperación ([manual 14](../manual/14-soporte-y-recuperacion.md)).
- Todos los hallazgos de la [auditoría de producción](../tecnico/auditoria.md) corregidos (1.2.0 y 1.3.0), salvo la firma del instalador, que depende del dueño.
- Instalador de Windows generado y publicado automáticamente en GitHub.
- **Dashboard ejecutivo** con comparaciones, pronóstico de cierre de mes, salud del inventario y utilidad por producto, marca, categoría y vendedor (1.4.0, [O7](#o7-gestión-avanzada)).
- **Inventario avanzado**: modelos con colores y tallas, apartados con stock disponible y conteo cíclico sugerido (1.5.0).
- **CRM de clientes**: ficha con compras, frecuencia y lo que más compra, segmentos, VIP, etiquetas, notas y cumpleaños (1.6.0).
- **Excel con formato** en todas las exportaciones: la franja de la tienda con el período, montos y fechas como números, totales y filtros (1.6.1, DT-43).
- **Productos con un formulario simple:** marca, modelo y categoría de listas cortas con "+ Crear…", tallas con un clic y existencia por talla; montos con 2 decimales y la rueda del mouse ya no cambia los números. Las actualizaciones se instalan solas, ahora o al cerrar el programa (1.7.0, DT-44 a DT-46).

**Lo que NO está listo para producción:**

| # | Brecha | Consecuencia | Objetivo |
|---|---|---|---|
| 1 | ~~Funciona en una sola computadora~~ **Resuelto en O2**, pendiente de probar en la red real de la tienda | — | O6 |
| 2 | Instalador probado en CI (Windows Server), pero no en Windows 10/11 de escritorio | Podría haber diferencias en la tienda | O6 |
| 3 | Instalador sin firma digital: el CI está listo, falta comprar el certificado (DT-18) | Windows muestra una advertencia al instalar | O4 (decisión del dueño) |
| 4 | ~~Sin actualización automática~~ y ~~respaldos solo en el mismo disco~~ **Resueltos en O4** | — | — |
| 5 | ~~Sin registro de errores~~, ~~rendimiento sin medir~~ e ~~interfaz sin pruebas~~ **Resueltos en O3** | — | — |
| 6 | ~~Brechas funcionales (saldos iniciales, depósitos, ticket directo, etc.)~~ **Resueltas en O5**; falta probar la impresora de tickets real | — | O6 |
| 7 | No se ha usado con datos reales | No hay aceptación del cliente | O6 |

**Detalle técnico:** la etiqueta `v1.0.0` apunta al último commit de la rama de trabajo en lugar del commit de unión en `main`. El código es idéntico. La causa era que la **rama por defecto** del repositorio era la rama de trabajo. El dueño la cambió a `main` el 26/09/2026, y las versiones se crean con destino `main` ([Desarrollo y publicación](../tecnico/desarrollo-y-publicacion.md#publicar-una-versión)).

## Mapa

```mermaid
flowchart LR
  O1[O1 Documentación y especificación] --> O2[O2 Varias computadoras en red]
  O2 --> O3[O3 Calidad para producción]
  O2 --> O5[O5 Brechas funcionales]
  O3 --> O4[O4 Instalación y operación]
  O5 --> O6[O6 Piloto y aceptación]
  O4 --> O6
  O6 --> O7[O7 Gestión avanzada]
```

O2 va primero porque cambia la base de todo el sistema. Hacer O3, O4 u O5 antes obligaría a rehacer parte del trabajo.

---

### O1. Documentación y especificación

**Estado:** hecho (PR #2, 25/09/2026).

**Meta:** que el sistema esté documentado y que esté escrito qué queremos, antes de seguir construyendo.

**Entregables:**
- Manual de uso para el dueño y el vendedor ([docs/manual](../manual/)).
- [Requisitos](requisitos.md) numerados con criterio de aceptación y estado.
- [Reglas de negocio](reglas-de-negocio.md) con ejemplos comprobados.
- Estos objetivos y el registro de [Decisiones](decisiones.md).
- Documentación técnica mínima ([docs/tecnico](../tecnico/)).
- README reorganizado y CHANGELOG.

**Terminado cuando:**
- Cada pantalla y cada mensaje de error del sistema están en el manual.
- Los ejemplos de las reglas coinciden con lo que calcula el sistema.
- Los enlaces funcionan.
- El cliente revisó y aprobó requisitos, objetivos y decisiones pendientes.

**Depende de:** nada.

---

### O2. Varias computadoras en red

**Estado:** hecho (PR #3, 25/09/2026). Decisiones: DT-13, DT-14 y DT-15. Diseño: [Red](../tecnico/red.md).

**Meta:** que dos o más computadoras de la tienda trabajen al mismo tiempo sobre los mismos datos.

**Modelo elegido (DT-13):** una **computadora principal** guarda la base de datos y atiende a las demás por la red local de la tienda. Las otras computadoras usan el mismo programa en modo "conectado a la principal". No necesita internet ni tiene costo mensual.

La base técnica ya ayuda: toda la lógica pasa por un único punto (`src/core/api.js`, tabla de operaciones con permisos). Ese punto se puede exponer por la red sin reescribir las reglas.

**Entregables:**
1. **Documento de diseño** con:
   - el modelo elegido;
   - qué pasa si la principal se apaga o se pierde la red;
   - cómo se configura cada PC;
   - la seguridad en la red.
2. **Base de datos** sin la limitación de la memoria (sql.js), con **migración automática** de los datos de la versión 1.0.0. Se usó `node:sqlite` en modo WAL (DT-16). Solo el proceso de la PC principal toca la base y atiende las operaciones de una en una.
3. **Sesiones por computadora:** cada PC con su usuario y su caja (DT-14).
4. **Pantalla para configurar** "esta PC es la principal" o "conectarse a la principal".
5. **Pruebas con 2 PCs** vendiendo a la vez sobre el mismo producto, sin perder ni duplicar existencias.
6. **Actualización** de este documento, del manual (instalación en varias PCs) y de la documentación técnica.

**Terminado cuando:**
- Dos PCs venden al mismo tiempo y ambas ven la misma existencia, la misma caja y los mismos reportes.
- La migración desde 1.0.0 conserva todos los datos.
- Las pruebas de concurrencia pasan en CI.

**Resultado:**

| Entregable | Dónde |
|---|---|
| 1. Diseño | [Red](../tecnico/red.md) |
| 2. Base y migración | `src/core/db.js`, migración 2 en `schema.js`, `test/migration.test.js` |
| 3. Sesiones y caja por PC | `src/core/api.js`, `services/terminals.js`, `test/terminals.test.js` |
| 4. Pantalla de configuración | **Configurar esta computadora** y **Configuración → Red** ([manual 13](../manual/13-varias-computadoras.md)) |
| 5. Pruebas con 2 PCs | `test/network.test.js`: 40 ventas simultáneas desde 2 PCs en CI. A mano: dos instancias de Electron ([Desarrollo](../tecnico/desarrollo-y-publicacion.md#probar-varias-computadoras-en-una-sola-máquina)) |
| 6. Documentación | Manual 1, 7, 11, 12 y 13; requisitos, reglas, decisiones y documentación técnica |

**Queda para otros objetivos:** regla automática del firewall (O4) y prueba en la red real de la tienda (O6). El cifrado de la red se hizo en O3.

**Depende de:** O1, DT-13, DT-14 y DT-15.

---

### O3. Calidad para producción

**Estado:** hecho (PR #4, 25/09/2026). Decisión: DT-17.

**Resultado:**

| Entregable | Dónde |
|---|---|
| Pruebas de interfaz en CI | `test/ui/`, en Linux y en Windows ([Desarrollo](../tecnico/desarrollo-y-publicacion.md#pruebas)) |
| Registro de errores y diagnóstico | `src/main/log.js`; **Configuración → Soporte** ([manual 11](../manual/11-configuracion-y-respaldos.md)) |
| Pruebas de migración | `test/migration.test.js`: 1.0.0 → actual, migración fallida, base más nueva |
| Pruebas de copia y restauración | `test/backup.test.js` y `test/ui/setup.test.js` |
| Rendimiento con 3 años | 19,710 ventas; todo por debajo de 1 s tras la migración 3 ([Rendimiento](../tecnico/rendimiento.md)) |
| Revisión de seguridad | [Seguridad](../tecnico/seguridad.md): red cifrada, cambio de contraseña exigido en el núcleo, límite de intentos en la principal y prueba de permisos de todas las operaciones |
| Instalación en Windows | CI instala el `.exe`, usa el programa instalado, reinstala encima y desinstala sin perder datos. **Windows 10/11 de escritorio queda para el piloto (O6)** |

**Meta:** detectar los problemas antes que la tienda.

**Entregables:**
- **Pruebas de interfaz automáticas** en CI, que recorren todas las pantallas y los flujos principales (venta, compra, abono, devolución, cierre de caja) en Windows.
- **Registro de errores** en un archivo dentro de la carpeta de datos, con la opción "Guardar diagnóstico" para el soporte.
- **Pruebas de migración** de la base: abrir datos de versiones anteriores.
- **Pruebas de copia y restauración** completas.
- **Prueba de rendimiento** con 3 años de operación simulada (unas 20,000 ventas): cada pantalla en menos de 1 segundo.
- **Revisión de seguridad** de permisos, contraseñas y de la comunicación en red de O2.
- **Primera instalación probada** en Windows 10 y 11 reales.

**Terminado cuando:**
- CI prueba la lógica y la interfaz en cada cambio.
- Existe un registro de errores.
- La prueba de rendimiento cumple el límite.
- El instalador está probado en Windows real.

**Depende de:** O2, para probar la arquitectura definitiva.

---

### O4. Instalación y operación

**Estado:** hecho (PR #5, 26/09/2026), salvo la firma. Decisiones: DT-18, DT-19 y DT-20.

**Resultado:**

| Entregable | Dónde | Estado |
|---|---|---|
| Instalador firmado | CI listo para firmar con los secretos `WIN_CSC_LINK` y `WIN_CSC_KEY_PASSWORD` ([Desarrollo](../tecnico/desarrollo-y-publicacion.md#firma-del-instalador)) | **Pendiente**: el dueño decidió no comprar el certificado todavía (DT-18) |
| Actualización | `src/main/updates.js`: busca en GitHub Releases, avisa al administrador y este instala con un botón. Las PCs con otra versión se actualizan desde la pantalla de entrada (DT-19) | Hecho |
| Respaldos fuera de la PC, con fotos y alerta a los 7 días | Configuración → Copias de seguridad; `backend.js` (`externalBackup`) (DT-20) | Hecho |
| Guía de soporte | [Manual 14: Soporte y recuperación](../manual/14-soporte-y-recuperacion.md) | Hecho |
| Versiones con destino `main` | [Desarrollo y publicación](../tecnico/desarrollo-y-publicacion.md#publicar-una-versión) | Hecho. La **rama por defecto** del repositorio es `main` desde el 26/09/2026 |

**Criterios de terminado que dependen de la tienda:**
- **Sin advertencia de Windows:** requiere el certificado.
- **Una versión nueva se instala en todas las PCs:** se comprobará con la primera versión publicada después de esta.
- **Restaurar la copia externa en una PC nueva:** está probado automáticamente (`test/backup.test.js`, `test/ui/setup.test.js`). En la tienda se hará en el piloto (O6).

**Meta:** instalar, actualizar y respaldar sin depender de un técnico.

**Entregables:**
- **Instalador firmado** con certificado de firma de código (DP-04).
- **Actualización automática** desde GitHub Releases, con aviso al usuario y sin perder datos.
- **Respaldos fuera de la PC**: copia programada a una memoria USB o carpeta en la nube, **incluidas las fotos**, con una alerta si pasan 7 días sin copia externa.
- **Guía de soporte:** cómo recuperar de un respaldo, cómo pasar a otra PC y qué datos pedir cuando algo falla.
- **Versiones siempre con destino `main`** y notas de versión.

**Terminado cuando:**
- Windows no muestra advertencia al instalar.
- Una versión nueva se instala sola en todas las PCs.
- Se restauró con éxito un respaldo externo en una PC nueva.

**Depende de:** O3.

---

### O5. Brechas funcionales

**Estado:** terminado, en revisión (pull request). Decisiones: DT-21, DT-22, DT-23 y DT-24 (se aplicaron las recomendaciones, con permiso del dueño; son revisables).

**Meta:** cerrar lo que falta para la operación diaria real.

| ID | Entregable | Dónde | Estado |
|---|---|---|---|
| RF-NUE-01 | Saldos iniciales de clientes y proveedores | Migración 4 (`opening`); `customers.opening`, `suppliers.opening` | Hecho |
| RF-NUE-02 | Depósito al banco separado del retiro, y flujo de dinero corregido | `finance.cashMovement`; `reports.cashflow` (DT-22) | Hecho |
| RF-NUE-03 | Recibo directo a la impresora de tickets, 58 u 80 mm | `src/main/printer.js`, `impresora.json` de cada PC (DT-23) | Hecho; falta la impresora real (O6) |
| RF-NUE-04 | Etiquetas de código de barras | `src/renderer/js/barcode.js` (Code 128) | Hecho |
| RF-NUE-05 | Importar productos desde Excel o CSV | `src/core/importer.js`, `products.import` | Hecho |
| RF-NUE-06 | Recuperar la contraseña del administrador | `users.recoveryCreate` / `recover` | Hecho |
| RF-NUE-07 | Precio al detalle obligatorio | `products.save` | Hecho |
| RF-NUE-08 | Historial legible | Claves en español en el núcleo y traducción de los registros anteriores | Hecho |
| RF-NUE-09 | Fotos dentro de la copia de seguridad | Hecho en O4 | Hecho |
| DT-21 | Aportes del dueño aparte, sin sumar a la ganancia | Gastos → Aportes del dueño | Hecho |

Pruebas: `test/o5.test.js`, `test/import.test.js` y `test/ui/o5.test.js`.

**Terminado cuando:** cada requisito aprobado está en estado Cumple, con su prueba automática y la página del manual actualizada.

**Depende de:** O2, para no rehacer trabajo.

---

### O6. Piloto en tienda y aceptación

**Estado:** en curso. Lo que se prepara desde el repositorio está hecho; falta el piloto en la tienda, que hacen el dueño y el responsable del sistema. Decisiones: DT-25, DT-26 y DT-27.

**Meta:** que el cliente use el sistema con datos reales y lo acepte formalmente.

| Entregable | Dónde | Estado |
|---|---|---|
| Versión para el piloto | **1.1.0** y **1.2.0** en [Releases](https://github.com/kelvinjose14/CS-SHOP/releases) (DT-26) | Hecho |
| Conteo de inventario para la revisión diaria (RF-NUE-10) | Inventario → **Conteo** ([manual 4.9](../manual/04-inventario.md#49-conteo-de-inventario-administrador)) | Hecho (1.2.0) |
| Plan del piloto: instalación, carga de datos, semana de uso y criterios | [Plan del piloto](../piloto/README.md) | Hecho |
| Capacitación del dueño y del vendedor, con ejercicios comprobados | [Capacitación](../piloto/capacitacion.md) (los números los verifica `test/o6.test.js`) | Hecho |
| Revisión diaria y registro de problemas | [Bitácora](../piloto/bitacora.md) | Hecho |
| Lista de aceptación con todos los requisitos (143) y el acta | [Lista de aceptación](../piloto/aceptacion.md), generada de Requisitos | Hecho |
| **Instalación en las PCs reales y carga de los datos reales** | [Plan, Día 0](../piloto/README.md#día-0-instalación-y-carga-de-datos) | **Pendiente (en la tienda)** |
| **Capacitación** | [Capacitación](../piloto/capacitacion.md) | **Pendiente (en la tienda)** |
| **Una semana de uso real** con revisión diaria | [Bitácora](../piloto/bitacora.md) | **Pendiente (en la tienda)** |
| **Lista de aceptación firmada** | [Acta](../piloto/aceptacion.md#acta-de-aceptación) | **Pendiente (en la tienda)** |

**Terminado cuando:** el cliente firma la aceptación, y el sistema pasa a producción como versión 2.0.0.

**Depende de:** O2, O3, O4 y O5.

---

### O7. Gestión avanzada

**Estado:** en curso. Pedido del dueño el 27/09/2026 (DT-36). Las tres primeras partes se publicaron juntas en la 1.6.0 (29/09/2026). El dueño decidió probarlas en la tienda antes de empezar las compras inteligentes; mientras tanto pidió mejorar el formulario de productos (1.7.0).

**Meta:** que el sistema no solo registre, sino que ayude a decidir: cómo va el negocio contra antes, qué mercancía sobra o falta, quiénes son los mejores clientes y cuánto comprar.

| Versión | Parte | Qué trae | Estado |
|---|---|---|---|
| **1.4.0** | Dashboard ejecutivo (RF-NUE-15, DT-37) | Indicadores comparados con el período anterior y el año anterior (ventas, utilidad, margen, ticket promedio, unidades por venta), pronóstico de cierre de mes, rotación, días de inventario, productos estancados, utilidad por producto, marca, categoría y vendedor. **Categoría** en el producto ([manual 9.1](../manual/09-contabilidad-y-reportes.md#91-dashboard-ejecutivo)) | Publicada en la 1.6.0 (29/09/2026) |
| **1.5.0** | Inventario avanzado (RF-NUE-16 a 18, DT-38 a DT-40) | Modelos con variantes de color y talla (se crean en una cuadrícula; los productos actuales se agrupan solos), apartados con **existencia** y **disponible**, conteo cíclico sugerido. Sin lotes (DT-36) ([manual 4.10](../manual/04-inventario.md#410-productos-con-tallas-administrador), [3.5](../manual/03-ventas.md#35-apartados)) | Publicada en la 1.6.0 (29/09/2026) |
| **1.6.0** | CRM de clientes (RF-NUE-19 a 21, DT-41 y DT-42) | Historial, frecuencia, gasto total, ticket promedio, cumpleaños, VIP automático o manual, etiquetas, notas, segmentos (nuevos, frecuentes, VIP, en riesgo, perdidos) y listas para contactar. El vendedor la ve sin costos ni utilidad ([manual 6.1](../manual/06-clientes-y-cobros.md#61-clientes)) | Publicada (29/09/2026); **apagado de fábrica desde el 29/09/2026 (DT-50)**, se enciende al venderlo |
| **1.7.0** | Productos con catálogos (RF-NUE-16 y 22, DT-45, DT-46) | Formulario simple: marca, modelo y categoría de listas cortas con "+ Crear…", tallas con un clic y existencia por talla, sin colores; montos con 2 decimales como máximo y la rueda del mouse ya no cambia los números; editar agregando o quitando tallas; al vender, elegir la talla con lo disponible. Catálogo en Configuración ([manual 4.2](../manual/04-inventario.md#42-crear-un-producto-administrador)) | Publicada (29/09/2026) |
| **1.8.0** | Interfaz más rápida y profesional (DT-47) | Sistema de diseño, menú contraíble, animaciones cortas, tablas por partes, venta por línea, producto por secciones, esqueletos de carga y estados vacíos ([arquitectura](../tecnico/arquitectura.md#interfaz-diseño-y-rendimiento-18-dt-47)) | Publicada en la 1.9.0 (29/09/2026) |
| **1.9.0** | Vender y reponer más rápido (RF-NUE-23 a 26, DT-48) | Ventas en espera y varios carritos, buscador global con Ctrl + K, reposición según el ritmo de venta con "Crear compra", mercancía sin movimiento (30, 60 y 90 días), la campanita de alertas y el modo oscuro (DT-49) ([manual 3.1](../manual/03-ventas.md#31-hacer-una-venta), [4.6](../manual/04-inventario.md#46-reposición-qué-comprar-y-qué-no-se-mueve-administrador), [2.2](../manual/02-rutina-diaria.md#22-la-pantalla-de-inicio)) | Publicada (29/09/2026) |
| **1.9.1** | Correcciones de la auditoría del 30/11/2026 | CRM apagado de fábrica (DT-50), precio de hoy al retomar una venta en espera, Electron 44.11.6 ([auditoría](../tecnico/auditoria.md#auditoría-del-30112026)) | En revisión |
| 1.10.0 | Mayoristas | Cotizaciones que pasan a venta, precio especial por cliente, favoritos y más atajos en la venta, factura PDF carta | Pendiente |
| Futuro | Compras inteligentes | Tiempo de reposición por proveedor, lo ya pedido en la sugerencia (la sugerencia por ritmo de venta llegó en la 1.9) y orden de compra sugerida por proveedor, que al recibirse se convierte en compra | Pendiente |

Pruebas de la 1.4.0: `test/ejecutivo.test.js`, `test/ui/ejecutivo.test.js` y la [medición de rendimiento](../tecnico/rendimiento.md#resultados-de-la-140-27092026). De la 1.5.0: `test/inventario15.test.js`, `test/ui/inventario15.test.js` y la [medición de la 1.5.0](../tecnico/rendimiento.md#resultados-de-la-150-29092026). De la 1.6.0: `test/crm.test.js` y `test/ui/crm.test.js`.

**Terminado cuando:** las cuatro versiones están publicadas, cada una con sus pruebas, el manual y la aprobación del dueño en la tienda.

**Depende de:** nada de O6 para programarse; conviene que el piloto avance en paralelo.
