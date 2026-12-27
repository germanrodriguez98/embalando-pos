# Manual de Usuario — Embalando POS

| Campo | Detalle |
|---|---|
| Producto | Embalando POS (POS, Stock y Depósito) |
| Versión documentada | `v3.11` |
| Modalidad | Aplicación web estática (HTTPS) con sincronización opcional en nube |
| Dirección de producción | `https://germanrodriguez98.github.io/embalando-pos/` |
| Audiencia | Dueño / Administrador, personal de ventas y personal de depósito |

---

## 1. Descripción general y roles

Embalando POS es un sistema de punto de venta, gestión de catálogo, control de stock y coordinación interna entre mostrador y depósito. Funciona desde el navegador en PC, notebook, tablet o celular, y sincroniza los datos entre dispositivos cuando se vincula a Supabase.

El sistema opera con **tres perfiles diferenciados**:

| Rol | Alcance principal |
|---|---|
| **Administrador (`admin`)** | Control total: Resumen, Catálogo, Caja, Configuración, Usuarios, Seguridad (Token privado), Supabase, Importador de Facturas (foto/PDF) y acceso temporal al Modo Vendedor. |
| **Vendedor (`vendedor`)** | Consulta de catálogo, búsqueda y escáner por cámara, armado de carrito con descuentos en efectivo, emisión de tickets (`80mm` / `A4`), envío por WhatsApp, pedidos al depósito, seguimiento en **Mis Pedidos** y **Mi Perfil**. |
| **Depósito (`deposito`)** | Recepción de pedidos en tiempo real con alerta sonora, marcado de pedidos como **Preparado** y gestión de **Mi Perfil**. |

La aplicación no incluye cuentas de prueba ni contraseñas predeterminadas. Todas las cuentas reales son administradas por el dueño del comercio.

---

## 2. Primer ingreso y conexión de dispositivos

### 2.1. Configuración inicial (base nueva sin usuarios)

Cuando el sistema se abre por primera vez sobre una base vacía:

1. En la pantalla inicial, complete los datos del **primer Administrador** (usuario, contraseña de al menos 6 caracteres y número de WhatsApp opcional para recuperación).
2. No es obligatorio definir el **Token privado de Administrador** en ese momento; se puede activar luego dentro de la sesión desde **Mi Perfil** o **Configuración -> Seguridad**.
3. Al confirmar, el sistema inicia sesión directamente como Administrador.

### 2.2. Vincular un celular o PC adicional

En un equipo nuevo donde todavía no se descargaron los datos de la nube:

1. Abra la URL HTTPS del sistema.
2. En la pantalla de ingreso, toque **Conectar / sincronizar con Supabase**.
3. Pegue la **Supabase URL** (ejemplo: `https://xxxxxxxxxxxx.supabase.co`, sin `/rest/v1/` ni barra final) y la clave pública (**anon** o **publishable** según configuración).
4. Confirme la descarga para traer los usuarios, catálogo, stock y pedidos existentes.
5. Inicie sesión con el usuario y contraseña correspondientes.

### 2.3. Diagnóstico de acceso

Si un dispositivo no permite ingresar o muestra errores de configuración, toque la opción **¿No te deja entrar o crear Admin? Ver diagnóstico** en la pantalla de ingreso. El panel **Diagnóstico de Acceso (v3.11)** informa:

- Versión exacta cargada en el navegador (permite comprobar si quedó cacheada una copia vieja; en PC se fuerza recarga con `Ctrl + Shift + R`).
- Cantidad de cuentas de Administrador registradas.
- Estado de activación del Token privado.
- Últimos errores técnicos capturados.
- Sentencia SQL de recuperación para reiniciar únicamente usuarios y token en Supabase sin eliminar catálogo, imágenes, ventas ni pedidos.

---

## 3. Mi Perfil, Token privado y recuperación por WhatsApp

### 3.1. Editar Mi Perfil

Todos los roles cuentan con acceso a su propio perfil:

- **Desde la barra superior:** toque el botón con su nombre de usuario y rol.
- **En Vendedor y Depósito:** también existe la pestaña dedicada **Mi Perfil**.

