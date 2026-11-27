# Plan de trabajo — Prototipo de tienda online

## Objetivo y límites
Construir en equipo un prototipo visual y navegable para una marca de ropa francesa, con **mínimo cinco páginas HTML** y únicamente **HTML + Tailwind CSS** (CSS adicional solo si hace falta). Cubrir Home, Catálogo, Producto, Carrito y Checkout; mantener una identidad visual moderna, coherente y responsive, y atender SEO, datos estructurados, Git colaborativo y rendimiento.

**Fuera de alcance:** React u otros frameworks/bibliotecas de interfaz, lógica de servidor, procesamiento real de pagos y funcionalidades no solicitadas. El prototipo presenta flujos y datos de ejemplo, no una tienda transaccional real. Respetar la estructura existente del repositorio y acordar una sola convención de nombres/rutas antes de crear páginas.

## Requisitos que deben quedar cubiertos

### Entregable y tecnología
- Al menos cinco documentos HTML, uno por vista, enlazados entre sí.
- HTML semántico y Tailwind CSS; no introducir React ni tecnologías ajenas al alcance.
- Estilos compartidos y, únicamente si se necesitan, reglas CSS adicionales.

### Contenido de las vistas
- **Home:** navbar con logo, búsqueda y cuenta; Hero de campaña/productos; carruseles/listados horizontales de Nuevos lanzamientos y Más vendidos; footer con Categorías (calzado, camisas, pantalones, accesorios), Legal (términos, privacidad, marca) y Contacto.
- **Catálogo:** navbar/footer compartidos; filtros de categoría y talla; rejilla de referencia 4×5 con 20 productos.
- **Producto:** navbar/footer; imagen a la izquierda ocupando aproximadamente la mitad y datos a la derecha (nombre, referencia, talla, precio, cantidad y Añadir al carrito); descripción detallada con materiales y usos recomendados.
- **Carrito:** página completa, no panel lateral; navbar/footer; tres productos de ejemplo, cada uno con miniatura, precio unitario, cantidad y total por línea; subtotal, impuestos, total y botón Comprar.
- **Checkout:** navbar/footer; flujo visual de tres pasos: datos personales, dirección de entrega y pago con tarjeta.

### Criterios de evaluación
- Landmarks y etiquetas semánticas adecuados en las cinco páginas.
- Uso coherente de utilidades Tailwind y breakpoints para móvil, tablet y escritorio; sin frameworks externos.
- Diagramación clara, contenido completo por vista y navbar/footer reutilizados.
- Las cinco páginas deben ser utilizables en distintos tamaños y no provocar desbordamiento horizontal móvil.
- Schema.org donde corresponda, al menos Product en la ficha y Organization en el sitio/home.
- Git colaborativo: ramas por vista/funcionalidad, commits frecuentes y descriptivos, PR por cada parte importante, actualizar ramas desde main antes de PR, integrar sin trabajar prolongadamente en main; resolver conflictos con coordinación y sin force-push.
- Publicar el sitio y verificar la URL en PageSpeed Insights; objetivo mínimo 80 puntos, idealmente >90.

## Fases de trabajo

### Fase 1 — Alineación y estructura
**Qué haremos:** revisar el boilerplate y su forma de servir páginas; acordar idioma y tono de marca, paleta/tipografía, nombres de las cinco páginas, ubicación de recursos y estrategia de ramas. Mantener el alcance HTML + Tailwind y definir una estructura común para metadatos, navegación, contenido y pie. Crear ramas de trabajo por vista/funcionalidad y asignar responsabilidades entre las dos personas.

**Resultado esperado:** estructura y convenciones acordadas, tareas asignadas y ramas creadas desde una base común; decisiones suficientes para evitar divergencias y conflictos.

### Fase 2 — Base compartida y SEO
**Qué haremos:** preparar la base HTML común y la identidad visual; implementar navbar y footer reutilizables en todas las páginas mediante HTML estático consistente. Incorporar títulos y descripciones únicos, idioma del documento, etiquetas viewport, enlaces descriptivos, jerarquía de encabezados, contenido indexable y texto alternativo útil para imágenes. Añadir datos Schema.org apropiados (Organization en home/sitio y Product en ficha).

