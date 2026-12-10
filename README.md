# HTML Mind Maps

Aplicación web estática para explorar mapas conceptuales y mapas mentales interactivos. El proyecto está pensado como un recurso visual y educativo para organizar contenidos de ingeniería de datos, DataOps y oportunidades profesionales para Data Engineers.

La interfaz se renderiza directamente en el navegador con [D3.js](https://d3js.org/) y no requiere un backend ni un proceso de compilación.

## Características

- Mapa conceptual jerárquico con relaciones etiquetadas entre nodos.
- Mapa mental radial para una vista rápida de las ideas principales.
- Zoom, desplazamiento, reacomodo y centrado de los mapas.
- Expansión y contracción de ramas.
- Recorrido guiado nodo a nodo con los controles «Atrás» y «Adelantar».
- Ajuste del espaciado entre nodos.
- Vista de pantalla completa para cada mapa.
- Modo oscuro y modo claro.
- Editor integrado para modificar los datos de ambos mapas.
- Importación y exportación de archivos JSON.
- Persistencia de cambios en `localStorage`.
- Diseño adaptable para pantallas pequeñas y grandes.

## Cómo ejecutar

### Opción 1: abrir directamente

Abre `index.html` en un navegador moderno.

> La aplicación carga D3.js desde jsDelivr, por lo que necesita conexión a internet al menos la primera vez que se abre, salvo que el recurso esté disponible en caché.

## Uso de la interfaz

### Mapas

En ambos mapas puedes:

- hacer clic en los nodos para enfocar una rama;
- arrastrar el lienzo para desplazarte;
- arrastrar nodos para reacomodarlos;
- usar `+`, `−` y «Centrar» para controlar el zoom;
- seleccionar «Ver mapa completo» para ajustar la vista al contenido;
- usar «Abrir todos» o «Cerrar todos» para cambiar la profundidad visible;
- modificar el espaciado con el control deslizante;
- entrar en pantalla completa.

El mapa conceptual muestra etiquetas sobre las relaciones, mientras que el mapa mental enfatiza la estructura radial y la agrupación visual por colores.

### Editor JSON

La sección **Editor de datos de los mapas** permite:

1. editar el JSON directamente;
2. seleccionar **Aplicar cambios** para validar y mostrar los nuevos mapas;
3. usar **Cargar JSON** para importar un archivo desde el equipo;
4. usar **Descargar JSON** para guardar el estado actual;
5. seleccionar **Restaurar datos iniciales** para eliminar los cambios guardados en el navegador.

Los cambios aplicados se guardan en `localStorage`, por lo que permanecen al volver a abrir la aplicación en el mismo navegador y origen.

## Formato de datos

El JSON debe contener exactamente dos árboles principales: `conceptMap` y `mindMap`.

### Mapa conceptual

Cada nodo del mapa conceptual usa `id` como identificador único. `title`, `edgeLabel`, `bullets` y `children` describen el contenido y sus relaciones.

```json
{
  "conceptMap": {
    "id": "ROOT",
    "title": "Tema principal",
    "edgeLabel": "",
    "bullets": ["Idea relevante"],
    "children": [
      {
        "id": "BRANCH_1",
        "title": "Primera rama",
        "edgeLabel": "se relaciona con",
        "bullets": ["Detalle de la rama"],
        "children": []
      }
    ]
  }
}
```

### Mapa mental

Cada nodo del mapa mental usa `name`. `color` es opcional y `children` contiene las ramas descendientes.

```json
{
  "mindMap": {
    "name": "Tema principal",
    "color": "#38bdf8",
    "children": [
      {
        "name": "Primera rama",
        "color": "#22c55e",
        "children": []
      }
    ]
  }
}
```

Al aplicar o cargar datos, la aplicación comprueba que:

- existan `conceptMap` y `mindMap`;
- cada nodo sea un objeto;
- cada nodo conceptual tenga un `id` no vacío y único;
- cada nodo mental tenga un `name` no vacío;
- `children` sea una lista cuando esté presente;
- `bullets` sea una lista cuando esté presente.

## Personalización y desarrollo

No hay dependencias locales, `package.json`, bundler ni paso de compilación. Para modificar el proyecto:

1. edita `index.html` para cambiar la interfaz, estilos o comportamiento;
2. actualiza los datasets JSON para preparar nuevos contenidos;
3. abre o recarga la aplicación en el navegador;
4. si antes aplicaste cambios desde el editor, utiliza «Restaurar datos iniciales» o limpia el `localStorage` para comprobar los valores embebidos en `index.html`.

La versión de D3 utilizada se carga desde CDN:

```html
<script src="https://cdn.jsdelivr.net/npm/d3@7"></script>
```

## Licencia

Este repositorio no incluye actualmente un archivo de licencia. Añade una licencia antes de distribuirlo o reutilizarlo fuera del contexto previsto.