Desde allí cada usuario puede actualizar su nombre de usuario, registrar o modificar su **WhatsApp de recuperación** y cambiar su contraseña.

### 3.2. Token privado de Administrador

El Token privado evita que terceros creen nuevas cuentas con rol de Administrador. El token público legado utilizado en versiones anteriores fue eliminado y se encuentra bloqueado.

Para configurarlo:

1. Ingrese como **Administrador**.
2. Abra **Mi Perfil** o diríjase a **Configuración -> Seguridad y Token Privado de Admin**.
3. Ingrese y repita un token personal de al menos **6 caracteres** y guarde los cambios.
4. Desde ese mismo apartado puede modificarlo o revocarlo en cualquier momento.

Una vez activo el token, toda alta de un nuevo Administrador requiere ingresarlo.

### 3.3. Recuperación de usuario o contraseña por WhatsApp

En la pantalla de ingreso, seleccione **¿Olvidaste tu usuario o contraseña?**.

- **Empleados (`vendedor` / `deposito`):**
  1. Solicitan la recuperación mediante un mensaje dirigido al WhatsApp configurado del Administrador (teléfono de recuperación o teléfono del comercio).
  2. El Administrador accede a **Configuración -> Usuarios** y puede reenviarle el nombre de usuario exacto por WhatsApp o generar un **código temporal de 6 dígitos**.
  3. El código tiene un solo uso, vence a los **15 minutos** y admite hasta **5 intentos**.
  4. El usuario ingresa el código recibido y define su nueva contraseña.

- **Administrador con Token privado activo:**
  - Puede consultar su usuario o restablecer su contraseña directamente desde el mismo modal de recuperación validando su Token privado.

---

## 4. Guía del Administrador

La barra superior muestra el indicador de estado de nube, el acceso al perfil, **Sonido ON/OFF**, cambio de **tema claro/oscuro** y **Salir**. Dentro del panel principal se encuentran las pestañas: **Resumen**, **Catálogo**, **Caja**, **Configuración**, el acceso rápido **Modo Vendedor**, **Sync** y **Cargar Factura**.

### 4.1. Resumen

Panel general con indicadores operativos del comercio, movimientos y seguimiento de la actividad registrada.

### 4.2. Catálogo

Permite crear, editar, filtrar y consultar productos:

- Búsqueda insensible a tildes y mayúsculas.
- Las fotografías se muestran completas (sin recorte ni zoom excesivo) tanto en el catálogo como en la vista previa del editor.
- Soporta valores reales de `stock mínimo = 0` e `IVA = 0%` (sin reemplazarlos por valores predeterminados).
- Permite abrir el importador directamente desde **Factura (Foto/PDF)**.

### 4.3. Caja

Registro y control de movimientos de caja e historial de ventas.

### 4.4. Configuración

Incluye los siguientes bloques:

- **Datos del Comercio:** nombre, dirección, teléfono, moneda (`$`) y teléfono de recuperación.
- **Utilidades de base:** **Restaurar artículos base**, **Exportar JSON** e **Importar JSON**.
- **Seguridad y Token Privado de Admin:** activación/cambio/revocación del token, opción para cifrar masivamente contraseñas antiguas (si aparece el aviso correspondiente) y control de auto-registro de empleados (desactivado por defecto).
- **Gestión de Usuarios:** alta, edición, eliminación con confirmación, columna de WhatsApp, envío de usuario por WhatsApp (**Usuario WA**) y generación de código temporal (**Código WA**).
- **Base de Datos en la Nube (Supabase):**
  - Campos para **Supabase URL** y **Supabase anon key** (o publishable key).
  - **Guardar y Sincronizar Nube:** sube el estado local actual y activa la sincronización.
  - **Descargar desde Nube:** reemplaza/fusiona localmente con los datos existentes en Supabase (recomendado al conectar un equipo secundario por primera vez).
  - **Probar conexión** (verificación de conectividad con la tabla remota).
  - Interruptor de **Auto-Sync**.

### 4.5. Modo Vendedor

Permite al Administrador pasar temporalmente a la vista operativa de ventas para atender mostrador o verificar precios/pedidos, y regresar al panel administrativo sin cerrar sesión.