**Resultado esperado:** elementos compartidos uniformes en las cinco vistas y una base semántica, indexable y preparada para SEO y datos estructurados.

### Fase 3 — Vistas de compra
**Qué haremos:** desarrollar las páginas de Catálogo, Producto, Carrito y Checkout según sus requisitos explícitos. Preparar contenidos y productos de ejemplo consistentes entre las vistas; usar enlaces HTML para que las rutas principales (Home → catálogo → producto → carrito → checkout) sean navegables. En Checkout, mostrar claramente las tres etapas y campos adecuados, sin implementar procesamiento real de pagos.

**Resultado esperado:** cuatro vistas completas, conectadas y reconocibles; catálogo con 20 elementos, carrito con tres líneas de ejemplo y formulario de checkout de tres pasos.

### Fase 4 — Home e integración visual
**Qué haremos:** desarrollar Home con Hero, nuevos lanzamientos, más vendidos y todas las secciones de footer requeridas; integrar las páginas con la navegación compartida. Revisar consistencia de estilos, nombres, enlaces, imágenes y contenido, sin añadir funcionalidades fuera del alcance.

**Resultado esperado:** Home terminada y prototipo completo de cinco vistas enlazadas con una presentación de marca unificada.

### Fase 5 — Responsive y control de calidad
**Qué haremos:** comprobar cada página en anchos de móvil, tablet y escritorio; ajustar breakpoints y disposición (incluidas rejilla, navegación, ficha en dos columnas y resumen del carrito) para evitar desbordamientos y mantener legibilidad. Revisar semántica, requisitos de contenido, enlaces internos, atributos alt, metadatos, Schema.org y ausencia de tecnologías no permitidas.

**Resultado esperado:** lista de verificación aprobada para las cinco páginas, sin requisitos omitidos ni fallos visibles de responsive o navegación.

### Fase 6 — Git, publicación y rendimiento
**Qué haremos:** realizar commits pequeños y descriptivos en las ramas de trabajo; actualizar ramas desde main antes de abrir PR; crear una PR por cada parte importante, describir su alcance, revisar e integrar coordinadamente y resolver conflictos sin sobrescribir trabajo ajeno ni usar force-push. Publicar el prototipo en una URL accesible y ejecutar PageSpeed Insights sobre esa URL; atender problemas relevantes y volver a medir hasta alcanzar al menos 80 puntos (objetivo >90).

**Resultado esperado:** trabajo integrado con historial y PRs trazables, URL pública verificada, resultado de PageSpeed documentado y entrega con las cinco páginas HTML enlazadas y estilos compartidos.

## Lista final de aceptación
- [ ] Cinco páginas HTML independientes: Home, Catálogo, Producto, Carrito y Checkout.
- [ ] Navbar y footer consistentes en todas; todos los enlaces principales funcionan.
- [ ] Home incluye los bloques y categorías/legales/contacto especificados.
- [ ] Catálogo ofrece filtros de categoría y talla y muestra 20 productos.
- [ ] Producto muestra imagen, todos los datos solicitados, cantidad, acción de añadir y descripción de materiales/usos.
- [ ] Carrito es una vista completa, presenta tres ejemplos, detalle por línea y subtotal/impuestos/total.
- [ ] Checkout muestra los tres pasos y sus campos correspondientes.
- [ ] HTML semántico, contenido indexable, metadatos adecuados y Schema.org Product/Organization.
- [ ] Tailwind coherente, sin React ni frameworks ajenos; cinco vistas responsive y sin scroll horizontal móvil.
- [ ] Ramas, commits descriptivos y PRs por partes importantes; ramas actualizadas antes de PR e integración coordinada.
- [ ] URL publicada comprobada con PageSpeed Insights: mínimo 80 puntos, procurando superar 90.
