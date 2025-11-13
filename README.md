# Patitas Felices - Fundación de Rescate Animal

Sitio web estático para la Fundación Patitas Felices, dedicada al rescate, cuidado y adopción de animales.

## 🐾 Descripción

Maqueta web estática desarrollada con HTML y CSS puro (sin frameworks ni JavaScript) que presenta la misión, historia y servicios de la fundación. El sitio permite a los visitantes conocer animales disponibles para adopción y contactar con la organización.

## 📋 Características

### Páginas Implementadas

1. **Página de Inicio (index.html)**
   - Banner principal con logo y slogan
   - Carrusel automático CSS (3 segundos)
   - Visión y Misión lado a lado (responsive)
   - Secciones destacadas (Adopción, Donaciones, Voluntariado)
   - Galería de fotos
   - Testimonios de adoptantes

2. **Página de Adopción (adoptar.html)**
   - Grid responsive con 10+ animales
   - Tarjetas con información (nombre, edad, tamaño, raza, estado)
   - Distinción visual entre "Disponible" y "Adoptado"
   - Proceso de adopción explicado

3. **Perfil de Animal (perfil-animal.html)**
   - Vista detallada con foto grande
   - Características completas (edad, sexo, tamaño, salud)
   - Historia y descripción del animal
   - Carrusel horizontal de animales relacionados

4. **Página de Contacto (contacto.html)**
   - Formulario completo con validación visual CSS
   - Campos obligatorios marcados
   - Estados de error/éxito simulados
   - Información de contacto (email, teléfono, dirección)
   - Enlaces a redes sociales
   - Preguntas frecuentes

### Características Técnicas

✅ **HTML y CSS Puro** - Sin frameworks ni librerías  
✅ **Sin JavaScript** - Todas las animaciones e interacciones en CSS  
✅ **Responsive Design** - Mobile-first, adaptable a todos los dispositivos  
✅ **Carrusel CSS** - Rotación automática con @keyframes  
✅ **Validación Visual** - Estados de formulario con pseudoclases CSS  
✅ **Flexbox Footer** - Footer semántico y bien estructurado  
✅ **Accesibilidad** - Etiquetas semánticas y atributos ARIA  

## 🚀 Cómo Usar

1. Clona el repositorio
2. Abre `index.html` en tu navegador
3. No requiere instalación ni build - funciona directamente

O inicia un servidor local:

```bash
# Python 3
python3 -m http.server 8080

# Python 2
python -m SimpleHTTPServer 8080

# Node.js
npx http-server
```

## 📁 Estructura del Proyecto

```
probando-diseno-copilot/
├── index.html              # Página principal
├── adoptar.html           # Catálogo de animales
├── perfil-animal.html     # Detalle de animal
├── contacto.html          # Formulario y contacto
├── css/
│   └── styles.css        # Estilos globales
└── README.md             # Este archivo
```

## 🎨 Paleta de Colores

- **Primary**: #ff6b6b (Coral)
- **Secondary**: #4ecdc4 (Turquesa)
- **Accent**: #ffe66d (Amarillo)
- **Success**: #51cf66 (Verde)
- **Error**: #ff6b6b (Rojo)

## 📱 Responsive Breakpoints

- **Desktop**: > 768px
- **Tablet**: 768px - 480px
- **Mobile**: < 480px

## 🌟 Características CSS Destacadas

### Carrusel Automático
```css
@keyframes carousel-fade {
    0%, 20% { opacity: 1; }
    25%, 100% { opacity: 0; }
}
```

### Validación de Formularios
- `:placeholder-shown` para campos vacíos
- `:invalid` y `:valid` para validación HTML5
- Clases `.error` y `.success` para estados visuales

### Menú Mobile
- Checkbox hack para toggle sin JavaScript
- Animación de hamburger menu

## 👥 Créditos

Desarrollado para la Fundación Patitas Felices como parte del proyecto de diseño web estático.

## 📄 Licencia

© 2024 Fundación Patitas Felices - Todos los derechos reservados