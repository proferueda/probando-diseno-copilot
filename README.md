# Fundación Patitas Felices - Sitio Web

Sitio web HTML5 + CSS3 puro (sin JavaScript) para la Fundación Patitas Felices, una organización dedicada al rescate y adopción de animales.

## 📋 Características del Proyecto

### Páginas Implementadas
- **index.html** - Página principal con:
  - Hero con carrusel CSS de 5 imágenes (cambio automático cada 3 segundos)
  - Sección de misión (≤150 palabras)
  - 4 tarjetas informativas
  - Sección Visión/Misión en 2 columnas (>768px)
  - Galería de 8 imágenes

- **adopciones.html** - Página de adopciones con:
  - Grid de 10 tarjetas de mascotas
  - 8 mascotas disponibles para adopción
  - 2 mascotas ya adoptadas (historias de éxito)

- **contacto.html** - Página de contacto con:
  - Formulario de contacto estilizado con CSS
  - Enlaces a redes sociales
  - Información de contacto

- **perfil-*.html** (3 páginas) - Perfiles detallados:
  - perfil-max.html
  - perfil-luna.html
  - perfil-rocky.html
  - Cada uno incluye: foto principal, datos completos, CTA, carrusel de 3 fotos

### Estructura del Proyecto
```
probando-diseno-copilot/
├── index.html
├── adopciones.html
├── contacto.html
├── perfil-max.html
├── perfil-luna.html
├── perfil-rocky.html
├── styles.css
├── assets/
│   └── images/
│       ├── hero-1.svg a hero-5.svg
│       ├── gallery-1.svg a gallery-8.svg
│       └── pet-1.svg a pet-10.svg
└── README.md
```

## 🎨 Diseño y Estilo

### Paleta de Colores Cálidos
- **Primario**: #FF9966 (Coral cálido)
- **Primario claro**: #FFCC99 (Melocotón claro)
- **Primario oscuro**: #CC6633 (Terracota oscuro)
- **Secundario**: #FFB380 (Naranja suave)
- **Fondo alternativo**: #FFF5EB (Blanco cálido)
- **Éxito**: #4CAF50 (Verde para mascotas adoptadas)

### Tipografía (Google Fonts)
- **Títulos**: Poppins (400, 600, 700)
- **Cuerpo**: Open Sans (400, 600)

### Variables CSS
El proyecto utiliza CSS Custom Properties para mantener consistencia:
```css
:root {
  --color-primary: #FF9966;
  --font-primary: 'Poppins', sans-serif;
  --space-md: 1.5rem;
  /* ... más variables */
}
```

## 📱 Responsive Design

### Mobile-First
El diseño sigue el enfoque mobile-first con breakpoints en:
- **480px**: Tablets pequeños y teléfonos en horizontal
- **768px**: Tablets y diseño de 2 columnas
- **1024px**: Escritorio y diseño de 4 columnas

### Media Queries Implementados
```css
@media (min-width: 480px) { /* ... */ }
@media (min-width: 768px) { /* ... */ }
@media (min-width: 1024px) { /* ... */ }
```

## ♿ Accesibilidad (WCAG AA)

### Características de Accesibilidad
- ✅ HTML semántico (header, nav, main, section, article, footer)
- ✅ Enlaces "Skip to main content" para navegación por teclado
- ✅ Atributos ARIA apropiados (aria-label, aria-current, role)
- ✅ Texto alternativo descriptivo en todas las imágenes
- ✅ Jerarquía de encabezados correcta (h1-h4)
- ✅ Contraste de color suficiente (cumple WCAG AA)
- ✅ Estados de enfoque visibles para navegación por teclado
- ✅ Formularios con labels asociados correctamente
- ✅ Indicadores visuales de estado (disponible/adoptado)

### Validación
Todas las páginas han sido validadas para:
- DOCTYPE HTML5
- Atributo lang="es"
- Meta viewport para responsive
- Alt text en todas las imágenes
- Uso apropiado de elementos semánticos

