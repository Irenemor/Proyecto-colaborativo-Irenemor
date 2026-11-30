# Plan de trabajo — Prototipo de tienda online

## 1. Objetivo del proyecto
Desarrollar en equipo un prototipo visual y navegable de una tienda online para una marca de ropa francesa, compuesto por al menos cinco páginas HTML enlazadas entre sí, con diseño moderno, coherente y completamente responsive.

El proyecto debe construirse únicamente con HTML y Tailwind CSS, aplicando HTML semántico, buenas prácticas SEO, datos estructurados Schema.org y un flujo colaborativo de Git con ramas, commits y pull requests.

El objetivo prioritario es cumplir todos los requisitos funcionales y de evaluación sin incorporar tecnologías ni funcionalidades que amplíen innecesariamente el alcance.


## 2. Restricciones y decisiones de alcance
- Tecnologías permitidas: HTML y Tailwind CSS. Se podrá añadir CSS propio solo si es necesario y está justificado.
- No utilizar React, Vue, Angular, frameworks JavaScript, librerías de componentes ni herramientas ajenas al enunciado.
- Para mantener el alcance estrictamente solicitado, las interacciones se resolverán mediante navegación entre páginas y controles HTML nativos. No se implementará lógica de backend ni procesamiento real de pedidos o pagos.
- El carrito mostrará tres productos de ejemplo. El checkout será un prototipo visual de tres pasos, no una pasarela de pago real.
- La navbar y el footer deberán mantener el mismo diseño y contenido en las cinco vistas. Al trabajar con HTML estático, se replicará su marcado en cada archivo y se comprobará su consistencia.
- Se priorizarán imágenes optimizadas, marcado semántico, carga ligera y una maquetación sencilla para alcanzar al menos 80 puntos en PageSpeed Insights, con objetivo ideal superior a 90.
## 3. Requisitos que debemos cubrir

### Páginas y contenido
1. **Home (`index.html`)**
   - Navbar con logo, búsqueda y acceso/menú de cuenta.
   - Hero para campaña o productos destacados.
   - Sección horizontal de nuevos lanzamientos.
   - Sección horizontal de más vendidos.
   - Footer con categorías, enlaces legales y contacto.
2. **Catálogo (`catalogo.html`)**
   - Navbar y footer compartidos.
   - Filtros de categoría y talla.
   - Rejilla de referencia de 4 columnas × 5 filas, con 20 productos visibles en escritorio.
   - Adaptación de filtros y rejilla a tablet y móvil.
3. **Producto (`producto.html`)**
   - Navbar y footer compartidos.
   - Diseño de dos columnas en escritorio: imagen (aproximadamente el 50 %) e información.
   - Nombre, referencia, talla, precio, selector de cantidad y botón «Añadir al carrito».
   - Descripción detallada con materiales y usos recomendados.
   - Datos estructurados Schema.org de tipo Product.
4. **Carrito (`carrito.html`)**
   - Navbar y footer compartidos.
   - Página completa, no panel lateral.
   - Tres productos de ejemplo, cada uno con miniatura, precio unitario, cantidad y total de línea.
   - Resumen con subtotal, impuestos y total.
   - Botón «Comprar» que conduzca al checkout.
5. **Checkout (`checkout.html`)**
   - Navbar y footer compartidos.
   - Formulario organizado en tres pasos/secciones:
     1. Datos personales.
     2. Dirección de entrega.
     3. Pago con tarjeta.
   - Campos HTML adecuados, etiquetas asociadas, tipos de entrada y atributos de validación nativos cuando proceda.
   - Aclarar visualmente que se trata de una demostración y no solicitar ni procesar datos bancarios reales.
