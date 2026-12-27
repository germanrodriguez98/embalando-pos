# Ficha Técnica del Sistema — Embalando POS

| Parámetro | Especificación |
|---|---|
| Nombre del sistema | Embalando POS (`Embalando — POS, Stock y Depósito`) |
| Versión evaluada | `v3.11` |
| Tipo de arquitectura | Aplicación web estática monolítica de archivo único (SPA) |
| Artefacto principal | `index.html` (HTML5, CSS3, JavaScript ES6+ nativo) |
| Base de datos en nube | Supabase (PostgreSQL expuesto vía PostgREST, tabla única JSONB) |
| Entorno de publicación | GitHub Pages (HTTPS) — compatible con cualquier hosting estático |
| Envoltorio móvil opcional | Capacitor (Android, perfil Depósito) |

---

## 1. Arquitectura general

El sistema está diseñado como una **aplicación cliente estática sin servidor backend propio ni proceso de compilación (zero-build)**. Todo el marcado HTML, hojas de estilo (con variables CSS y modo oscuro mediante clase `body.dark`) y lógica JavaScript residen en un único archivo `index.html`.

```text
+-------------------------------------------------------------------+
|                        Navegador del cliente                      |
|  index.html (v3.11) — HTML5 / CSS3 / JS ES6+ / Canvas 2D         |
|  - Gestión de vistas por rol (admin / vendedor / deposito)        |
|  - Cifrado síncrono SHA-256 + salt (FIPS 180-4)                   |
|  - Reconocimiento visual local (histograma + Sobel)               |
|  - Parser determinístico y motor de costos de facturas            |
|  - Persistencia local: localStorage + IndexedDB                   |
+----+-----------------------+-----------------------+--------------+
     |                       |                       |
     | HTTPS (REST/JSON)     | HTTPS (lazy-load CDN) | HTTPS (opcional)
     v                       v                       v
+----------------+   +-------------------+   +----------------------+
|    Supabase    |   |  CDNs externas    |   |   APIs externas      |
| PostgREST API  |   | - PDF.js 3.11.174 |   | - DolarApi (Of/Blue) |
| embalando_state|   | - Tesseract.js v5 |   | - Google Generative  |
| (id, payload,  |   |   (idioma: spa)   |   |   Language API       |
|  updated_at)   |   +-------------------+   |   (key local)        |
+----------------+                           +----------------------+
```

---

## 2. Stack tecnológico y dependencias

### 2.1. Núcleo local (sin dependencias de compilación)

| Componente | Tecnología / API utilizada | Función en el sistema |
|---|---|---|
| Interfaz y estilos | HTML5 semántico, CSS3 (Grid, Flexbox, custom properties, media queries) | Vistas responsivas para escritorio y móvil, tema claro/oscuro (`body.dark`). |
| Lógica de aplicación | JavaScript Vanilla (ES6+) | Estado en memoria, renderizado DOM, delegación de eventos, sincronización y validaciones. |
| Criptografía en cliente | Implementación síncrona SHA-256 con salt (FIPS 180-4) | Hash de contraseñas de usuarios, Token privado de Administrador y códigos temporales OTP de recuperación. |
| Persistencia local | `localStorage` (wrappers seguros `lsGet`/`lsSet`/`lsRemove`) e `IndexedDB` | Almacenamiento primario resiliente ante límites de cuota, sesión, tema, historial y respaldo enriquecido (`hydrateFromIDBIfRicher`). |
| Procesamiento multimedia | Canvas 2D API, `FileReader`, API de cámara web (HTTPS) | Preprocesado de contraste para OCR, rotación de imágenes, renderizado de páginas PDF y extracción de firmas visuales. |
| Exportación e impresión | `Blob` / `URL.createObjectURL`, `@media print` (`#printRoot` con limpieza `afterprint`) | Exportación JSON/CSV (con BOM UTF-8 `\uFEFF`) y emisión de comprobantes internos `80mm` y `A4`. |

