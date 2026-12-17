# Programación Diaria

← [Volver al índice](../../README.md)

## El problema
Cada día la constructora envía un Excel con las inspecciones programadas (unas 200 por
corte). Los inspectores marcaban a mano en una columna si cada una estaba revisada,
postergada u observada, y no se sabía en el momento quién había hecho qué.

## La solución
Una aplicación para PC y **tablet en terreno**, que funciona **sin red** y se sincroniza
en vivo cuando vuelve la conexión.

- Se carga el Excel del día y cada inspección queda lista para marcar.
- **Un toque** para marcar el estado (7 estados del negocio), con «Deshacer».
- Cada marca lleva las iniciales de la persona, validadas contra las cuentas del sistema.
  Nadie puede borrar la marca de otro: solo quitar la propia, y queda registro.
- Importación del estado que ya traía el Excel, que desaparece cuando un inspector marca en terreno.
- **📊 Indicadores:** programadas, revisadas y sin registrar, por día, semana, mes o período;
  una tabla de calor por familia de trabajos × estado; y PDF con la plantilla corporativa.

## Cómo está construido
- Python (Flask + waitress), SQLite con *triggers* que impiden modificar las marcas.
- Frontend PWA con *service worker* y una cola local: las marcas hechas sin red se envían
  después, con detección de «hora dudosa» si el reloj de la tablet está mal.
- HTTPS propio para la tablet, con el certificado de la autoridad interna.
- Lector de Excel que resuelve casos difíciles: varias secciones por hoja, columnas
  desplazadas, dos protocolos en una fila, fechas que mandan sobre el nombre de la hoja.

## Calidad
- Más de 300 pruebas automáticas y más de 100 mutaciones detectadas.
- Pruebas reales sin red y en vivo con **dos navegadores Chrome sin ventana** manejados por
  un cliente DevTools propio, sin librerías.
- Tres rondas de auditoría independiente antes de la versión con más cambios.

## Resultados
- Más de 10 versiones en producción en dos semanas, según lo que pedía la jefatura.
- Reemplazó la columna manual del Excel por un registro con autor, hora e indicadores.

## Capturas
*Programación ficticia (241 inspecciones, 5 inspectores inventados) cargada desde un Excel con el formato real.*

**Programación del día**: cada inspección con su horario, partida, ejes, nivel y protocolo, y un toque por estado.
![Programación del día](../../img/programacion-diaria/01-programacion.png)

**Marcar**: con las iniciales de quien inspecciona y un comentario opcional; funciona sin red.
![Diálogo de marca](../../img/programacion-diaria/02-marcar.png)

**Indicadores**: revisadas, resultado por día, tabla de calor por familia de partida y carga por persona.
![Indicadores](../../img/programacion-diaria/03-indicadores.png)