### Requisitos transversales
- HTML semántico y landmarks correctos en todas las páginas: header, nav, main, section, footer, form, etc., según corresponda.
- Tailwind CSS aplicado de forma coherente.
- Diseño responsive para móvil, tablet y escritorio, sin desbordamientos ni scroll horizontal.
- Navbar y footer consistentes y presentes en las cinco vistas.
- Navegación funcional entre las cinco páginas.
- SEO: títulos únicos, metadescripciones, jerarquía correcta de encabezados, contenido indexable, enlaces descriptivos, textos alternativos e idioma del documento.
- Schema.org: Organization en la página principal y Product en la ficha de producto, con propiedades coherentes con el contenido visible.
- Git colaborativo: ramas por vista o funcionalidad, commits descriptivos, actualización desde main, PR antes de integrar y resolución consensuada de conflictos.
- Publicación del proyecto y medición con PageSpeed Insights: mínimo 80 puntos; objetivo superior a 90.
- Entrega de al menos cinco archivos HTML y estilos compartidos.
## 4. Plan por fases

### Fase 1. Preparación del repositorio y coordinación del equipo

**Qué haremos:**
- Abrir la plantilla html-hello en Codespaces o entorno local.
- Crear un repositorio nuevo en GitHub y configurar el remoto origin.
- Revisar la estructura inicial y comprobar cómo está configurado Tailwind en la plantilla, sin cambiar tecnologías ni añadir dependencias innecesarias.
- Acordar la identidad visual de la marca: nombre ficticio si no se proporciona, paleta, tipografías disponibles, estilo de fotografía y tono de los textos.
- Definir responsables y reparto de vistas/funcionalidades entre las dos personas.
- Establecer una rama de trabajo por vista o funcionalidad y las reglas de integración.
**Resultado esperado:**
- Repositorio nuevo operativo, entorno entendido, responsabilidades acordadas y estrategia Git definida.
- Ningún desarrollo de páginas iniciado sin haber fijado antes la estructura y los criterios comunes.
### Fase 2. Arquitectura, diseño común y criterios SEO

**Qué haremos:**
- Definir los cinco archivos HTML y sus rutas de navegación.
- Establecer una guía visual breve para asegurar consistencia: colores, tipografía, espaciado, botones, tarjetas, bordes e imágenes.
- Definir la estructura común de navbar y footer que se replicará en todas las páginas.
- Acordar convenciones de nombres, estructura semántica, clases Tailwind y breakpoints.
- Definir desde el principio los metadatos SEO y los datos estructurados que corresponden a Home y Producto.
- Preparar una lista de comprobación responsive y de accesibilidad básica para usar durante el desarrollo.
**Resultado esperado:**
- Arquitectura y diseño común acordados, con decisiones suficientes para que las páginas desarrolladas en paralelo encajen visual y técnicamente.
### Fase 3. Estructura base y componentes compartidos

**Qué haremos:**
- Crear los cinco archivos HTML con estructura documental correcta y enlaces entre ellos.
- Implementar la navbar y el footer con el mismo marcado, contenido y comportamiento visual en todas las páginas.
- Configurar metadatos básicos por página: lang, charset, viewport, título y descripción.
- Definir estilos y patrones Tailwind reutilizables para contenedores, botones, tarjetas, formularios y espaciados.
- Comprobar navegación global y rutas de recursos.
**Resultado esperado:**
- Las cinco páginas existen, comparten la estructura visual común y permiten desplazarse entre las distintas vistas, aunque su contenido específico pueda estar pendiente.
### Fase 4. Desarrollo de Home y Catálogo

**Qué haremos:**
- Construir Home con hero, campaña, nuevos lanzamientos, más vendidos y footer completo.
- Construir Catálogo con filtros visibles de categoría y talla y una cuadrícula de 20 productos.
- Utilizar tarjetas de producto coherentes entre Home y Catálogo.
- Incorporar textos, imágenes y enlaces descriptivos, evitando contenido vacío o meramente decorativo.
- Aplicar diseño responsive a ambas páginas.
**Resultado esperado:**
- Home y Catálogo completos, navegables y visualmente coherentes con la guía de diseño.
### Fase 5. Desarrollo de la ficha de Producto

