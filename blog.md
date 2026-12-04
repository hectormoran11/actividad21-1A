---
layout: page
title: Noticias y crónicas
author: Héctor Morán
permalink: /blog/
---

# Noticias y crónicas del club

Aquí recopilamos las **crónicas de partidos**, las novedades del club y los avisos para las familias.

## Próximos partidos

| Fecha | Rival | Categoría | Lugar |
|-------|-------|-----------|-------|
| 12 dic | CB Marea | Infantil | Pabellón Norte |
| 13 dic | CB Faro | Senior masculino | Pabellón Central |
| 19 dic | CB Puerto | Cadete | Fuera |

## Qué llevar a los partidos

- Equipación completa del club
- Botella de agua
- Zapatillas de pabellón (**nunca** las de calle)
- Tarjeta de socio

> Recordatorio: los jugadores deben llegar 30 minutos antes del inicio.

---

## Todas las publicaciones

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%d/%m/%Y" }}
{% endfor %}

![Pabellón durante un partido]({{ "/assets/images/portada/pabellon.JPG" | relative_url }})
