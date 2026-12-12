---
layout: home
title: "Bitácora de redes"
author: Daniel
---

## Del terminal al navegador

Soy Daniel y estudio **Administración de Sistemas Informáticos en Red**. Aquí anoto cómo compruebo cada paso de una práctica. Si una página carga sin estilos, ¿el problema está en el servidor o en la ruta del CSS?

![El navegador solicita una página y recibe HTML]({{ '/assets/http.svg' | relative_url }})

### Mi método

1. Reproduzco el fallo con un ejemplo pequeño.
2. Cambio *una sola variable*.
3. Comparo la respuesta con lo que esperaba.

| Pregunta | Primera comprobación |
| --- | --- |
| ¿En qué máquina estoy? | `hostname` |
| ¿Qué se ha generado? | `ls _site` |
| ¿Responde la web? | `curl -I http://localhost/` |

> Una portada que carga no garantiza que funcionen los enlaces internos.

---

[Explorar el laboratorio]({{ '/laboratorio/' | relative_url }}) — [Manual de Jekyll](https://jekyllrb.com/docs/)