### 2.2. Dependencias externas cargadas bajo demanda (CDN)

Estas librerías se inyectan dinámicamente mediante `invLoadScript` únicamente cuando el Administrador utiliza el Importador de Facturas:

| Librería | Versión | Origen | Uso |
|---|---|---|---|
| `PDF.js` (`pdf.min.js` / `pdf.worker.min.js`) | `3.11.174` | `cdnjs.cloudflare.com` | Lectura de texto de PDFs digitales conservando coordenadas `(x, y)` y rasterización en Canvas. |
| `Tesseract.js` | `v5` | `cdn.jsdelivr.net` | OCR local en navegador con paquete de idioma `spa` para imágenes y PDFs escaneados. |

### 2.3. Servicios HTTP externos opcionales

| Servicio | Endpoint | Condición de uso |
|---|---|---|
| **DolarApi** | `https://dolarapi.com/v1/dolares/{oficial\|blue}` | Consulta bajo demanda al presionar botones `Of.` o `Blue` en el Importador de Facturas (lee campo numérico `venta`). |
| **Google Generative Language API** | `POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent` | Estricto uso opcional. Requiere clave propia ingresada por el Administrador (almacenada solo en `localStorage`, nunca enviada a Supabase). Modelos admitidos en selector: `gemini-2.5-flash`, `gemini-2.0-flash`. Parámetros: `temperature: 0.1`, `responseMimeType: 'application/json'`. |

### 2.4. Envoltorio nativo opcional (Android)

Configurado externamente mediante `capacitor.config.json`:

- `appId`: `ar.embalando.deposito`
- `appName`: `Embalando Depósito`
- `server.cleartext`: `false` (apunta por HTTPS al despliegue web publicado; requiere reemplazar el placeholder en `server.url` por la URL real de producción)
- Plugin declarado: `@capacitor/local-notifications` (referencia a recurso de sonido `pedidosya.wav`).

---

## 3. Modelo de datos y persistencia

### 3.1. Esquema en Supabase (`public.embalando_state`)

Definido de forma idempotente en `supabase_embalando_completo.sql`:

```sql
create table if not exists public.embalando_state (
  id text primary key,
  payload jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);
```

- **Privilegios:** `USAGE` sobre esquema `public` y `ALL PRIVILEGES` sobre `public.embalando_state` para roles `anon`, `authenticated` y `service_role`.
- **Seguridad a nivel de fila (RLS):** habilitada con una única política explícita `embalando_state_open_access` (`FOR ALL TO anon, authenticated USING (true) WITH CHECK (true)`), previo borrado dinámico de políticas heredadas.
- **Refresco de API:** `notify pgrst, 'reload schema';` para evitar errores `404` (`PGRST205`) en la caché de PostgREST.

El documento JSON almacenado en `payload` concentra el estado operativo sincronizado (configuración del comercio, catálogo de productos, stock, ventas, caja, pedidos, usuarios, hash del token de Administrador e historial de facturas en `state.invoices`).

### 3.2. Claves locales explícitas en `localStorage`

Además del estado general, el módulo de importación de facturas utiliza las siguientes claves:

| Clave | Contenido | Alcance |
|---|---|---|
| `embalando_invoice_history_v1` | Historial de facturas importadas (límite de 120 registros, fusionado con `state.invoices`). | Local + respaldo en estado sincronizado. |
| `embalando_invoice_cfg_v1` | Preferencias del importador: `usdRate`, `defaultMarkup`, `markupMode`, `roundStep`, `roundDir`, `freightMode`. | Solo navegador local. |
| `embalando_gemini_local_key_v1` | Clave opcional y modelo elegido para el servicio externo de visión. | Exclusivamente navegador local (nunca incluido en `payload` remoto). |

---

## 4. Protocolo de sincronización y concurrencia

