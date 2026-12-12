---
layout: home
title: "Bit?cora de redes"
author: Daniel
---

## Del terminal al navegador

Soy Daniel y estudio **Administraci?n de Sistemas Inform?ticos en Red**. Aqu? anoto c?mo compruebo cada paso de una pr?ctica. Si una p?gina carga sin estilos, ?el problema est? en el servidor o en la ruta del CSS?

![El navegador solicita una p?gina y recibe HTML]({{ '/assets/http.svg' | relative_url }})

### Mi m?todo

1. Reproduzco el fallo con un ejemplo peque?o.
2. Cambio *una sola variable*.
3. Comparo la respuesta con lo que esperaba.

| Pregunta | Primera comprobaci?n |
| --- | --- |
| ?En qu? m?quina estoy? | `hostname` |
| ?Qu? se ha generado? | `ls _site` |
| ?Responde la web? | `curl -I http://localhost/` |

> Una portada que carga no garantiza que funcionen los enlaces internos.

---

[Explorar el laboratorio]({{ '/laboratorio/' | relative_url }}) ? [Manual de Jekyll](https://jekyllrb.com/docs/)
