# Da Vincy Codex · RPPv5 · FULL FINAL

## 📋 Descripción del Proyecto

Plantilla web profesional y formal para gestión de proyectos, optimizada para entornos corporativos y presentaciones empresariales.

## ✨ Características Principales

- 🎨 **Diseño Corporativo**: Estilo formal y profesional con paleta de colores sobria
- 🧭 **Navegación Intuitiva**: Sidebar fijo + barra superior sticky
- 📊 **Panel Gantt Interactivo**: Seguimiento de fases del proyecto
- 📋 **Sistema de Copiado**: Botones integrados para copiar contenido
- 💬 **Glosario Técnico**: Tooltips informativos sobre conceptos
- 📱 **Responsive Design**: Adaptable a dispositivos móviles
- 🌓 **Tema Dual**: Modo claro/oscuro con persistencia

## 🚀 Funcionalidades

### Secciones Principales
- **Introducción**: Descripción general del proyecto
- **Panel Gantt**: Seguimiento de fases (Discovery, Scoping, Build, QA, Launch)
- **Entregables**: Lista detallada de productos del proyecto
- **Biblioteca & Copy**: Snippets reutilizables con funcionalidad de copiado
- **Glosario Técnico**: Definiciones de términos técnicos
- **Registro de Cambios**: LOG de actualizaciones y mejoras
- **AI Boost**: Recursos de inteligencia artificial

### Características Técnicas
- HTML5 semántico
- CSS3 con variables personalizables
- JavaScript vanilla para funcionalidades interactivas
- Clipboard API para copiado de texto
- LocalStorage para persistencia de preferencias
- Intersection Observer para navegación activa

## 🛠️ Instalación y Uso

1. **Clonar el repositorio:**
   ```bash
   git clone [URL_DEL_REPOSITORIO]
   cd davincy_codex
   ```

2. **Abrir en el navegador:**
   ```bash
   start full.html
   # o simplemente hacer doble clic en full.html
   ```

3. **Personalizar:**
   - Modificar variables CSS en `:root`
   - Editar contenido en las secciones HTML
   - Ajustar funcionalidades JavaScript según necesidades

## 🎯 Casos de Uso

- **Gestión de Proyectos**: Seguimiento de fases y entregables
- **Presentaciones Empresariales**: Interfaz profesional para clientes
- **Documentación Técnica**: Organización de información del proyecto
- **Portafolio Profesional**: Muestra de capacidades técnicas
- **Herramienta de Productividad**: Gestión de tareas y recursos

## 🔧 Personalización

### Colores y Temas
```css
:root {
  --bg: #ffffff;           /* Fondo principal */
  --ink: #1a1a1a;         /* Texto principal */
  --accent: #1f2937;      /* Color de acento */
  --panel: #f9fafb;       /* Fondo de paneles */
  --border: #e5e7eb;      /* Bordes */
}
```

### Funcionalidades JavaScript
- `expandAll()` / `collapseAll()`: Control de secciones
- `copyById(id)`: Copiar contenido por ID
- `copyText(selector)`: Copiar texto por selector
- `recalc()`: Recalcular progreso del Gantt

## 📱 Responsive Design

- **Desktop**: Sidebar fijo de 280px
- **Tablet/Mobile**: Sidebar colapsable con menú hamburguesa
- **Breakpoint**: 980px para transición responsive

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👨‍💻 Autor

**Da Vincy** - Desarrollador del Codex RPPv5

## 📞 Contacto

- **Proyecto**: [Link al repositorio]
- **Issues**: [Link a issues del repositorio]

---

*Optimizado para foco y ejecución en entornos profesionales*
