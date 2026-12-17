# Arquitectura

← [Volver al índice](../README.md)

La plataforma corre en un **servidor propio en la red interna**. Los usuarios entran desde
el navegador del PC, del celular o de la tablet. No hay servicios en la nube: los datos
quedan dentro de la organización.

## Vista general

```mermaid
flowchart LR
    subgraph Usuarios
        PC[💻 PC de oficina]
        CEL[📱 Celular en terreno]
        TAB[📟 Tablet sin red]
    end

    subgraph Servidor["Servidor propio (red interna)"]
        PORTADA[Portada y lanzador<br/>de módulos]
        ORQ{{Orquestador<br/>levanta y vigila<br/>cada servicio}}
        ID[(Identidad única<br/>cuentas y roles)]
        subgraph Modulos["Un servicio por módulo"]
            M1[Minutas SSO]
            M2[Protocolos]
            M3[Programación Diaria]
            M4[Oficios]
            M5[Correspondencias]
            M6[Planos]
            M7[... 10 módulos más]
        end
        subgraph Buscador["Buscador documental"]
            PAS[Pasarela]
            B1[Motor 1]
            B2[Motor 2]
        end
        RESP[[Respaldo diario<br/>verificado]]
    end

    DRIVE[(Copia remota)]

    PC --> PORTADA
    CEL -->|HTTPS| M1
    TAB -->|HTTPS · cola sin red| M3
    PORTADA --> Modulos
    ORQ -. relanza si cae .-> Modulos
    ORQ -.-> PAS
    Modulos --> ID
    PAS --> B1 & B2
    M4 -->|antecedentes| PAS
    M1 -->|cartas| PAS
    Modulos --> RESP --> DRIVE
```

## Cómo se trabaja

```mermaid
flowchart LR
    A[Pedido del usuario] --> B[Análisis y plan<br/>por fases]
    B --> C[Desarrollo en DEV<br/>copia paralela]
    C --> D[Pruebas automáticas<br/>+ mutación]
    D --> E{Auditoría<br/>independiente}
    E -- con hallazgos --> C
    E -- apta --> F[Respaldo previo]
    F --> G[Producción]
    G --> H[Verificación<br/>y bitácora]
```

## Piezas

- **Orquestador**: un proceso que levanta todos los servicios, revisa su salud y los relanza
  si caen. Lee las claves desde el registro del sistema, nunca desde el código.
- **Un servicio por módulo**: cada módulo tiene su puerto, su base de datos y su registro.
  Si uno falla, los demás siguen funcionando.
- **Identidad única**: una cuenta por persona para todos los módulos, con acceso por módulo,
  cambio de clave obligatorio y cierre de cuentas sin uso.
- **DEV → producción**: todo cambio se hace primero en un entorno paralelo. La promoción
  respalda antes y puede volver atrás.
- **Calidad**: pruebas automáticas por fase, **pruebas de mutación** (se rompe el código a
  propósito para comprobar que las pruebas lo detectan) y auditoría independiente antes de
  cada paso a producción.
- **Seguridad**: lista blanca de acceso, sesiones con claves renovadas, política de seguridad
  de contenido (CSP), registro de actividad en todos los servicios y panel para revisarlo.
- **Respaldos**: diarios, de todas las bases y archivos, con manifiesto de verificación y
  copia remota.
- **Terreno sin red**: los módulos de celular y tablet funcionan offline (*service worker* +
  IndexedDB) con HTTPS de una autoridad certificadora interna.

## Tecnologías

| Capa | Tecnología |
|---|---|
| Backend | Python 3 · Flask · waitress · SQLite |
| Frontend | HTML, CSS y JavaScript sin frameworks · Apache ECharts |
| Documentos | python-docx · PyMuPDF · LibreOffice (conversión) · CSS de impresión |
| Terreno | PWA · *service worker* · IndexedDB · HTTPS con PKI propia |
| IA | Modelos de lenguaje con visión, vía API, con validación de las respuestas |
| Pruebas | Arneses propios · pruebas de mutación · Chrome sin ventana por DevTools Protocol |
| Operación | Windows Server · tareas programadas · respaldos verificados |
