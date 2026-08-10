# XML ⇄ JSON — Guía de uso

Herramienta local (un solo archivo `xml-to-json.html`) para convertir entre XML y JSON en ambas direcciones. No necesita internet ni instalación: se abre haciendo doble clic y todo ocurre en tu navegador — ningún archivo se sube a ningún servidor.

---

## 1. Abrir la herramienta

Haz doble clic en `xml-to-json.html` (o ábrelo con clic derecho → Abrir con → tu navegador). Se abrirá con un documento en blanco llamado `new1`.

---

## 2. La pantalla principal

La página tiene, de arriba hacia abajo:

1. **Zona de arrastrar archivos** — arrastra `.xml` o `.json` desde cualquier parte de tu pantalla y suéltalos **en cualquier lugar de la página** (no solo en el recuadro): aparecerá un aviso grande mientras arrastras. También puedes hacer clic en el recuadro para elegir archivos manualmente.
2. **Filtros de JSON** — ajustes que controlan cómo se interpreta/genera el XML y el JSON (ver sección 5).
3. **Barra de herramientas** — Deshacer/Rehacer y los botones de descarga.
4. **Dos ventanas lado a lado**: **XML** (izquierda) y **JSON** (derecha), cada una con sus propias pestañas de archivo, opciones y botón de conversión.

---

## 3. Lo más importante: cómo convertir

**Nada se convierte automáticamente por defecto.** Escribe o pega tu XML en la ventana izquierda y tu JSON en la derecha; cada ventana funciona de forma independiente hasta que tú decides convertir.

- Botón **"Convertir XML a JSON"** (en la ventana XML): toma lo que hay en el XML y genera el JSON correspondiente.
- Botón **"Convertir JSON a XML"** (en la ventana JSON): toma lo que hay en el JSON y genera el XML correspondiente.

Por defecto, la ventana **desde la que conviertes NO se modifica** — solo se actualiza la ventana de destino. Si quieres que también se reformatee la ventana de origen al convertir, activa su casilla **"Formatear al convertir"**.

### Auto-convertir mientras escribes
Cada ventana tiene su propia casilla:
- **"Auto-convertir a JSON"** (en XML): convierte a JSON en cada pulsación de tecla.
- **"Auto-convertir a XML"** (en JSON): convierte a XML en cada pulsación de tecla.

Ambas están desactivadas por defecto y son totalmente independientes entre sí.

---

## 4. Archivos y pestañas (varios documentos a la vez)

Cada "documento" tiene un nombre único y guarda **su lado XML y su lado JSON por separado** — no se generan automáticamente el uno al otro.

- **Subir un archivo**: al soltar/seleccionar un `.xml`, su contenido aparece en la ventana XML (la ventana JSON se deja como estaba, sin autoconvertir). Al soltar un `.json`, ocurre lo mismo pero en la ventana JSON. Usa el botón "Convertir..." correspondiente cuando quieras generar su contraparte.
- **Crear un archivo nuevo**: botón **"＋"** (aparece en ambas ventanas, hace lo mismo) — crea un documento vacío llamado `new1`, `new2`, etc.
- **Cambiar de archivo**: haz clic en su pestaña. Las pestañas se ven igual en ambas ventanas y siempre están sincronizadas (es el mismo documento visto desde dos lados).
- **Renombrar**: doble clic sobre el nombre de la pestaña, o selecciónala y pulsa **F2**. El nombre se actualiza en ambas ventanas a la vez.
- **Cerrar un archivo**: botón "✕" en su pestaña.
- Si cierras todos los documentos y empiezas a escribir de nuevo, se crea automáticamente uno nuevo para no perder lo que escribas.

---

## 5. Filtros de JSON (arriba de todo)

Estos ajustes se aplican **la próxima vez que uses un botón "Convertir..."** — no convierten nada por sí solos:

| Filtro | Qué hace |
|---|---|
| **TAB (Indentación)** + campo numérico | Activa la indentación con TAB; el número indica cuántos TAB usar por nivel de anidación. |
| **Incluir atributos** | Si está desactivado, los atributos XML se ignoran al convertir a JSON. |
| **Prefijo** | Prefijo usado para marcar los atributos en el JSON (por defecto `@_`). Puedes dejarlo vacío. |
| **Recortar espacios en texto** | Quita espacios sobrantes al inicio/fin del texto de cada elemento. |
| **Estirar página (sin scroll interno)** | Las ventanas crecen con el contenido en vez de tener scroll propio de 420px de alto. |

