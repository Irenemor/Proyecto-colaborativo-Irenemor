
# Maison Élise — Guía de diseño

## 1. Identidad de marca

- Nombre: Maison Élise.
- Marca ficticia de moda francesa.
- Eslogan: L'élégance au quotidien.
- Estilo: elegante, moderno, minimalista y atemporal.
- Idioma de la tienda: español.
- Moneda: EUR (€).

## 2. Paleta de colores

| Elemento | Color |
|---|---|
| Fondo principal | #F8F5EF |
| Fondo secundario | #D8CBB8 |
| Elementos decorativos | #A4937E |
| Texto y botones | #242424 |
| Blanco | #FFFFFF |

## 3. Tipografía

- Títulos: Georgia, serif.
- Textos generales: Arial, sans-serif.
- Botones: Arial, sans-serif.

## 4. Tecnologías

- HTML5 semántico.
- Tailwind CSS v4.
- CSS adicional compartido cuando sea necesario.
- Sin React ni otros frameworks.
- Sin lógica JavaScript para las interacciones.
- Sin backend ni procesamiento real de pagos.

## 5. Estructura de archivos

- index.html: página de inicio.
- catalogo.html: catálogo de productos.
- producto.html: ficha de producto.
- carrito.html: carrito de compra.
- checkout.html: formulario de pago.
- assets/css/styles.css: estilos compartidos.
- assets/images/: imágenes del proyecto.

## 6. Navbar compartida

Todas las páginas incluirán:

- Logotipo Maison Élise enlazado a index.html.
- Barra de búsqueda de demostración.
- Menú de cuenta de usuario.
- Acceso al carrito.
- Menú de navegación:
  - Inicio.
  - Catálogo.
  - Calzado.
  - Camisas.
  - Pantalones.
  - Accesorios.

## 7. Footer compartido

Todas las páginas incluirán:

- Categorías de productos.
- Términos y condiciones.
- Política de privacidad.
- Información sobre la marca.
- Contacto.
- Copyright de Maison Élise.

## 8. Diseño responsive

- Móvil: menos de 640 px.
- Tablet: desde 640 px.
- Escritorio: desde 1024 px.
- Catálogo móvil: 2 columnas.
- Catálogo tablet: 3 columnas.
- Catálogo escritorio: 4 columnas.
- Ficha de producto móvil: una columna.
- Ficha de producto escritorio: dos columnas.
- Sin desbordamiento horizontal de página.

## 9. Componentes visuales

- Botones oscuros con texto blanco.
- Tarjetas de producto minimalistas.
- Fotografías de moda en tonos neutros.
- Bordes discretos.
- Espaciado amplio y consistente.
- Precios con dos decimales y símbolo €.
- Navbar y footer idénticos en todas las vistas.

## 10. SEO y accesibilidad

- Título y descripción únicos por página.
- HTML semántico.
- Textos alternativos en imágenes.
- Etiquetas asociadas a formularios.
- Contraste adecuado.
- Foco visible en controles interactivos.
- Schema.org Organization en Home.
- Schema.org Product en la ficha de producto.

## 11. Reparto de responsabilidades

Cristina:
- Home.
- Catálogo.
- Vista de producto.

Irene:
- Carrito.
- Checkout.

Responsabilidades compartidas:
- Identidad visual.
- Navbar y footer.
- Integración de páginas.
- SEO y accesibilidad.
- Rendimiento y PageSpeed Insights.
- Validación y entrega final.

## 12. Flujo de trabajo Git

- No trabajar directamente en main.
- Crear una rama por vista o funcionalidad.
- Realizar commits frecuentes y descriptivos.
- Actualizar las ramas desde main antes de abrir PR.
- Revisar las pull requests en equipo.
- No utilizar force-push.
- Resolver conflictos de forma consensuada.
