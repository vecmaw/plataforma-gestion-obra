# Oficios

← [Volver al índice](../../README.md)

## El problema
Redactar un oficio formal de respuesta exigía buscar la providencia de origen, copiar sus
datos, armar las referencias a mano y cuidar un formato de Word muy estricto (márgenes,
tamaño de hoja, numeración). Era lento y propenso a errores.

## La solución
Se ingresa el número de providencia → el sistema **precarga** los datos → se completa el
cuerpo → se descarga un **.docx idéntico al formato oficial**, listo para subirlo al sistema
documental de la institución.

- Precarga desde el registro de correspondencia: tema, fechas y plazo de respuesta.
- Referencias con su folio oficial **solo si tres fuentes coinciden** (número, tema y tipo
  de documento). Si no coinciden, la referencia va sin folio y con un aviso, nunca adivinada.
- Directorios de destinatarios, borradores, imágenes y tablas en el cuerpo.
- Integración con el [Buscador documental](buscador.md) para encontrar los antecedentes.

## Cómo está construido
- Python (Flask + waitress), python-docx sobre una plantilla maestra.
- Fidelidad medida: posiciones del texto con un desvío menor a **1 punto** respecto del
  original, en una hoja de 21,6 × 34 cm.
- El plazo de respuesta se validó contra **300 oficios reales**.
- Endurecimiento: cuota de disco, validación de tipos de archivo, registro de escrituras con
  IP y rotación de registros.

## Calidad
- Proyecto con roles separados: **planificador, ejecutor y auditor**.
- Fases F0–F8 con su plan, su bitácora y una auditoría independiente cada una.
- Pruebas de pantalla con Chrome sin ventana y un seguro que impide que las pruebas escriban
  en producción.

## Resultados
- En producción: del número de providencia a un .docx con el formato exacto, en un solo flujo.
- Diseño documentado de punta a punta: análisis, decisiones (ADR) y guía de uso.

## Capturas
*Datos, membrete y logos ficticios: el módulo real usa el formato institucional del mandante.*

**Precarga desde la providencia**: con el N° de providencia, el módulo lee el extracto y propone serie, destinatario, antecedentes e iniciales, y avisa lo que hay que revisar.
![Precarga desde la providencia](../../img/oficios/01-precarga.png)

**Formulario**: cabecera, remitente y destinatario, cuerpo con formato, firma y distribución, con ayuda de directorios.
![Formulario del oficio](../../img/oficios/02-formulario.png)

**El Word generado**, con el mismo formato del oficio oficial.
<img src="../../img/oficios/03-word.png" alt="Oficio generado en Word" width="600">

