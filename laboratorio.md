---
layout: page
title: "Laboratorio"
author: Daniel
permalink: /laboratorio/
---

## Antes de publicar

Uso esta lista para evitar copiar el proyecto completo al servidor.

| Paso | Qué espero encontrar |
| --- | --- |
| Identificar el equipo con `hostname` | El nodo de la práctica |
| Compilar con `bundle exec jekyll build` | La carpeta **_site** |
| Revisar `_site/assets/` | Estilos y diagramas |

### Prueba rápida

```bash
test -s _site/index.html && test -s _site/404.html && echo "Portada y error disponibles"
```

> Esta prueba solo comprueba que los archivos existen y tienen contenido.

Después abro una entrada y pruebo una ruta inventada. [Volver a la portada]({{ '/' | relative_url }})