### Excepción: "Vista compacta"
A diferencia de los demás, **"Vista compacta"** (una en cada ventana) se aplica **al instante**, sin necesidad de pulsar "Convertir". Reformatea solo su propia ventana: los registros simples (sin anidamiento) se comprimen en una sola línea, en vez de ocupar varias.

### Otras opciones por ventana
- **Ajuste automático de línea**: activa el ajuste de texto (word-wrap). Desactivado por defecto: el texto largo genera scroll horizontal.
- **Formatear al convertir**: ver sección 3.

---

## 6. Botones por ventana

- **Copiar** — copia el contenido de esa ventana al portapapeles.
- **Abrir en ventana** — abre el contenido completo en una pestaña nueva del navegador (útil para ver todo sin límite de alto).
- **Pantalla completa** — ver sección 8.

---

## 7. Descargar y exportar

En la barra de herramientas:

- **Descargar .xml actual / .json actual** — descarga solo lo que se ve en cada ventana ahora mismo.
- **Descargar todo (JSON .zip)** — genera un `.json` por cada documento abierto (usando el contenido JSON ya guardado, o generándolo desde el XML si aún no se convirtió) y los descarga juntos en un `.zip`.
- **Descargar todo (XML .zip)** — lo mismo pero con los `.xml`.

El `.zip` se genera 100% en el navegador, sin librerías externas.

---

## 8. Pantalla completa e individual/dividida

Haz clic en el icono **⛶** de cualquier ventana para expandirla a toda la pantalla. Dentro de la pantalla completa:

- Puedes seguir usando las pestañas, crear archivos nuevos, copiar, abrir en ventana y convertir — es la misma ventana, solo más grande.
- Botón **"⊞ Vista dividida"** — muestra **XML y JSON al mismo tiempo**, lado a lado, ambos a pantalla completa. Vuelve a pulsarlo para regresar a un solo panel.
- **Tamaño de letra**: arriba a la izquierda hay un campo numérico (con botones A−/A+) donde escribes el tamaño exacto en píxeles que quieras (6 a 300px). Se recuerda automáticamente la próxima vez que abras pantalla completa.
- Las opciones de la ventana (vista compacta, ajuste de línea, etc.) se ocultan automáticamente para dejar más espacio al texto; púlsalas de nuevo con el icono **⚙**.
- Para salir: botón **"✕ Salir de pantalla completa"** o la tecla **Escape**.

---

## 9. Editor: números de línea, TAB y selección sincronizada

- Cada ventana tiene numeración de línea a la izquierda, como un editor de código.
- **Tab** indenta la línea o selección actual; **Shift+Tab** la desindenta.
- Justo después de convertir, si haces clic en una línea de una ventana, se resalta automáticamente la línea correspondiente en la otra ventana (en el texto y en el número de línea) — útil para ubicar rápidamente a qué parte del XML corresponde un valor del JSON, y viceversa.

---

## 10. Deshacer y rehacer

- Botones **"↶ Deshacer"** / **"↷ Rehacer"** en la barra de herramientas, o los atajos **Ctrl+Z** / **Ctrl+Y** (también **Ctrl+Shift+Z**) — funcionan en toda la página, sin importar dónde esté el foco.
- Cubre: escritura en ambas ventanas (agrupada por pausas al escribir, no letra por letra), conversiones, crear/cerrar/renombrar documentos, subir archivos y "Limpiar".
- No deshace cambios en casillas de opciones/filtros (son ajustes de visualización, no contenido).

---

## 11. Botón "Limpiar"

Borra todos los documentos abiertos y deja la página en blanco. Se puede deshacer con Ctrl+Z si lo haces sin querer.

---

## Notas técnicas

- Todo el procesamiento ocurre en tu navegador; no hay conexión a internet ni servidor.
- El tamaño de letra de pantalla completa se guarda en el almacenamiento local del navegador (`localStorage`), asociado a este archivo.
- Compatible con navegadores modernos (Chrome, Edge, Firefox). No requiere instalación.