---

## 5. Importador Inteligente de Facturas (Foto / PDF)

Esta herramienta es exclusiva del **Administrador** (no aparece en Vendedor, Depósito ni en Modo Vendedor). Se abre desde **Cargar Factura** o desde **Factura (Foto/PDF)** en Catálogo.

### 5.1. Pestaña 1 — Cargar y analizar

Admite facturas AFIP/ARCA tipos A, B y C (digitales o escaneadas), presupuestos y remitos:

- **Sacar foto:** abre la cámara del dispositivo móvil.
- **Subir imagen:** admite JPG, PNG, WEBP, BMP, GIF o HEIC.
- **Subir PDF:** extrae texto conservando columnas (hasta 6 páginas). Si el PDF no posee capa de texto (escaneado), ejecuta reconocimiento óptico (OCR) automáticamente sobre cada página.
- **Arrastrar y soltar:** permite soltar archivos sobre el recuadro de carga.
- **Cargar ítems manualmente:** abre la tabla vacía para carga directa.

Opciones de lectura:

- **Alto contraste OCR (activado por defecto):** mejora el reconocimiento en fotos de papel o tinta térmica.
- **Agregar a la tabla actual:** añade los artículos detectados sin borrar filas ya cargadas.
- **Rotar 90 grados** y **Re-leer imagen (OCR):** disponibles tras cargar una imagen torcida o de lado.
- **Modo de lectura externa opcional (API Key propia):** desplegable pensado para fotos arrugadas o con mala luz. Permite ingresar una clave propia de Google AI Studio (`gemini-2.5-flash` o `gemini-2.0-flash`), que se almacena únicamente en el navegador local y nunca se sincroniza a Supabase. Sin clave, el sistema opera normalmente con los motores gratuitos PDF.js y Tesseract.js.
- **Editor de texto detectado:** muestra el texto extraído para corregir cifras manualmente o pegar tablas desde Excel, PDF o WhatsApp y pulsar **Analizar texto y cargar precios**.

### 5.2. Pestaña 2 — Revisar precios y stock

Al finalizar el análisis se muestran etiquetas resumen de lo detectado y, si corresponde, una **alerta de factura duplicada** al coincidir proveedor y número de comprobante con el historial.

#### Datos del comprobante
- **Proveedor**, **N. de Factura / Remito**, **Fecha** y **Tipo detectado** (`Factura A`, `Factura B`, `Factura C`, etc.).

#### Reglas de cálculo de Costo Real y Precio Final
Cualquier ajuste recalcula la tabla en tiempo real sin perder el foco del campo editado:

| Parámetro | Opciones y efecto |
|---|---|
| **Moneda factura** | `ARS` (pesos) o `USD` (dólares). |
| **Cotización USD -> ARS** | Ingreso manual o botones **Of.** / **Blue** para consultar cotización actualizada en línea. |
| **Condición de IVA** | `Sin IVA (Neto / Fact. A)` suma la alícuota; `Con IVA incluido (Fact. B/C)` mantiene el importe tal como viene. |
| **Alícuota IVA (%)** | `21%`, `10,5%`, `27%` o `0%`. |
| **Dto. proveedor global (%)** | Descuento simple (`10`) o en cascada (`10+5`, equivalente a `-14,5%` efectivo). |
| **Percepciones / IIBB (%)** | Porcentaje adicional aplicado al costo de mercadería. |
| **Flete / Envío** | Importe en `ARS` o `USD`, con casilla **Flete ya incluye IVA**. El parser separa automáticamente renglones de flete/envío/transporte para no mezclarlos con artículos. |
| **Prorrateo del flete** | *Proporcional al valor ($)*, *Por unidad comprada*, *Partes iguales por ítem* o *No sumar al costo*. |
| **Fórmula ganancia** | *Sobre costo (Markup)* o *Sobre venta (Margen)*. |
| **Ganancia general (%)** | Porcentaje por defecto con botón **Aplicar** para trasladarlo a todas las filas. |
| **Redondeo de precio** | Paso exacto (`$1`), `$5`, `$10`, `$50`, `$100`, `$500` o `$1.000`. |
| **Dirección redondeo** | *Al más cercano*, *Hacia arriba (cuida margen)* o *Hacia abajo*. Muestra ejemplo en vivo (por ejemplo: `$1.556 -> $1.560`). |

