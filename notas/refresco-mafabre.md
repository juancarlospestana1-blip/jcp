# Refresco visual de mafabre.com (WordPress)

Guía práctica para renovar imágenes y aspecto del sitio desde el panel wp-admin, sin tocar código.

## 1. Antes de empezar: haz una copia de seguridad

Casi todos los hostings de WordPress tienen un plugin de backup instalado (UpdraftPlus es el más común) o backups automáticos del propio hosting. Antes de cambiar nada:

- Entra a **wp-admin → Plugins** y busca si ya tienes UpdraftPlus, All-in-One WP Migration, o similar.
- Si existe, haz un backup manual ahora ("Backup Now" o "Hacer copia ahora").
- Si no existe ningún plugin de backup, dímelo y vemos si tu hosting (cPanel, Hostinger, etc.) tiene copias automáticas antes de tocar nada.

Esto es importante porque cambiar imágenes de cabecera/tema a veces desajusta el diseño, y así puedes deshacer sin estrés.

## 2. Dónde se cambian las imágenes según el tema

Depende de si tu tema usa el **Editor completo de sitios (FSE)** o un constructor visual (Elementor, Divi, WPBakery):

- **Editor completo de sitios**: wp-admin → Apariencia → Editor. Haces clic sobre cada imagen directamente y la reemplazas.
- **Elementor**: wp-admin → Páginas → (la página) → Editar con Elementor. Clic en la imagen → botón de reemplazar imagen.
- **Divi**: similar, "Constructor Divi" en la página, clic en el módulo de imagen.
- **Personalizador clásico** (para logo, favicon, imagen de cabecera del tema): wp-admin → Apariencia → Personalizar.

Si me dices qué constructor usa tu tema (o mandas una captura del editor de una página), te doy los pasos exactos para ese caso.

## 3. Qué imágenes suelen dar más impacto al refrescar

En orden de prioridad si quieres empezar por lo que más se nota:

1. **Imagen principal / banner de portada** (lo primero que se ve al entrar).
2. **Logo** (si está desactualizado o pixelado) — Apariencia → Personalizar → Identidad del sitio.
3. **Fotos de producto** — Productos → (editar cada uno) → Imagen destacada / Galería de producto, si usas WooCommerce.
4. **Favicon** (el iconito de la pestaña del navegador) — también en Identidad del sitio.
5. **Imágenes de "Sobre nosotros" / equipo**, si las hay.

## 4. Cómo subir y preparar las imágenes correctamente

- **Formato**: usa JPG para fotos, PNG solo si necesitas transparencia, o WebP si tu tema lo soporta (pesa menos).
- **Tamaño de archivo**: idealmente menos de 300-500 KB por imagen. Fotos de móvil sin comprimir (varios MB) hacen que la web cargue lenta.
- **Dimensiones del banner principal**: normalmente 1920×800 px o similar (revisa qué tamaño pide tu tema al subirla, WordPress suele indicarlo).
- Puedes comprimir gratis en squoosh.app o tinypng.com antes de subir.

Si me pasas las fotos que quieres usar, puedo ayudarte a **redimensionarlas y comprimirlas** aquí, y te las devuelvo listas para subir a la Biblioteca de medios (wp-admin → Medios → Añadir nuevo).

## 5. Checklist rápido de la sesión de refresco

- [ ] Backup hecho
- [ ] Logo revisado/actualizado
- [ ] Imagen de portada/banner cambiada
- [ ] Fotos de producto actualizadas
- [ ] Favicon revisado
- [ ] Revisar la web en móvil después de los cambios (Apariencia → Personalizar tiene vista previa móvil)

## Cómo seguimos

Cuéntame:
1. Qué tema o constructor usa la web (o manda una captura del editor).
2. Qué partes quieres refrescar primero (portada, productos, logo...).
3. Si tienes ya las fotos nuevas o hay que buscarlas/prepararlas.

Con eso te doy instrucciones exactas paso a paso, o preparo las imágenes si me las compartes.
