# Guardrails del Proyecto Demo — Cuadra2

Este archivo define las reglas obligatorias para cualquier edición, mejora o mantenimiento asistido por IA sobre la landing page demo de **Cuadra2** (*Vende. Cobra. Crece.*), un producto de **SistemasEnlaza2.com**.

## 1. Principios de edición (cero regresiones)

- **Ediciones quirúrgicas:** Modificar únicamente las líneas o bloques relacionados con la instrucción actual. No reescribir el archivo completo ni refactorizar secciones que no se pidieron cambiar.
- **Cero cambios de diseño no solicitados:** No alterar la disposición general, el orden de secciones, el copy aprobado ni la jerarquía visual sin autorización explícita.
- **Preservación de funcionalidades:** Antes y después de cada cambio, deben seguir funcionando sin errores:
  - Navegación fija, desplazamiento suave y menú hamburguesa móvil.
  - Pestañas interactivas del mockup de smartphone en el Hero (*Vender*, *Productos*, *Clientes*).
  - Filtros de módulos (*Todos*, *Caja*, *Inventario*, *Clientes*, *Cobranza y cierres*).
  - Simulador de caja multimoneda (edición de tasa BCV, agregar/restar productos, selección de método de pago, cálculo de vuelto, limpieza de cuenta y registro de cobro con contador).
  - Formulario de contacto con validación y confirmación en pantalla.
  - Botón flotante de contacto por WhatsApp.

## 2. Identidad visual obligatoria (Brand Book Cuadra2)

No sustituir ni aproximar estos valores. Usar siempre las variables CSS definidas en `:root`:

| Token / Elemento | Valor oficial | Uso permitido |
| :--- | :--- | :--- |
| `--prussian` | `#0B1F4B` | Color primario, encabezados, fondos oscuros y botones secundarios activos |
| `--prussian-deep` | `#071433` | Fondos de alto contraste (navbar, hero, simulador, footer) |
| `--white` | `#FFFFFF` | Fondos limpios, tarjetas y tipografía sobre fondos oscuros |
| `--surface` | `#F4F6FA` | Secciones claras alternas y superficies secundarias |
| `--razzmatazz` | `#E0115F` | Botones CTA principales, acentos, badges y totales destacados |
| WhatsApp CTA | `#25D366` / `#1EBE5D` | Exclusivo para el botón flotante de WhatsApp |

- **Tipografía:**
  - Encabezados y títulos: `Red Hat Display` (pesos `600`, `700`, `800`).
  - Cuerpo de texto e interfaz: `Red Hat Text` (pesos `400`, `500`, `600`).
- **Logotipo oficial:**
  - Usar siempre el archivo oficial sin deformar su relación de aspecto, sin cambiar colores ni recortar elementos.
  - Respetar el espacio libre alrededor del logotipo para mantener legibilidad.
- **Dirección estética:** *Fintech Modernism*, precisión geométrica, alto contraste y acabado *Midnight Polish*. Evitar estilos recargados, degradados ajenos a la paleta o animaciones bruscas.

## 3. Reglas de arquitectura y stack técnico

- **Stack permitido:** HTML5 semántico, CSS3 moderno (variables CSS, Flexbox, Grid) y JavaScript vanilla puro.
- **Sin dependencias pesadas:** No introducir frameworks JS, compiladores, bundlers ni librerías externas innecesarias. Solo se permite la carga de Google Fonts (`Red Hat Display` y `Red Hat Text`).
- **Rutas relativas limpias:** Todo recurso local debe organizarse de forma predecible:
  - `index.html` — Landing page principal.
  - `guardarails.md` — Reglas del proyecto.
  - `images/favicon.png` — Favicon y `apple-touch-icon`.
  - `images/logo_cuadra2_horizontal_oscuro.png` — Logotipo oficial sobre fondo oscuro.
- **Imágenes e íconos:** Usar SVGs inline para íconos de interfaz y nunca usar URLs externas de imágenes temporales o de relleno.

## 4. Reglas de UI/UX y diseño responsivo

- **Breakpoints activos:**
  - Escritorio: `> 960px`
  - Tablet: `<= 960px`
  - Móvil: `<= 560px`
- **Cero desbordamiento horizontal:** Mantener `overflow-x: hidden` en `body` y anchos fluidos en tarjetas, tablas y formularios.
- **Transiciones suaves:** Mantener transiciones breves y consistentes (`0.15s` a `0.25s ease`) en botones, pestañas y tarjetas.
- **Capas y posición fija:**
  - Navbar fija: `z-index: 100`.
  - Botón flotante de WhatsApp: `z-index: 250`, esquina inferior derecha (`bottom: 24px; right: 24px`), colapsando a botón circular en móvil (`<= 560px`).
  - Notificaciones `#toast`: `z-index: 300`, posicionadas encima del botón de WhatsApp (`bottom: 92px; right: 24px`) para evitar solapamientos.

## 5. Contacto y enlaces clave

- **Número oficial de WhatsApp:** `+58 412-4114981`
- **Enlace exacto del botón flotante:** `https://wa.me/584124114981?text=Hola%2C%20quiero%20m%C3%A1s%20informaci%C3%B3n%20sobre%20Cuadra2.`
- **Atributos de seguridad:** Todo enlace externo debe incluir `target="_blank" rel="noopener noreferrer"` y `aria-label` descriptivo.
- **Crédito de marca:** Mantener visible la referencia **"Un producto de SistemasEnlaza2.com"** en el Hero, CTA final y Footer.

## 6. Reglas de JavaScript y calidad de código

- **Sin diálogos nativos bloqueantes:** Prohibido usar `alert()`, `confirm()` o `prompt()`. Mostrar siempre avisos mediante el componente `#toast` integrado.
- **Protección de cálculos:** Validar entradas numéricas en el simulador (tasa BCV mayor a `0`, montos vacíos o inválidos) para que nunca aparezcan `NaN`, `undefined` o valores negativos.
- **Eventos seguros:** Usar `addEventListener` y delegación de eventos para elementos renderizados dinámicamente con `innerHTML`.
- **Idioma y tono:** Todo el contenido visible, etiquetas `aria-label` y mensajes del simulador deben permanecer en español natural, directo y orientado a la acción.

## 7. Checklist de verificación antes de cerrar cambios

- [ ] No se rompieron controles, pestañas ni cálculos del simulador.
- [ ] Los colores, fuentes y logotipo coinciden exactamente con el Brand Book de Cuadra2.
- [ ] El botón flotante de WhatsApp abre el chat del `+58 412-4114981` y no tapa el `#toast`.
- [ ] El diseño se ve limpio y sin scroll horizontal en escritorio, tablet y móvil.
- [ ] El favicon (`images/favicon.png`) y las imágenes locales cargan sin errores en consola.
