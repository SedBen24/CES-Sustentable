# Mecánica Sustentable - Prototipo Visual

Este es un prototipo visual de un programa de gestión ambiental para talleres mecánicos, enfocado en el reciclaje de materiales y la certificación de mecánicos sustentables.

## Características

- **Sistema de autenticación**: Login con RUT y contraseña
- **Registro de residuos**: Formulario para ingresar datos de reciclaje
  - Aceite reciclado (litros)
  - Filtros reciclados (unidades)
  - Neumáticos reciclados (unidades)
- **Panel de resultados**: Visualización del puntaje sustentable y metas
- **Sistema de incentivos**: Gift cards por cumplimiento de metas
- **Certificación**: Programa de capacitación para mecánicos sustentables

## Tecnologías Utilizadas

- React 18
- Tailwind CSS
- Lucide React (iconos)
- Babel Standalone (para desarrollo sin Node.js)

## Cómo Ejecutar

### Opción 1: Abrir directamente en el navegador
1. Abre el archivo `index.html` en tu navegador web
2. ¡Listo! El prototipo se ejecutará instantáneamente

### Opción 2: Con Node.js y npm (si está disponible)
1. Instala las dependencias:
   ```bash
   npm install
   ```
2. Ejecuta el servidor de desarrollo:
   ```bash
   npm start
   ```

## Estructura del Proyecto

```
mecanica-sustentable/
├── index.html              # Versión standalone (usa esta)
├── package.json            # Configuración de dependencias
├── src/
│   ├── App.js             # Componente principal
│   ├── index.js           # Punto de entrada
│   ├── index.css          # Estilos con Tailwind
│   └── components/
│       └── ui/
│           ├── card.js      # Componente Card
│           ├── button.js    # Componente Button
│           └── progress.js  # Componente Progress
├── public/
│   └── index.html         # Template HTML para React
├── tailwind.config.js     # Configuración de Tailwind
└── postcss.config.js      # Configuración de PostCSS
```

## Funcionalidades

### Login
- Formulario de autenticación con RUT y contraseña
- Validación básica de campos requeridos

### Dashboard Principal
- **Registro de Residuos**: Formulario interactivo para ingresar datos de reciclaje
- **Panel de Resultados**: 
  - Puntaje sustentable (75/100)
  - Barra de progreso visual
  - Mensajes de retroalimentación
  - Incentivos disponibles
- **Certificación**: Información sobre el programa de certificación

## Personalización

Puedes modificar fácilmente:
- Colores en Tailwind CSS
- Textos y etiquetas
- Valores de ejemplo
- Iconos de Lucide React
- Estilos de componentes

## Notas de Desarrollo

- El proyecto incluye dos versiones: una standalone (`index.html`) y una versión completa de React
- La versión standalone usa CDN para todas las dependencias, no requiere instalación
- Los componentes UI son reutilizables y fácilmente personalizables
- Tailwind CSS se carga desde CDN para desarrollo rápido