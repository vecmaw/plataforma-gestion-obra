# Minutas de Seguridad (SSO)

← [Volver al índice](../../README.md)

## El problema
El área de Prevención de Riesgos recorre la obra, levanta hallazgos con fotos y los reporta
a la constructora en minutas de Word. Todo era manual: redactar, pegar fotos, numerar,
hacer seguimiento de las respuestas y armar indicadores a mano.

## La solución
Un módulo web de punta a punta: desde la foto en terreno hasta el informe de indicadores.

- **Minutas y hallazgos:** crear, editar, filtrar y exportar a Word, PDF, ZIP y Excel, con
  el formato oficial y la firma del responsable.
- **📷 Cámara de terreno:** una aplicación web en el celular que toma fotos con un sello
  (empresa, proyecto, fecha, GPS, dirección y brújula), **las guarda sin red** y las sube
  cuando hay conexión.
- **IA asistente:** a partir de las fotos, sugiere la descripción, la criticidad y el
  procedimiento de trabajo seguro que corresponde, elegido entre los 44 procedimientos del
  proyecto. La IA solo sugiere: la persona decide.
- **Respuestas de la constructora:** carga sus cartas de respuesta, las vincula a cada
  hallazgo y deja una bandeja «✅ Por verificar».
- **📊 Indicadores:** panel con gráficos y exportación a PDF con la plantilla corporativa.
- **🗑 Papelera:** recupera lo borrado por error durante 7 días.
- Numeración correlativa con reglas de negocio y candados (una minuta emitida no cambia de número).

## Cómo está construido
- Python (Flask + waitress), SQLite, JavaScript sin frameworks.
- Cámara: PWA con **IndexedDB** (escrituras durables, para que la foto no se pierda si el
  celular se apaga) y HTTPS propio.
- IA: modelos de lenguaje con visión a través de una API. Las reglas se empaquetan por
  procedimiento y la respuesta se valida contra la ficha del procedimiento, para que la IA no
  invente.
- Carga histórica: 75 minutas anteriores, 316 hallazgos y 664 fotos importados con un
  verificador que impide inventar datos.
- Gráficos con Apache ECharts; PDF con CSS de impresión (`@page`), compatible con una
  política de seguridad de contenido (CSP) estricta.

## Calidad
- Pruebas automáticas por fase y **pruebas de mutación** (se rompe el código a propósito
  para comprobar que las pruebas lo detectan).
- Cada versión pasa por auditoría independiente antes de producción; varias fueron
  rechazadas y corregidas antes de subir.
- Respaldo y restauración automática si algo falla al subir una versión.

## Resultados
- En producción, en uso por el área de Prevención de Riesgos.
- Más de 300 hallazgos con historial completo y respuestas de la constructora vinculadas.
- Reemplazó una aplicación de cámara comercial por una propia, sin costo de licencia.

## Capturas
*Datos, personas y fotos ficticios (las fotos son ilustraciones generadas).*

**Listado de minutas**: criticidad de los hallazgos y pendientes de un vistazo.
![Listado de minutas](../../img/minutas-sso/01-minutas.png)

**Minuta con sus hallazgos**: destinatarios, antecedentes, ficha de cada hallazgo y respaldo fotográfico.
Se exporta a Word o PDF con el formato oficial.
![Detalle de una minuta](../../img/minutas-sso/02-minuta-detalle.png)

**Hallazgos**: filtros por tipo de riesgo, criticidad, estado, respuesta y fechas, con exportación a Excel o ZIP.
![Listado de hallazgos con filtros](../../img/minutas-sso/03-hallazgos.png)

**Indicadores**: tendencia por mes y criticidad, Pareto de riesgos, foco en riesgos críticos y gravedad por año.
![Panel de indicadores](../../img/minutas-sso/04-indicadores.png)

**En el celular**:

<img src="../../img/minutas-sso/05-movil-minutas.png" alt="Vista móvil" width="300" />
