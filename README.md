# Plataforma de Gestión para Inspección de Obra

> Suite de **más de 15 módulos web** diseñada, programada y puesta en producción por
> Chaid Salipa para la inspección técnica de un proyecto de construcción hospitalaria de gran escala.
> En uso diario por un equipo de ~30 profesionales, en PC, celulares y tablets en terreno.

⚠️ Este repositorio es una **vitrina**: muestra qué hace cada sistema, cómo está construido y
qué resultados tuvo. Todas las capturas usan **datos ficticios**. El código fuente no es público;
puede revisarse bajo solicitud (ver [Contacto](#contacto)).

![Panel de indicadores de Minutas SSO (datos ficticios)](img/minutas-sso/04-indicadores.png)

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

| Módulo | Qué resuelve | Tecnologías clave |
|---|---|---|
| [Buscador documental](docs/modulos/buscador.md) | Búsqueda de texto completo en miles de documentos y anexos, con dos motores réplica en el servidor | Python, SQLite, PyMuPDF, HTTPS propio |
| [Minutas de Seguridad (SSO)](docs/modulos/minutas-sso.md) | Minutas de terreno con hallazgos, fotos con sello, IA que clasifica contra procedimientos, indicadores y PDF | Python, IA (LLM), ECharts, cámara web |
| [Protocolos de Calidad](docs/modulos/protocolos.md) | KPI semanales de fichas de calidad a partir de Excel del contratista, panel y reporte PDF | Python, ECharts, generación de PDF |
| [Programación Diaria](docs/modulos/programacion-diaria.md) | Marcado colaborativo del programa diario en tablet, sin red, con indicadores | PWA offline, sincronización |
| [Oficios](docs/modulos/oficios.md) | Redacción de oficios formales que genera un .docx idéntico al formato oficial | Python, generación de Word |
| [Planos](docs/modulos/planos.md) | Biblioteca de planos con visor (zoom, giro, recorte) y glosario | JavaScript, Canvas |
| [Correspondencias](docs/modulos/correspondencias.md) | Registro de correspondencia y reporte semanal automático por correo | Python, SMTP, PDF |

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