## 🎭 Características CSS Avanzadas

### Carrusel Puro CSS
Los carruseles utilizan animaciones CSS sin JavaScript:
```css
@keyframes carousel-fade {
  0%, 20% { opacity: 1; z-index: 1; }
  20.01%, 100% { opacity: 0; z-index: 0; }
}
```

### Técnicas CSS Utilizadas
- **CSS Grid**: Para layouts de tarjetas y galerías
- **Flexbox**: Para navegación y alineación
- **CSS Animations**: Para carruseles automáticos
- **CSS Transitions**: Para efectos hover
- **clamp()**: Para tipografía fluida responsive
- **aspect-ratio**: Para mantener proporciones de imágenes
- **Custom Properties**: Para tematización consistente

## 🖼️ Imágenes

Las imágenes son placeholders SVG generados que incluyen:
- 5 imágenes hero para el carrusel
- 8 imágenes para la galería
- 10 imágenes de mascotas para adopción
- Diseños simples con iconos y texto

## 🌐 Navegación

### Menú Principal
- Inicio
- Adopciones
- Contacto

### Footer
- Información sobre la fundación
- Datos de contacto
- Enlaces rápidos
- Presente en todas las páginas

## 📝 Contenido

### Sección Misión
Texto de 107 palabras (cumple requisito de ≤150 palabras) que describe:
- Propósito de la fundación
- Servicios ofrecidos
- Compromiso con los animales
- Visión de futuro

### Tarjetas Informativas
1. **Adopta**: Información sobre adopción
2. **Voluntariado**: Cómo colaborar como voluntario
3. **Dona**: Información sobre donaciones
4. **Difunde**: Promoción en redes sociales

### Perfiles de Mascotas
Cada perfil incluye:
- Foto principal
- Datos completos (especie, raza, edad, tamaño, sexo, color, salud)
- Descripción de personalidad
- Características destacadas
- Carrusel de 3 fotos
- CTA para adopción
- Requisitos para adoptar

## 🚀 Cómo Usar

1. Clonar el repositorio
2. Abrir `index.html` en un navegador web
3. Navegar por las diferentes páginas
4. No requiere servidor web (puede abrirse directamente desde el sistema de archivos)

### Opcional: Servidor Local
```bash
# Python 3
python3 -m http.server 8080

# Luego visitar http://localhost:8080
```

## 📊 Estadísticas del Proyecto

- **Total de archivos HTML**: 6
- **Total de imágenes**: 23 SVGs
- **Líneas de CSS**: ~800+
- **Variables CSS**: 20+
- **Media queries**: 4
- **ARIA attributes**: 100+
- **Alt texts**: 35+

## 🎯 Cumplimiento de Requisitos

✅ Maqueta HTML5 + CSS3 (sin JavaScript)  
✅ Mobile-first  
✅ WCAG AA compliant  
✅ CSS puro (sin frameworks)  
✅ Paleta cálida  
✅ Google Fonts  
✅ Hero con carrusel 3s (5 imágenes)  
✅ Misión ≤150 palabras  
✅ 4 cards informativas  
✅ Visión|Misión 2 columnas >768px  
✅ Galería de imágenes  
✅ Grid adopciones ≥8 tarjetas (10 creadas)  
✅ ≥2 mascotas adoptadas (2 incluidas)  
✅ ≥3 perfiles (3 creados)  
✅ Formulario contacto + RRSS  
✅ Footer común  
✅ HTML semántico  
✅ CSS variables  
✅ Media queries (480/768/1024)  
✅ clamp() para tipografía  
✅ aspect-ratio para imágenes  
✅ Alt text en todas las imágenes  
✅ Contraste adecuado  
✅ ARIA labels  
✅ Comentarios en código  

## 📄 Licencia

Este proyecto es un ejemplo educativo para demostración de HTML5 y CSS3.

## 👥 Autor

Desarrollado para Fundación Patitas Felices