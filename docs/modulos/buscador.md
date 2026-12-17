# Buscador documental

← [Volver al índice](../../README.md)

## El problema
La correspondencia oficial del proyecto (cartas, oficios, resoluciones y sus anexos) se
guarda en carpetas compartidas con miles de PDF. Encontrar «la carta que habla de X» obligaba
a abrir archivos uno por uno, y a veces la palabra buscada estaba en un anexo, no en el
documento principal.

## La solución
Un buscador de texto completo que indexa todos los documentos y los anexos, entiende los
distintos formatos de numeración de cada carpeta y abre el resultado justo donde aparece.

- Búsqueda por contenido, número, tipo de documento, fecha y carpeta.
- «Abrir donde aparece»: si la coincidencia está en un anexo, abre ese anexo y no el PDF principal.
- Botón «📁 Carpeta» que abre la carpeta en el Explorador del PC del usuario, desde el navegador.
- Tarjeta de «Novedades» para anunciar mejoras a los usuarios.
- Sin inicio de sesión: cualquiera de la red interna puede usarlo.

## Cómo está construido
- **Evolución:** nació como un programa de escritorio (.exe con actualizador automático) y
  pasó a un **servicio central en el servidor**.
- **Pasarela + 2 motores réplica:** la pasarela reparte las búsquedas según la ocupación de
  cada motor; un «cuidador» refresca los índices reiniciando **una réplica a la vez**, sin
  cortar el servicio.
- **Indexación programada** dos veces al día en el servidor; cada carpeta tiene su propio
  lector de nombres y números (reglas por tipo de documento).
- **HTTPS con autoridad certificadora propia**, restringida a la red interna.
- **Protocolo personalizado** (`buscador:`) registrado por usuario, sin permisos de administrador,
  para abrir carpetas locales desde la web.

**Tecnologías:** Python, SQLite (índices), PyMuPDF, JavaScript, HTTPS/PKI, Windows (tareas
programadas, protocolos URI), PyInstaller.

## Calidad
- Fases documentadas con decisiones de arquitectura (ADR) numeradas.
- Arnés de pruebas de extremo a extremo (Chrome sin ventana manejado por DevTools desde Node).
- **Regla de equipo:** auditoría por un revisor independiente → corrección → segunda auditoría
  → recién entonces producción.

## Resultados
- En uso diario por el equipo desde la red interna.
- Actualización automática de índices verificada sin fallos durante semanas.
- Casos reales resueltos: documentos que «no aparecían» porque estaban en carpetas sin indexar
  o con otra numeración.

## Capturas
[Pendiente: capturas con datos ficticios]
