# Cuadra2 — Landing Page Demo

**Vende. Cobra. Crece.**  
Landing page interactiva de demostración para **Cuadra2**, una aplicación web progresiva (PWA) de punto de venta (POS) y gestión comercial diseñada para distribuidores independientes, comercios y clubes de nutrición.

Un producto de **[SistemasEnlaza2.com](https://www.google.com/search?q=https%3A%2F%2FsistemasEnlaza2.com)**.

## Vista previa en GitHub Pages

Una vez activado GitHub Pages desde la rama `main`, la demo estará disponible en:

`https://adolfogelabert.github.io/cuadra2/`

## Qué incluye esta demo

- **Hero con mockup interactivo:** Vista previa de la interfaz móvil de Cuadra2 con tasa BCV sincronizada y pestañas navegables (*Vender*, *Productos*, *Clientes*).
- **Catálogo de módulos filtrable:** Presentación interactiva de *Caja multimoneda*, *Inventario por recetas y porciones*, *Clientes y programas* y *Cobranza y cierres por WhatsApp*.
- **Simulador de caja multimoneda en vivo:** Permite editar la tasa BCV (Bs por $), agregar o restar productos de ejemplo, elegir el método de pago (*Efectivo $*, *Efectivo Bs*, *Pago móvil*, *Zelle*, *Punto*, *Fiado*), calcular vuelto al instante y llevar el acumulado de ventas simuladas.
- **Contacto directo:** Formulario de solicitud de acceso con notificaciones en pantalla (`#toast`) y botón flotante de WhatsApp configurado al **+58 412-4114981**.
- **Diseño 100% responsivo:** Adaptado a escritorio, tablet y móvil sin dependencias de frameworks ni procesos de compilación.

## Identidad visual aplicada

| Elemento | Valor oficial |
| :--- | :--- |
| Color primario (Azul Prusia) | `#0B1F4B` / `#071433` |
| Color neutro (Blanco Puro / Superficie) | `#FFFFFF` / `#F4F6FA` |
| Color de acento (Rojo Razzmatazz) | `#E0115F` |
| Tipografía de encabezados | `Red Hat Display` (600, 700, 800) |
| Tipografía de cuerpo e interfaz | `Red Hat Text` (400, 500, 600) |

## Estructura del proyecto

```text
cuadra2/
├── index.html
├── guardarails.md
├── leeme.md
└── images/
    ├── favicon.png
    └── logo_cuadra2_horizontal_oscuro.png
```

## Cómo ejecutarlo localmente

1. Clona el repositorio:

```bash
git clone https://github.com/adolfogelabert/cuadra2.git
cd cuadra2
```

2. Abre `index.html` directamente en tu navegador o con una extensión como *Live Server* en VS Code. No requiere instalación de paquetes ni servidor backend.

## Publicación rápida en GitHub y GitHub Pages

```bash
git init
git add .
git commit -m "Primer commit: landing page demo de Cuadra2"
git branch -M main
git remote add origin https://github.com/adolfogelabert/cuadra2.git
git push -u origin main
```

Luego, en GitHub ve a **Settings → Pages**, selecciona la rama **main** y la carpeta **/ (root)**, y guarda los cambios.

## Mantenimiento y reglas del proyecto

Antes de realizar modificaciones al diseño o al código, consulta el archivo `guardarails.md` para preservar la paleta oficial, la tipografía, los breakpoints responsivos y todas las interacciones del simulador.

## Contacto y créditos

- **Desarrollado por:** SistemasEnlaza2.com
- **WhatsApp:** [+58 412-4114981](https://www.google.com/search?q=https%3A%2F%2Fwa.me%2F584124114981%3Ftext%3DHola%252C%2520quiero%2520m%25C3%25A1s%2520informaci%25C3%25B3n%2520sobre%2520Cuadra2.)
- **Repositorio:** [github.com/adolfogelabert/cuadra2](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fadolfogelabert%2Fcuadra2)