**Qué haremos:**
- Crear la composición de dos columnas con imagen y datos principales.
- Añadir nombre, referencia, talla, precio, selector de cantidad y botón para añadir al carrito.
- Incorporar descripción, materiales y escenarios de uso.
- Añadir marcado Schema.org Product mediante JSON-LD o microdatos, con información que coincida con el contenido visible.
- Enlazar la acción de añadir al carrito con la vista de carrito como flujo demostrativo, sin simular persistencia real.
**Resultado esperado:**
- Ficha de producto completa, responsive, enlazada con el carrito y con datos estructurados válidos y coherentes.
### Fase 6. Desarrollo del Carrito y Checkout

**Qué haremos:**
- Crear la página completa del carrito con tres productos de ejemplo.
- Mostrar miniatura, precio unitario, cantidad y total por línea.
- Incluir subtotal, impuestos y total de forma clara y consistente.
- Enlazar el botón «Comprar» con Checkout.
- Crear Checkout con tres bloques/pasos claramente diferenciados: datos personales, dirección y pago con tarjeta.
- Usar controles HTML apropiados, etiquetas visibles y atributos como required, type, autocomplete y inputmode cuando correspondan.
- Indicar que el pago es ficticio y no introducir procesamiento de datos financieros reales.
- Aplicar diseño responsive a ambas vistas.
**Resultado esperado:**
- Flujo visual completo desde Producto → Carrito → Checkout, con todos los campos y datos solicitados por el enunciado.
### Fase 7. Integración colaborativa con Git

**Qué haremos:**
- Trabajar cada vista o funcionalidad en su propia rama (feature/home, feature/catalogo, feature/producto, feature/carrito, feature/checkout, o ramas compartidas acordadas).
- Realizar commits frecuentes, pequeños y descriptivos.
- Antes de abrir cada PR, actualizar la rama con main y resolver los conflictos con la otra persona.
- Abrir una PR por cada parte importante, describiendo contenido, archivos afectados y comprobaciones realizadas.
- Revisar las PR en equipo y comprobar que la integración no rompe páginas, rutas, estilos ni componentes compartidos.
- Integrar en main únicamente mediante PR aprobadas. No trabajar directamente en main ni utilizar force-push.
**Resultado esperado:**
- Historial Git claro y verificable, ramas y PR que demuestren colaboración real, e integración estable de todas las vistas.
### Fase 8. Revisión SEO, semántica, Schema.org y responsive

**Qué haremos:**
- Revisar las cinco páginas con una checklist común:
  - Landmarks y etiquetas semánticas correctas.
  - Un main principal por página y jerarquía lógica de encabezados.
  - Título y metadescripción únicos.
  - Enlaces con texto comprensible y navegación completa.
  - Imágenes con alt apropiado; imágenes decorativas con alt vacío.
  - Idioma del documento y metadatos técnicos.
  - Datos estructurados de Organization y Product válidos.
- Probar cada vista en anchuras representativas de móvil, tablet y escritorio.
- Corregir desbordamientos, textos cortados, controles difíciles de usar y rejillas que no se adapten.
- Revisar accesibilidad básica: contraste, foco visible, etiquetas de formularios y botones/enlaces con propósito claro.
**Resultado esperado:**
- Cinco vistas consistentes, semánticas, indexables y utilizables en los tres tamaños de pantalla.
### Fase 9. Rendimiento, publicación y validación final

**Qué haremos:**
- Optimizar imágenes (dimensiones adecuadas, formatos eficientes y peso reducido).
- Evitar recursos, scripts, fuentes y dependencias innecesarias.
- Revisar que Tailwind no esté generando una carga excesiva y que los estilos compartidos se sirvan correctamente.
- Publicar el prototipo mediante el sistema acordado (por ejemplo, GitHub Pages, si es compatible con la plantilla).
- Ejecutar PageSpeed Insights sobre la URL pública, revisando especialmente rendimiento y buenas prácticas.
- Corregir los problemas prioritarios y repetir la medición hasta alcanzar al menos 80 puntos, intentando superar 90.
- Comprobar enlaces, rutas, imágenes, formularios, consola/errores visibles y navegación de principio a fin.
**Resultado esperado:**
- URL pública funcional, cinco páginas accesibles y resultado de PageSpeed Insights documentado con una puntuación mínima de 80.
### Fase 10. Auditoría de entregables y cierre