#### Revisión y edición por artículo
- **Inc.:** marca si la fila ingresa o se omite.
- **Artículo / Código / Vincular catálogo:** busca coincidencias automáticamente por SKU/código o nombre. Permite elegir entre **Crear artículo nuevo** o vincular a un producto existente.
- **Stock (+ Cant. x Pack):** permite ingresar bultos/packs (por ejemplo `2 x 12 = +24 u`) y seleccionar entre **Sumar** al stock actual o **Fijar** stock absoluto.
- **Precio Fact. / Dto. %:** importe unitario original en la moneda de la factura y descuento puntual por ítem (admite cascada, por ejemplo `5+3`).
- **Costo Final u. (ARS):** costo unitario real calculado con el desglose de factores aplicados.
- **% Gan.:** porcentaje de ganancia editable individualmente por fila.
- **Precio Final (Editable):** campo resaltado en verde cuando usa cálculo automático. Al editarlo manualmente se resalta en **ámbar** y aparece el botón de reinicio para volver al precio automático. También hay un botón superior (**Quitar precios manuales**) para restablecer todas las filas.
- **Comparativa:** indica **Nuevo** o la variación porcentual frente al precio de venta vigente.
- **Act. $:** define si al confirmar se actualiza el precio de venta del producto vinculado o solo su stock y costo.

Acciones adicionales: **Agregar artículo**, **Marcar todos**, **Desmarcar** y filtro rápido por texto (**Filtrar ítems...**).

#### Confirmación
La barra inferior totaliza ítems activos, unidades a ingresar, mercadería con IVA, flete + gastos, costo total real, venta proyectada y ganancia estimada. Al pulsar **Cargar al Catálogo y Stock** se muestra una franja de resumen y, al confirmar, se crean/actualizan los productos, se registra la factura en el historial y se sincronizan los cambios.

### 5.3. Pestaña 3 — Historial

Lista las facturas importadas (conservando hasta los últimos 120 registros) con detalle desplegable de stock anterior/nuevo, costo unitario y precio final por ítem (identificando cuáles fueron editados manualmente). Incluye botón **Exportar CSV** compatible con Excel.

---

## 6. Guía del Vendedor

### 6.1. Venta, carrito y tickets

1. Localice artículos por nombre, código o categoría (la búsqueda ignora tildes) o utilizando el **escáner por cámara**.
2. En cada tarjeta de producto se muestran dos botones anchos y diferenciados:
   - **+ Carrito:** agrega el artículo a la venta actual.
   - **Pedir depósito:** envía un pedido de reposición o preparación directamente al área de depósito.
3. En el carrito, aplique las condiciones de venta/descuentos en efectivo disponibles y confirme la operación.
4. Al finalizar se genera el comprobante imprimible en formato **ticket térmico `80mm`** o **hoja `A4`**, con opción de enviarlo por **WhatsApp** (el campo de teléfono es editable en el momento).

### 6.2. Escáner por cámara y coincidencia visual

- Al abrir el escáner, el recuadro guía se adapta al formato real del video para evitar recortes.
- El sistema compara visualmente el artículo enfocado contra las fotos del catálogo y filtra únicamente los resultados realmente similares (en lugar de mostrar todo el listado).
- Si la iluminación es deficiente y se desea inspeccionar manualmente el resto de productos, utilice el botón desplegable adicional bajo los resultados.
- Desde cada coincidencia también se puede agregar al carrito o tocar **Pedir depósito**.

### 6.3. Seguimiento de pedidos

En la pestaña **Mis Pedidos** el vendedor consulta el estado de las solicitudes enviadas. Cuando el depósito marca un pedido como **Preparado**, la pantalla del vendedor recibe el aviso automáticamente tras la sincronización.

---

## 7. Guía de Depósito

