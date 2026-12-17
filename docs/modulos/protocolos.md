# Protocolos de Calidad

← [Volver al índice](../../README.md)

## El problema
La constructora registra los protocolos de calidad en su propio sistema, que solo exporta
Excel sueltos: 8 archivos, uno por subproyecto, con unas 1.900 fichas en total. La
inspección necesitaba saber cada semana cuántos protocolos estaban abiertos, cuáles
esperaban una revisión propia y cuáles estaban en manos de la constructora.

## La solución
Un panel de indicadores que se alimenta con la carga semanal de los Excel.

- Indicadores por mes, semana y estado; protocolos abiertos y cerrados; ciclo de vida.
- **«¿A quién le toca?»:** reglas que leen el **texto** de la última observación y deciden
  si la pelota está en la inspección o en la constructora (acuse de recibo, pedido de
  corrección, autocontrol por verificar…). Sin IA: reglas explícitas, revisadas caso a caso
  con los usuarios.
- Gestión de la consultoría: carga de trabajo y tiempos de respuesta por profesional.
- Filtro «Solo 2da. revisión», donde empieza el trabajo de la inspección.
- **⬇ PDF:** informe numerado con la plantilla corporativa (portada, logo y pie de página).

## Cómo está construido
- Python (Flask + waitress), SQLite; los indicadores se **calculan en el servidor**.
- Apache ECharts con un tema gráfico propio.
- Importador tolerante a Excel con formatos distintos entre subproyectos.
- Cada regla de clasificación queda como una decisión documentada (ADR) y se valida contra
  un **oráculo**: una lista revisada a mano de los casos esperados.

## Calidad
- Pruebas por fase y pruebas de mutación.
- Antes de cambiar una regla se compara el antes y el después, y se revisa una muestra al azar.
  En una de esas revisiones salieron 59 de 60 casos bien clasificados.
- Auditoría independiente antes de cada versión mayor.

## Resultados
- La categoría «sin clasificar» bajó de 41 casos a **0**.
- Las cifras que antes se armaban a mano cada semana salen ahora en segundos y en PDF.
- Más de 10 versiones en producción, ajustadas según lo que pedía la jefatura.

## Capturas
[Pendiente: capturas con datos ficticios]