**Qué haremos:**
- Contrastar el proyecto con todos los requisitos del enunciado y la rúbrica.
- Verificar que el repositorio contiene al menos cinco HTML y los estilos compartidos.
- Revisar que las cinco vistas están enlazadas y que navbar/footer aparecen en todas.
- Confirmar que las PR, ramas y commits son visibles en GitHub.
- Comprobar que no se han añadido tecnologías no permitidas.
- Dejar identificados el enlace al repositorio, la URL desplegada y el resultado de PageSpeed Insights.
**Resultado esperado:**
- Entrega completa, ordenada y demostrable, con evidencias de cumplimiento de cada criterio de evaluación.
## 5. Matriz de trazabilidad: rúbrica y fases

| Criterio de evaluación | Cómo lo cubriremos | Fases |
|---|---|---|
| HTML semántico | Landmarks, etiquetas adecuadas, jerarquía de encabezados y formularios semánticos en todas las vistas | 2, 3, 8 |
| Tailwind CSS | Utilidades coherentes, patrones compartidos y uso exclusivo de tecnologías permitidas | 1, 2, 3, 4, 5, 6, 8 |
| Layout y componentes | Diseño claro; navbar y footer consistentes; contenido específico de cada una de las cinco vistas | 2, 3, 4, 5, 6 |
| Diseño responsive | Adaptación móvil, tablet y escritorio; pruebas y correcciones en todas las vistas | 2, 4, 5, 6, 8 |
| Schema.org | Organization en Home y Product en ficha de producto, validados y coherentes con el contenido visible | 2, 4, 5, 8 |
| Flujo con Git | Ramas por vista/funcionalidad, commits frecuentes, actualización desde main, PR y resolución consensuada de conflictos | 1, 7, 10 |
| PageSpeed Insights | Optimización, publicación, medición y corrección hasta lograr ≥80 (objetivo >90) | 9 |
| Entregables | Cinco HTML como mínimo, estilos compartidos y enlaces entre las páginas | 3, 4, 5, 6, 9, 10 |


## 6. Criterios de aceptación antes de entregar
- [ ] Existen al menos cinco archivos HTML: Home, Catálogo, Producto, Carrito y Checkout.
- [ ] Las cinco páginas están enlazadas y la navegación funciona.
- [ ] Navbar y footer aparecen de forma consistente en todas las vistas.
- [ ] Home contiene hero, nuevos lanzamientos y más vendidos.
- [ ] Catálogo contiene filtros de categoría y talla y 20 productos de referencia en una cuadrícula 4×5 en escritorio.
- [ ] Producto incluye imagen, nombre, referencia, talla, precio, cantidad, botón y descripción con materiales y usos.
- [ ] Carrito muestra tres productos, importes por línea, subtotal, impuestos, total y botón «Comprar».
- [ ] Checkout presenta los tres pasos y los campos correspondientes.
- [ ] El HTML es semántico y el SEO básico está trabajado en todas las páginas.
- [ ] Schema.org está implementado donde corresponde.
- [ ] Las cinco vistas funcionan en móvil, tablet y escritorio sin scroll horizontal no deseado.
- [ ] No se han incorporado React ni otras tecnologías fuera del alcance.
- [ ] El repositorio evidencia ramas, commits descriptivos y PR por partes importantes.
- [ ] El proyecto está publicado y PageSpeed Insights alcanza al menos 80 puntos.

## 7. Orden recomendado de ejecución
El trabajo debe avanzar en este orden para reducir retrabajo: preparación y acuerdos → arquitectura y diseño común → estructura compartida → páginas principales → integración Git → auditoría transversal → publicación y rendimiento → checklist final.

Aunque algunas páginas puedan desarrollarse en paralelo, nadie debería definir componentes, estilos o convenciones comunes de forma independiente. La guía visual, las rutas, la navbar y el footer deben acordarse antes de repartir el desarrollo.