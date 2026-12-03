# capitan.dev.ar

Portada de **Capitán RioPla**, la app náutica para navegar a vela en el Río de la Plata, entre San Fernando, San Isidro y Buenos Aires.

- Portada: https://capitan.dev.ar
- App: https://erbenzo.github.io/capitan-rdlp/ (repo [`capitan-rdlp`](https://github.com/erbenzo/capitan-rdlp))

## Contenido

| Archivo | Para qué |
|---|---|
| `index.html` | La portada. Un solo archivo, sin dependencias externas. |
| `manual/index.html` | Manual de uso, copiado del que trae la app (`CP_MANUAL_HTML` de `capitan-rdlp`). Al cambiar el manual en la app, hay que volver a copiarlo. Se ve en capitan.dev.ar/manual/. |
| `img/` | Capturas de la app (JPEG livianos). En la horizontal están tapadas las coordenadas GPS. |
| `CNAME` | Dominio propio para GitHub Pages: `capitan.dev.ar`. |
| `.nojekyll` | Publica los archivos tal cual, sin procesar con Jekyll. |

## Dominio

`capitan.dev.ar` es un subdominio gratuito de [home.dev.ar](https://home.dev.ar) (no es de NIC Argentina).
En su panel lleva un registro **CNAME → `erbenzo.github.io`**. Hay que confirmar que se sigue usando cada 90 días desde el mail que manda dev.ar.

El dominio va **solo en este repo**. No hay que ponerlo en `capitan-rdlp`: si la app cambia de dirección, el navegador la toma como otro sitio y se pierden los tracks guardados y la instalación.

---
Eduardo Benzo · erbenzo@ifts24.edu.ar