El motor de sincronización opera contra la API REST de Supabase (PostgREST) con un esquema híbrido local-first:

1. **Sondeo incremental (polling liviano):** consulta periódica únicamente del campo `updated_at` cada `4 s` cuando la pestaña está activa y cada `20 s` cuando está oculta.
2. **Descarga condicional:** el `payload` completo se descarga solo cuando `updated_at` remoto difiere del estado local conocido.
3. **Subida con debounce:** los cambios locales (ventas, ajustes de stock, pedidos, productos, caja, usuarios o importación de facturas) se programan para subida automática tras aproximadamente `0,5 s`.
4. **Fusión en cliente (`mergeRemoteState`):**
   - Unión de registros incrementales (ventas, pedidos y movimientos de caja) para reducir sobrescrituras entre terminales concurrentes.
   - Combinación de diferencias de stock entre dispositivos.
   - Protección contra resurrección de usuarios eliminados o renombrados.
   - Resolución independiente del hash del Token privado de Administrador en función de `adminCodeUpdatedAt`.
   - Refresco de permisos/sesión en vivo al recibir cambios de usuarios desde la nube.

---

## 5. Seguridad y controles implementados

- **Eliminación de accesos de prueba:** `defaultState.users` inicia vacío (`[]`), sin credenciales embebidas ni botones de ingreso rápido. El botón `+ Simular` de Depósito fue retirado.
- **Bloqueo del token legado:** la firma `ADMIN2026` se encuentra bloqueada explícitamente (`BLOCKED_LEGACY_TOKEN_SIG`) tanto en validación local como frente a estados heredados.
- **Cifrado de credenciales:** las contraseñas de usuarios y el Token privado de Administrador se almacenan y sincronizan como hash **SHA-256 con salt**. Existe migración transparente al iniciar sesión y cifrado masivo desde la sección Seguridad.
- **Control de auto-registro:** `allowEmployeeSelfRegister: false` por defecto.
- **Recuperación por WhatsApp con OTP:** generación de códigos numéricos temporales de **6 dígitos**, cifrados con SHA-256 + salt, vigencia de **15 minutos**, máximo **5 intentos** y consumo único.
- **Higiene DOM y exportación:**
  - Escape de salida HTML (`esc` / `invEsc`).
  - Delegación de eventos basada en atributos `data-*` (evita inyección o rotura por comillas/apóstrofes en nombres y categorías).
  - Fallback SVG para imágenes codificado con `encodeURIComponent` y atributo `data-fallback`.
  - Neutralización de inyección de fórmulas en exportación CSV (`=`, `+`, `-`, `@`, `\t`, `\r`) anteponiendo apóstrofe (`'`).
- **Aislamiento del rol en cliente:** el Importador de Facturas verifica `invIsAdminActive()` (`currentUser.role === 'admin' && !adminImpersonatingSeller`).

---

## 6. Subsistemas especializados

### 6.1. Escáner de cámara y comparación visual (`VISUAL_SIG_VERSION = 2`)

- **Control de concurrencia de hardware:** contador `scannerSessionId` que libera los tracks de video inmediatamente si el modal se cierra antes de obtener permiso, y bloqueo `scannerHandled` para evitar lecturas duplicadas.
- **Ajuste de encuadre:** `syncScannerReticle()` adapta el recuadro guía al aspecto real del stream de video; las miniaturas e imágenes de catálogo emplean `object-fit: contain` para evitar recortes.
- **Algoritmo de coincidencia visual:** visión por computadora clásica ejecutada en cliente (sin modelos neuronales externos). Extrae histograma de color ponderado al centro, cuantización de tonos neutros (blanco/negro/grises) y densidad de textura/bordes mediante operador Sobel en doble recorte. Filtra candidatos por umbral mínimo (`MIN_VISUAL_MATCH_SCORE = 58`) y diferencia relativa frente al mejor puntaje, con opción manual desplegable para listar el catálogo restante.

