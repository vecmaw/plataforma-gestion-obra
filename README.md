# Plataforma de Gestión para Inspección de Obra

> Suite de **más de 15 módulos web** diseñada, programada y puesta en producción por
> Chaid Salipa para la inspección técnica de un proyecto de construcción hospitalaria de gran escala.
> En uso diario por un equipo de ~30 profesionales, en PC, celulares y tablets en terreno.

⚠️ Este repositorio es una **vitrina**: muestra qué hace cada sistema, cómo está construido y
qué resultados tuvo. Todas las capturas usan **datos ficticios**. El código fuente no es público;
puede revisarse bajo solicitud (ver [Contacto](#contacto)).

![Seis de los módulos de la plataforma (datos ficticios)](img/portada/collage.png)

**Módulos:** [Buscador](docs/modulos/buscador.md) · [Minutas SSO](docs/modulos/minutas-sso.md) ·
[Protocolos](docs/modulos/protocolos.md) · [Programación Diaria](docs/modulos/programacion-diaria.md) ·
[Oficios](docs/modulos/oficios.md) · [Planos](docs/modulos/planos.md) ·
[Correspondencias](docs/modulos/correspondencias.md) · [Arquitectura](docs/arquitectura.md)

---

## En números

| | |
|---|---|
| Módulos en producción | 15+ |
| Usuarios activos | ~30 profesionales |
| Pruebas automáticas | Cientos por módulo, más pruebas de mutación |
| Auditorías | Revisión independiente antes de cada paso a producción |
| Funcionamiento sin red | Tablets en terreno (PWA con *service worker*) |
| Despliegue | Servidor propio, entorno DEV → producción, respaldos diarios |

## Módulos destacados

Haz clic en cualquier módulo para ver qué problema resuelve, cómo está construido y más capturas.

<table>
<tr>
<td width="50%" valign="top">
<a href="docs/modulos/buscador.md"><img src="img/portada/buscador.png" alt="Buscador documental"></a><br>
<b><a href="docs/modulos/buscador.md">Buscador documental</a></b><br>
Búsqueda de texto completo en miles de documentos y anexos, con dos motores réplica en el servidor.<br>
<sub>Python · SQLite FTS · PyMuPDF · HTTPS propio</sub>
</td>
<td width="50%" valign="top">
<a href="docs/modulos/minutas-sso.md"><img src="img/portada/minutas-sso.png" alt="Minutas de Seguridad"></a><br>
<b><a href="docs/modulos/minutas-sso.md">Minutas de Seguridad (SSO)</a></b><br>
Minutas de terreno con hallazgos, fotos con sello, IA que clasifica contra procedimientos, indicadores y PDF.<br>
<sub>Python · IA (LLM) · ECharts · cámara web</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="docs/modulos/protocolos.md"><img src="img/portada/protocolos.png" alt="Protocolos de Calidad"></a><br>
<b><a href="docs/modulos/protocolos.md">Protocolos de Calidad</a></b><br>
KPI semanales de fichas de calidad a partir de los Excel del contratista, con panel y reporte PDF.<br>
<sub>Python · ECharts · generación de PDF</sub>
</td>
<td width="50%" valign="top">
<a href="docs/modulos/programacion-diaria.md"><img src="img/portada/programacion-diaria.png" alt="Programación Diaria"></a><br>
<b><a href="docs/modulos/programacion-diaria.md">Programación Diaria</a></b><br>
Marcado colaborativo del programa diario de inspecciones en tablet, sin red, con indicadores.<br>
<sub>PWA offline · sincronización · ECharts</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="docs/modulos/oficios.md"><img src="img/portada/oficios.png" alt="Oficios"></a><br>
<b><a href="docs/modulos/oficios.md">Oficios</a></b><br>
Redacción de oficios formales precargados desde la correspondencia, que genera un Word idéntico al formato oficial.<br>
<sub>Python · generación de Word (OOXML)</sub>
</td>
<td width="50%" valign="top">
<a href="docs/modulos/correspondencias.md"><img src="img/portada/correspondencias.png" alt="Correspondencias"></a><br>
<b><a href="docs/modulos/correspondencias.md">Correspondencias</a></b><br>
Panel de pendientes y atrasos de la correspondencia, con reporte semanal automático por correo.<br>
<sub>Python · SMTP · PDF</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="docs/modulos/planos.md"><img src="img/portada/planos.png" alt="Planos"></a><br>
<b><a href="docs/modulos/planos.md">Planos</a></b><br>
Biblioteca de planos con visor (zoom, giro, recorte) y glosario al lado.<br>
<sub>JavaScript · Canvas</sub>
</td>
<td width="50%" valign="top">
<b><a href="docs/arquitectura.md">Arquitectura</a></b><br>
Cómo se conectan los módulos: servidor propio, orquestador de servicios, inicio de sesión único,
entorno DEV → producción con pruebas y auditoría, y respaldos diarios.
</td>
</tr>
</table>

Más módulos: Organigrama y gestión de profesionales, Identidad y usuarios (inicio de sesión
único), Licencias, Proteger documento (Word/PDF con clave), Generador de firmas, Directorio,
Planimetría de mobiliario, Encuestas.

## Arquitectura

Ver [docs/arquitectura.md](docs/arquitectura.md).

## Rol

Análisis con los usuarios, diseño, programación, pruebas, despliegue, seguridad y soporte:
el ciclo completo, de punta a punta.

## Contacto

[LinkedIn](https://www.linkedin.com/in/chaid-salipa-31b882252)

---

© 2026 Chaid Salipa. Todos los derechos reservados. Ver [LICENSE](LICENSE).