1. Inicie sesión con una cuenta de rol **Depósito**.
2. **Habilitar sonido y notificaciones:** en navegadores móviles el audio requiere una interacción inicial. Al ingresar, toque una vez la pantalla o pulse **Probar PedidosYa** para confirmar y desbloquear la alerta sonora. Si corresponde, habilite los permisos de notificación del dispositivo.
3. Cuando un vendedor envía un pedido, aparece en la lista en tiempo real y se reproduce la alerta sonora.
4. Al completar la preparación física, marque el pedido como **Preparado** para notificar al vendedor.
5. Para editar contraseña o WhatsApp de recuperación, acceda a **Mi Perfil**.

---

## 8. Sincronización en la nube y uso diario

El indicador en la barra superior refleja el estado actual:

| Estado del badge | Significado |
|---|---|
| **Local** | Todavía no hay credenciales de Supabase configuradas; los datos viven solo en el equipo. |
| **Auto-Sync OK** | Conectado y sincronizado con Supabase. |
| **Pendiente** | Existen cambios locales aguardando subida. |
| **Offline** | Sin conexión a internet; el trabajo continúa localmente y se sincronizará al reconectar. |
| **Error nube** | Fallo HTTP o de permisos en la consulta a Supabase. |

- Al tocar el badge o el botón **Sync**, se fuerza una sincronización inmediata.
- Con **Auto-Sync** activo, el sistema verifica cambios remotos cada pocos segundos y sube automáticamente las modificaciones tras una breve pausa.

---

## 9. Instalación en PC / celular y app Android de Depósito

### Instalación como acceso directo (PWA / navegador)
- **Windows / Mac (Chrome o Edge):** abra la URL HTTPS -> menú de tres puntos -> **Instalar Embalando**.
- **Android (Chrome):** abra la URL HTTPS -> menú de tres puntos -> **Instalar aplicación** o **Agregar a la pantalla principal**.
- **iPhone / iPad (Safari):** abra la URL HTTPS -> **Compartir** -> **Agregar a inicio**.

### Envoltorio Android opcional (solo para Depósito)
Para un dispositivo Android dedicado al depósito que requiera notificaciones locales nativas, el proyecto contempla una configuración de **Capacitor** (`capacitor.config.json`) que apunta a la URL HTTPS publicada. Requiere Node.js, Android Studio y configurar `server.url` con la dirección real de publicación.

---

## 10. Solución de problemas frecuentes

| Problema | Causa probable | Qué hacer |
|---|---|---|
| **Error nube HTTP 404** | URL con `/rest/v1/` agregado o tabla `embalando_state` inexistente. | Dejar la URL exactamente como `https://tu-proyecto.supabase.co` (sin barra final ni `/rest/v1/`). Ejecutar `supabase_embalando_completo.sql` en el SQL Editor de Supabase. |
| **Error nube HTTP 401** | Clave inválida o no compatible con el encabezado enviado. | Revisar que no haya espacios al inicio o final de la clave. En Supabase -> **Project Settings -> API Keys**, utilizar la clave pública correcta (`anon` o `publishable` según corresponda). |
| **Error nube HTTP 403** | Permisos o políticas RLS bloqueando lectura/escritura. | Ejecutar nuevamente `supabase_embalando_completo.sql` en Supabase y verificar `Success`. |
| **No abre la cámara** | Acceso por HTTP no seguro o permiso denegado. | Abrir siempre la URL `https://...` (no abrir `index.html` como archivo local). Otorgar permiso de cámara en el navegador. |
| **No suena la alerta en Depósito** | Navegador bloqueó audio automático o teléfono en silencio. | Subir volumen multimedia, desactivar modo silencio, tocar la pantalla al entrar y pulsar **Probar PedidosYa**. |
| **Cambios no aparecen tras actualizar** | Caché del navegador. | Presionar `Ctrl + Shift + R` en PC (o cerrar y reabrir en celular) y confirmar el número de versión `v3.11` en el título o en Diagnóstico. |
| **OCR no detecta filas en una foto** | Imagen rotada, borrosa, con sombras o factura compleja. | Usar **Rotar 90 grados**, activar **Alto contraste OCR** y re-leer; corregir el texto en el recuadro inferior; o configurar opcionalmente una API Key local de visión o cargar las filas a mano. |