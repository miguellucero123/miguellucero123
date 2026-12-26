# Miguel Ignacio Lucero Gatica

**Meteorólogo · fundador y gerente general de METGO3D SpA · analista de datos y desarrollador front-end**  
Viña del Mar, Región de Valparaíso, Chile

Más de 14 años en meteorología operacional, nivología, contaminación atmosférica, pronóstico de alta cordillera y análisis de datos. Desde agosto de 2026 dirige METGO3D SpA y opera METGO_3D VIRTUALIZE: plataformas meteorológicas para agro, minería, aire, puertos y montaña.

- Sitio comercial: [metgo3d.com](https://metgo3d.com/)
- Contacto: [metgo3d.com/contacto](https://metgo3d.com/contacto/)
- Correo: [miguel.lucero@metgo3d.com](mailto:miguel.lucero@metgo3d.com)
- Teléfono y WhatsApp: [+56 9 9931 9162](https://wa.me/56999319162)
- LinkedIn: [linkedin.com/in/metgo3d](https://www.linkedin.com/in/metgo3d/)

METGO3D SpA · constituida el 11-08-2026.

## Qué hago

Convierto observación, pronóstico y umbral operacional en una herramienta que una faena, un predio o un puerto puede usar. El trabajo junta tres oficios:

- Meteorología de terreno: estaciones, campañas nivales, calidad del aire y pronóstico para operación.
- Análisis de datos: series, reportería, SQL, Python y modelos de apoyo a la decisión.
- Producto web: SPA en Vue 3, API y publicación de paneles que se abren sin pedir el código fuente.

La portada de cada plataforma se puede revisar en vivo. El panel operativo pide cuenta.

## Muestra de las herramientas publicadas

Capturas del 26-12-2026. Los valores de las tarjetas cambian con el dato del momento.

### Sitio comercial

[metgo3d.com](https://metgo3d.com/) presenta los sistemas, el catálogo y el contacto. En esa revisión la cinta superior ya mostraba lecturas de Quillota, VENTORA, Copiapó, Paine, Mantos Blancos y MJO Chile.

![Portada de metgo3d.com](muestras/metgo3d.png)

### METGO Agro

Monitoreo agrometeorológico para Quillota y el valle del Aconcagua: helada, temperaturas, riego y condiciones de aplicación. La portada pública mostró la lectura de helada de Quillota.

[Abrir METGO Agro](https://metgo-quillota.pages.dev/)

![Portada de METGO Agro](muestras/agro.png)

### VENTORA Faena

Ventanas de izaje: pronóstico en el punto de la faena, umbral de grúa y respaldo de la decisión. La portada declara un horizonte de 72 horas.

[Abrir VENTORA Faena](https://metgo-spati.pages.dev/)

![Portada de VENTORA Faena](muestras/ventora-faena.png)

### Clima en Pantalla

Demostración de marca blanca para TV, pantallas y recintos. La propia página indica que los valores del recuadro son datos de demostración.

[Abrir la demostración](https://metgo-clima-pantalla.pages.dev/)

![Demostración de Clima en Pantalla](muestras/clima-pantalla.png)

### Prototipo anterior: METGO 3D Copiapó

Antes de las plataformas actuales publiqué un tablero de Copiapó con mapa, gráficos y una tabla de 12 estaciones. Sigue en línea como prototipo. Esta revisión no revalidó esas lecturas como observación en vivo.

[Abrir el prototipo](https://miguellucero123.github.io/METGO-3D-COPIAPO/) · [Repositorio](https://github.com/miguellucero123/METGO-3D-COPIAPO)

![Prototipo METGO 3D Copiapó](muestras/copiapo-prototipo.png)

## Plataformas en operación

El código de estas plataformas es privado. Lo que se puede revisar sin cuenta es la portada pública.

| Sistema | Para qué se usa | Portada |
|---|---|---|
| METGO Agro | Heladas, riego y decisión predial en Quillota y el Aconcagua | [metgo-quillota.pages.dev](https://metgo-quillota.pages.dev/) |
| VENTORA Faena | Viento e izaje en faena | [metgo-spati.pages.dev](https://metgo-spati.pages.dev/) |
| Tronadura y Polvo | Ventanas de tronadura, izaje y tránsito de rajo | [metgo-mantos.pages.dev](https://metgo-mantos.pages.dev/) |
| METGO Aire | Material particulado, SO₂ e ICAP en Copiapó, Paipote y Tierra Amarilla | [metgo-copiapo.pages.dev](https://metgo-copiapo.pages.dev/) |
| VENTORA Izaje Mar | Viento y oleaje para izaje portuario | [ventora-izaje-mar.pages.dev](https://ventora-izaje-mar.pages.dev/) |
| METGO Indómita | Clima, nieve y criósfera en los circuitos W y O de Torres del Paine | [metgo-paine.pages.dev](https://metgo-paine.pages.dev/) |

Otras superficies públicas:

| Superficie | Qué muestra | URL |
|---|---|---|
| Sistemas METGO | Vitrina de sistemas | [metgo-sistemas.pages.dev](https://metgo-sistemas.pages.dev/) |
| Clima en Pantalla | Demostración de pantallas | [metgo-clima-pantalla.pages.dev](https://metgo-clima-pantalla.pages.dev/) |
| MJO Chile | Tendencia de lluvia de las próximas semanas | [metgo3d.com/mjo_chile](https://metgo3d.com/mjo_chile/) |

El 26-12-2026 esas portadas respondieron HTTP 200. En METGO Aire y en Tronadura y Polvo la tarjeta «ahora» seguía sin dato al momento de la captura. Por eso esas dos pantallas no van en la muestra.

La portada de VENTORA Faena declara que ese pronóstico de sitio no corre WRF ni CALPUFF. Esos esquemas quedan fuera de lo que esa pantalla muestra.

## Cómo está armado el sistema publicado

- Front: SPA Vue 3 en Cloudflare Pages.
- API: Flask en Render, `https://metgo-api.onrender.com`.
- Datos: Supabase, con bases separadas para agro y minería.
- Fuentes que las portadas declaran: estaciones, Open-Meteo y la API METGO. El sitio comercial también publica MJO Chile y, en la línea de minería, detección de rayos.

Los repositorios de la plataforma comercial no están abiertos en este perfil. Este README enlaza la herramienta publicada, no el código privado.

## Trabajo público en GitHub

Estos repositorios sí se pueden abrir. Algunos son producto, otros son prototipo o entrega de formación.

| Repositorio | Qué es | Demo |
|---|---|---|
| [METGO-3D-COPIAPO](https://github.com/miguellucero123/METGO-3D-COPIAPO) | Prototipo de meteorología y calidad del aire en Copiapó, con mapa Folium y Random Forest | [GitHub Pages](https://miguellucero123.github.io/METGO-3D-COPIAPO/) |
| [WeatherLocal-Copiap-](https://github.com/miguellucero123/WeatherLocal-Copiap-) | Versión anterior del mismo prototipo. Su README indica datos simulados con fines educativos | [GitHub Pages](https://miguellucero123.github.io/WeatherLocal-Copiap-/) publica hoy el README, no el tablero |
| [dashboard-metgo-quillota](https://github.com/miguellucero123/dashboard-metgo-quillota) | Dashboard de monitoreo meteorológico y agrícola en Quillota | Sin demo pública comprobada |
| [weather-frontend-m2](https://github.com/miguellucero123/weather-frontend-m2) | App de clima para Torres del Paine y ciudades cercanas, con Open-Meteo y Leaflet | La URL de Pages muestra el README |
| [weather-frontend-m3](https://github.com/miguellucero123/weather-frontend-m3) | SPA Vue 3 de ClimaTorre, con sesión simulada. No es METGO Indómita | Sin GitHub Pages |
| [cv-generator-pro](https://github.com/miguellucero123/cv-generator-pro) | Generador de currículum: Vue 3, Express y MongoDB | Sin demo pública comprobada |
| [speechcraft-pro](https://github.com/miguellucero123/speechcraft-pro) | Motor de prompts para speeches de entrenamiento normativo | Sin demo pública comprobada |
| [contech-mobile](https://github.com/miguellucero123/contech-mobile) | Gestión de obra en Streamlit | Sin demo pública comprobada |
| [forest-fire-monitor-biobio](https://github.com/miguellucero123/forest-fire-monitor-biobio) | Página de monitor de incendios forestales del Biobío, con Sass y Leaflet | Sin GitHub Pages |
| [MP](https://github.com/miguellucero123/MP) | Portafolio estático | [GitHub Pages](https://miguellucero123.github.io/MP/) todavía muestra la portada anterior |
| [Portafolio_Web](https://github.com/miguellucero123/Portafolio_Web) | Portafolio y dashboards Plotly de la etapa de marca personal | — |
| [Marca-Personal](https://github.com/miguellucero123/Marca-Personal) | Portafolio modular anterior | — |

No destaco aquí los repositorios de práctica del bootcamp ni los forks. Siguen en el perfil, en la lista de repositorios.

El README publicado de WeatherLocal declara una precisión cercana a 84 % para su clasificador. Esa cifra no se revalidó en esta revisión, y el mismo README dice que los datos meteorológicos son simulados.

## Trayectoria

| Periodo | Rol |
|---|---|
| Agosto 2026 – presente | Fundador y gerente general de METGO3D SpA. Seis plataformas publicadas y una API común |
| 2026 – junio 2026 | Práctica profesional del Técnico en Análisis de Datos en NeuroGestión SpA, Viña del Mar |
| Agosto 2022 – abril 2024 | Meteorólogo de operaciones y medio ambiente en SGS Chile, Copiapó. Entre 5 y 10 estaciones, informes diarios y seguimiento de tormenta eléctrica |
| Abril 2019 – abril 2021 | Nivología en Pucara S.A. para Los Bronces y Los Pelambres. Más de 5 temporadas sobre 3.000 m |
| Marzo 2017 – septiembre 2018 | Pronóstico aeronáutico y de alta montaña en Pascua-Lama, Barrick. Red de monitoreo sobre 4.000 m |
| 2012 – 2017 | Nivología y contaminación atmosférica en Pucara, APM, CESMEC, CENMA y SEMA. En CESMEC, calidad del aire en Paipote |

El territorio de ese trabajo es el borde costero, la depresión intermedia y la alta montaña de Chile.

## Formación

- Meteorólogo, Universidad de Valparaíso. Licenciatura 2005–2013; título profesional 2021–2022.
- Técnico de Nivel Superior en Análisis de Datos, AIEP, titulado 2026.
- Diplomado en Big Data y Ciencia de Datos, Universidad de los Andes, 2023–2024.
- Diplomado en Cambio Climático y Desarrollo Bajo en Carbono, Universidad de Chile, 2019–2020.
- Bootcamp de desarrollo front-end, Talento Digital para Chile / SENCE, 2025–2026.
- PCEP, Python Institute. Programación en Python, Teleduc UC, 2024. Inglés técnico operacional.
- Participante de Santander X Explorer 2025.

## Stack

**Meteorología y modelos.** Pronóstico operacional, análisis sinóptico, nivología, contaminación atmosférica, teledetección. Interpretación de WRF, GFS y ECMWF. En las plataformas publicadas, el dato en vivo se declara desde estaciones, Open-Meteo y la API METGO.

**Datos.** Python, SQL, Pandas, NumPy, Matplotlib, Jupyter, scikit-learn, Power BI y Tableau. PostgreSQL y Supabase.

**Desarrollo.** JavaScript, HTML, CSS, Vue 3, Vite, APIs REST, Git y GitHub. Cloudflare Pages, Render y Supabase.

**Visualización anterior.** Folium, Leaflet, Plotly y dashboards de prototipo.

## Contacto

Para una demostración o una operación concreta: [metgo3d.com/contacto](https://metgo3d.com/contacto/).

Este repositorio es el perfil público de GitHub. La licencia del repositorio está en [`LICENSE`](LICENSE).