### 6.2. Importador de Facturas (`v3.11`)

#### Pipeline de extracción
1. **PDF digital (`invExtractPdf`):** reconstruye líneas agrupando fragmentos por tolerancia vertical ($\Delta y \le 3{,}5$) y ordenando horizontalmente por `x` (distinguiendo separación de columna si el hueco supera `8` unidades). Procesa hasta `6` páginas y renderiza miniaturas en Canvas (`scale: 1.8`, JPEG `0.88`).
2. **PDF escaneado o imagen (`invRunOcrOnDataUrl`):** si el PDF arroja menos de `50` caracteres útiles o se carga una imagen, ejecuta `Tesseract.js` (`spa`). Preprocesa en Canvas ajustando escala (mínimo `1350 px` de ancho hasta un máximo de `2100 px`) y estiramiento de contraste por histograma (percentiles `3%` y `98%`) cuando está activo alto contraste.
3. **API de visión opcional (`invRunGeminiVision`):** disponible únicamente con clave local configurada; envía hasta `3` imágenes en base64 y exige respuesta JSON estricta compatible con el esquema interno.
4. **Parser determinístico (`invParseInvoiceText`):** detecta moneda (`ARS`/`USD`), tipo de cambio explícito, tipo fiscal (`Factura A`, `Factura B`, `Factura C`, `Comprobante / Presupuesto`), condición de IVA (`sin_iva`/`con_iva`), alícuota, proveedor, número de comprobante, fecha, descuentos globales simples o en cascada, percepciones/IIBB y separa automáticamente renglones de flete/transporte/envío/acarreo.

#### Vinculación con catálogo (`invMatchProduct`)
Orden de prioridad:
1. Coincidencia exacta de código/SKU (puntuación `1.0`).
2. Coincidencia exacta de nombre normalizado sin tildes (puntuación `0.98`).
3. Índice de similitud Jaccard sobre tokens de longitud $\ge 2$:
   $$J(A, B) = \frac{|A \cap B|}{|A \cup B|}$$
   con refuerzo a `0.72` si una cadena contiene íntegramente a la otra. Se vincula automáticamente cuando $J \ge 0{,}55$.

#### Motor de cálculo de costos y precios (`invComputeAll`)
- Factor de descuento (simple o en cascada para $k$ tramos $d_i$):
  $$F_d = \prod_{i=1}^{k} \left(1 - \frac{d_i}{100}\right)$$
- Costo de mercadería por unidad de factura (con $T_c = 1$ en ARS o cotización USD->ARS; $I = \text{IVA}$ si es `sin_iva` o $0$ si es `con_iva`; $p$ = percepciones/IIBB):
  $$C_{\text{merc}} = P_{\text{fact}} \cdot T_c \cdot F_{d,\text{item}} \cdot F_{d,\text{global}} \cdot \left(1 + \frac{I}{100}\right) \cdot \left(1 + \frac{p}{100}\right)$$
- Prorrateo de flete convertido a ARS ($F_{\text{ARS}}$; opcionalmente gravado con IVA si corresponde) sobre filas activas:
  - `value`: proporcional al subtotal de mercadería de la línea.
  - `unit`: proporcional a las unidades totales a ingresar (`qty` $\times$ `packUnits`).
  - `equal`: dividido en partes iguales entre filas activas.
  - `none`: excluido del costo.
- Costo unitario final por unidad de venta (con `packUnits` $= u_p$ y flete por unidad $f_u$):
  $$C_u = \frac{C_{\text{merc}}}{u_p} + f_u$$
- Precio de venta sugerido (con porcentaje de ganancia $m$):
  - Modo `markup` (sobre costo):
    $$P_s = C_u \cdot \left(1 + \frac{m}{100}\right)$$
  - Modo `margin` (sobre venta, para $m < 99$; en caso contrario tope $10 \cdot C_u$):
    $$P_s = \frac{C_u}{1 - \frac{m}{100}}$$
