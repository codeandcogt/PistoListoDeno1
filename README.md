
// README.md
# Medidor de Peso - Proyecto Astro

Una aplicación web para registrar y visualizar el progreso de peso corporal, construida con Astro y Tailwind CSS.

## Características

- ✅ Registro de peso con fecha y notas
- ✅ Visualización gráfica del progreso
- ✅ Estadísticas automáticas (peso actual, cambio total, promedio)
- ✅ Historial completo de registros
- ✅ Interfaz responsive y moderna
- ✅ Validación de formularios

## Instalación

1. Clona o crea un nuevo proyecto Astro:
```bash
npm create astro@latest medidor-peso
cd medidor-peso
```

2. Instala las dependencias:
```bash
npm install
```

3. Instala Tailwind CSS:
```bash
npx astro add tailwind
```

4. Copia los archivos del proyecto

5. Ejecuta el servidor de desarrollo:
```bash
npm run dev
```

## Estructura del Proyecto

```
src/
├── pages/
│   └── index.astro          # Página principal
├── components/
│   └── WeightForm.astro     # Componente del formulario
└── layouts/
    └── Layout.astro         # Layout base (opcional)
```

## Funcionalidades

### Registro de Peso
- Formulario para ingresar peso, fecha y notas opcionales
- Validación de campos obligatorios
- Fecha actual por defecto

### Estadísticas
- Peso actual (último registro)
- Cambio total desde el primer registro
- Peso promedio de todos los registros
- Número total de registros

### Visualización
- Gráfico de líneas mostrando la evolución del peso
- Puntos marcando cada medición
- Escala automática basada en los datos

### Historial
- Lista de todos los registros ordenados por fecha
- Opción para eliminar registros individuales
- Formato de fecha localizado

## Personalización

### Estilos
La aplicación usa Tailwind CSS para el diseño. Puedes personalizar:
- Colores en `tailwind.config.mjs`
- Componentes en los archivos `.astro`

### Almacenamiento
Actualmente los datos se almacenan en memoria. Para persistencia:
- Implementa localStorage en el navegador
- Conecta con una base de datos (Supabase, Firebase, etc.)
- Usa un backend con API REST

### Funcionalidades Adicionales
- Metas de peso objetivo
- Exportación de datos a CSV
- Recordatorios de pesaje
- Múltiples usuarios
- Integración con balanzas inteligentes

## Comandos Disponibles

| Comando                | Acción                                      |
| :--------------------- | :------------------------------------------ |
| `npm run dev`          | Inicia servidor de desarrollo en `localhost:4321` |
| `npm run build`        | Construye el sitio para producción en `./dist/` |
| `npm run preview`      | Previsualiza la build local antes de desplegar |

## Tecnologías Utilizadas

- **Astro**: Framework web moderno
- **Tailwind CSS**: Framework de CSS utilitario
- **JavaScript Vanilla**: Para la lógica de la aplicación
- **HTML5 Canvas**: Para el gráfico de progreso

¡Listo para empezar a medir tu progreso!