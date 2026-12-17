# Planos

← [Volver al índice](../../README.md)

## El problema
El equipo compartía imágenes de planos por WhatsApp y correo: se perdían, llegaban
comprimidas y nadie sabía cuál era la versión buena ni dónde estaba su glosario.

## La solución
Una biblioteca compartida de planos con un visor pensado para imágenes muy grandes.

- Subir un plano con nombre, descripción y **glosario obligatorio**.
- **Recorte** al subir; si no se recorta, se guarda el **original byte a byte**.
- Visor con zoom, desplazamiento y giro; el giro del plano y del glosario se **recuerda**.
- **Aviso de imagen comprimida** (fotos de WhatsApp, sin datos de cámara o de baja resolución).
- **⬇ Plano + glosario:** genera una sola imagen con los dos lado a lado, en el navegador.
  Caso real más grande: 9.769 × 6.144 px en unos 5 segundos.

## Cómo está construido
- Servidor con **solo la librería estándar de Python**: sin frameworks ni base de datos
  (un registro JSON con escritura segura).
- Frontend en un solo archivo HTML con Canvas.
- Borrar no elimina nada: el plano pasa a una papelera.
- Principio **KISS**: solo las funciones que el usuario pidió.

## Calidad
- **5 rondas de auditoría independiente** en un día: 36 hallazgos (3 altos y 7 medios),
  todos corregidos, hasta una ronda sin hallazgos altos ni medios.
- El arnés de pruebas creció de 24 a 91 casos.
- La auditoría detectó regresiones en el respaldo común de la plataforma; se corrigieron y
  ahora tienen su propio verificador.

## Resultados
- La biblioteca de planos reales del proyecto vive aquí, con respaldo diario verificado.

## Capturas
*Planos ficticios dibujados para esta vitrina; el módulo real guarda los planos del proyecto.*

**Biblioteca**: cada plano con su miniatura, resolución, peso, fecha y glosario.
![Biblioteca de planos](../../img/planos/01-biblioteca.png)

**Visor**: el glosario a la izquierda y el plano a la derecha, cada uno con su propio zoom y giro.
![Visor con glosario](../../img/planos/03-visor.png)

**Zoom** sobre la imagen original, sin pérdida de calidad.
![Visor con zoom](../../img/planos/04-visor-zoom.png)