- Redondeo parametrizable por paso $s \in \{1, 5, 10, 50, 100, 500, 1000\}$ y dirección (`nearest`, `ceil`, `floor`). Los valores editados manualmente por el usuario sobrescriben $P_s$ sin alterar el costo unitario y pueden revertirse por fila o globalmente.
- Detección de comprobantes duplicados (`invCheckDuplicateWarning`) cruzando proveedor y número normalizados contra el historial.

### 6.3. Comprobantes y mensajería

- Generación de tickets internos `80mm` y `A4` en contenedor `#printRoot` con limpieza en evento `afterprint`.
- Enlaces de WhatsApp con edición de teléfono en el ticket y normalización de prefijos argentinos (`54` -> `549`).
- Cierre global de modales con tecla `Escape`.

---

## 7. Requisitos, despliegue y operación

- **Cliente mínimo:** navegador moderno (Chrome, Edge, Firefox o Safari actualizado) con soporte para ES6+, Fetch API, Canvas 2D, `localStorage` e `IndexedDB`.
- **Protocolo obligatorio:** **HTTPS** (necesario para permisos de cámara en navegadores; excepción `localhost` para pruebas).
- **Despliegue:** copiar `index.html` a la raíz del repositorio `embalando-pos` en GitHub Pages (o hosting estático equivalente). No requiere Node.js, npm ni pipeline de build para la versión web.
- **Provisión de base de datos:** ejecutar `supabase_embalando_completo.sql` en el SQL Editor de Supabase; la consulta de verificación final debe devolver 1 fila (`public` / `embalando_state`).
- **Verificación de versión:** etiqueta visible `v3.11` en la pantalla de ingreso, cabecera del Importador de Facturas y modal **Diagnóstico de Acceso (v3.11)**.

---

## 8. Limitaciones técnicas conocidas

Se listan de forma explícita las restricciones inherentes al diseño actual:

1. **Modelo de seguridad en cliente y RLS abierto:** al no contar con servidor intermedio ni autenticación basada en Supabase Auth, la clave pública de Supabase (`anon`/`publishable`) reside en el navegador y la política de `embalando_state` permite lectura/escritura a clientes con dicha clave. El esquema protege la interfaz operativa frente a uso no autorizado casual, pero no equivale a un control de acceso reforzado en backend con JWT firmados por usuario y políticas RLS granulares.
2. **Concurrencia sin transacciones en servidor:** la persistencia remota en una única fila JSONB depende de la estrategia de fusión en cliente (`mergeRemoteState`); escrituras simultáneas en el mismo instante presentan un riesgo residual de colisión de estado.
3. **Sin facturación fiscal electrónica directa:** el sistema no se conecta con web services de AFIP/ARCA (WSFE/CAE); solo emite comprobantes internos/tickets y resúmenes por WhatsApp.
4. **Audio en segundo plano en móviles:** los navegadores móviles pueden suspender la reproducción automática de alertas sonoras cuando la pantalla está bloqueada o la pestaña está inactiva. Para alertas con aplicación cerrada se requiere incorporar mensajería push remota (por ejemplo FCM o OneSignal) sobre el proyecto nativo Capacitor; dicha integración no forma parte de `index.html`.
5. **Dependencia de red para librerías CDN y ausencia de caché offline explícita:** la entrega web consiste en un único `index.html` sin archivos `sw.js` ni `manifest.json` separados; PDF.js y Tesseract.js requieren conexión a internet en su primera carga en la sesión.
6. **Alcance y valores por defecto del Importador de Facturas:** procesa hasta `6` páginas con PDF.js/OCR y hasta `3` páginas con el servicio opcional de visión. Los productos nuevos creados desde factura se dan de alta con `minStock: 5`, `category: 'General'` y `photo: ''` (editables posteriormente en Catálogo); el historial retiene un máximo de `120` comprobantes.