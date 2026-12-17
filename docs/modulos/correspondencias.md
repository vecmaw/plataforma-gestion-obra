# Correspondencias

← [Volver al índice](../../README.md)

## El problema
El sistema documental de la institución exporta un Excel con más de 11.000 registros de
correspondencia. La jefatura necesitaba saber qué estaba atrasado, en manos de quién y desde
cuándo, y un reporte anterior había sido rechazado por su diseño, aunque los números eran correctos.

## La solución
Un panel de atrasos que se alimenta con el extracto, y un reporte personal por correo.

- Importación del extracto completo, con frenos ante cortes parciales o mal fechados.
- Panel de correspondencia «en flujo» con atraso por tramos y ranking de atraso máximo.
- Pestaña «Esperando a revisores» por jefatura.
- Vista por profesional (el mismo panel, filtrado).
- **⬇ PDF** con la plantilla corporativa.
- **Reporte semanal personal por correo:** cada responsable recibe un PDF con lo suyo, un
  Excel y un enlace directo. Hay un envío de prueba antes del envío a todos y un registro de cada envío.

## Cómo está construido
- Python (Flask + waitress), SQLite; inicio de sesión con la identidad única de la plataforma.
- Envío por SMTP con contraseña de aplicación guardada fuera del código. Sin clave, el módulo
  trabaja en **modo simulación** (genera los .eml).
- Colores validados con criterios de accesibilidad: una rampa de un solo tono en vez de un semáforo.
- Probado en móvil e impresión.

## Calidad
- Principio **KISS** como regla número uno.
- Auditoría independiente: las cifras cuadraron fila a fila con el extracto.
- 266 pruebas automáticas.

## Resultados
- El seguimiento de atrasos sale del extracto en segundos, sin armarlo a mano.
- Las cifras del reporte personal coinciden exactamente con el control manual que llevaba
  la secretaría.

## Capturas
*Extracto ficticio (640 correspondencias, profesionales inventados) con las 27 columnas del formato real.*

**En flujo de especialistas**: indicadores, atraso por tramo, carga por profesional y las más atrasadas con su semáforo.
![Panel en flujo](../../img/correspondencias/01-flujo.png)

**Esperando a revisores**: quién de la cadena de revisión la tiene (según el estado) y cuánto lleva.
![Esperando a revisores](../../img/correspondencias/02-revisores.png)
