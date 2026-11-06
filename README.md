# Paso Firme · Automatización de operaciones con n8n

> Proyecto colaborativo de automatización para una zapatería, desarrollado con Docker, una API REST y n8n.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f8bdfbe6-0400-4f8e-a011-efb25c188db4" alt="Arquitectura visual de las automatizaciones de Paso Firme" width="960" height="288">
</p>

[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](docker-compose.yml)
[![n8n](https://img.shields.io/badge/n8n-FF6D5A?logo=n8n&logoColor=white)](workflows/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=111111)](workflows/code/)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](backend/)

## En una frase

Diseñamos un sistema de automatización que conecta una aplicación de tienda con n8n para gestionar avisos, abonos a distancia, recordatorios, cierres de caja, informes mensuales, PDF y consultas internas por Telegram.

## El problema

Paso Firme es una zapatería con un sistema de apartados: cada cliente reserva un par de zapatos, paga un abono inicial y puede completar el pago durante un plazo limitado.

Antes de automatizar, muchos procesos dependían de una libreta, hojas de cálculo y comprobaciones manuales:

- calcular cuánto quedaba pendiente de cada apartado;
- detectar pagos recibidos por Bizum o transferencia;
- avisar de vencimientos;
- preparar cierres diarios e informes mensuales;
- informar a la dueña cuando un caso no era suficientemente claro.

La aplicación de la tienda ya era responsable de los datos de negocio. Nuestro trabajo fue construir la capa de automatización que trabaja alrededor de ella.

## Inicio rápido

### Requisitos

- Git.
- Docker Desktop con Docker Compose.
- Credenciales locales para la API de la tienda y los servicios externos que se quieran probar.

### Levantar la aplicación y n8n

```bash
cp .env.example .env
docker compose up -d
```

Después se puede abrir:

| Servicio | Dirección habitual | Uso |
|---|---|---|
| Aplicación de la tienda | `http://localhost:8000` | Registrar ventas, apartados y abonos |
| Documentación de la API | `http://localhost:8000/docs` | Consultar y probar endpoints |
| n8n | `http://localhost:5678` | Importar y ejecutar workflows |

La aplicación y n8n comparten una red Docker. Desde n8n, la aplicación se consulta mediante `http://tienda:8000`, no mediante `localhost`.

Para detener los servicios sin borrar los datos:

```bash
docker compose down
```

### Prueba segura inicial

La primera prueba recomendada es el preview manual del asistente de Telegram:

1. Importar `workflows/12-shop-telegram-assistant.json` en n8n.
2. Mantener desactivados los efectos externos.
3. Ejecutar `Manual Safe Preview`.
4. Comprobar el resultado sintético sin llamadas a la API, IA ni Telegram.

El informe mensual también dispone de una rama de preview. Sus opciones `send_email` e `include_pdf` deben permanecer en `false` durante la primera prueba.

Las credenciales reales no se incluyen en el repositorio. Para pruebas de integración hay que configurarlas localmente siguiendo la documentación específica de cada workflow.

## Qué construimos

### Automatizaciones principales

| Área | Resultado |
|---|---|
| Confirmación de apartados | Mensajes con producto, importe abonado, pendiente y fecha límite |
| Recibos de abonos | Confirmación del pago y aviso especial cuando el apartado queda liquidado |
| Abonos a distancia | Lectura controlada de avisos bancarios, identificación y validación antes de registrar |
| Casos dudosos | No se registra dinero automáticamente; se deriva a revisión de Marisa |
| Recordatorios | Avisos a 7 días y 1 día del vencimiento |
| Vencimientos | La aplicación genera el vale; n8n coordina el aviso y el seguimiento |
| Cierre diario | Ventas y abonos agrupados por forma de pago y almacenados fuera de la aplicación |
| Informe mensual | Resumen de cobros, apartados y pendiente actual, con correo y PDF opcional |
| Asistente interno | Consultas de solo lectura por Telegram para Marisa |
| Errores | Workflow común para avisos técnicos sanitizados |

## Arquitectura

```mermaid
flowchart LR
    Store[Aplicación de tienda\nAPI REST + SQLite] -->|eventos y datos| N8N[n8n\nWorkflows]
    N8N -->|consultas y escrituras validadas| Store
    N8N --> SMTP[SMTP / correo]
    N8N --> PDF[Gotenberg\nPDF local]
    Bridge[Bridge Telegram\ncontenedor aislado] -->|webhook autenticado| N8N
    Bridge --> Telegram[Telegram]
    N8N --> External[IMAP · Groq · kDrive]
```

### Principios técnicos

- La aplicación de la tienda es la fuente de verdad.
- n8n accede a los datos mediante la API, nunca leyendo directamente el fichero SQLite.
- Las credenciales se guardan en n8n o en ficheros locales protegidos, no en los workflows exportados.
- Las escrituras financieras tienen validaciones, protección frente a duplicados y ramas de error.
- Los efectos externos están desactivados por defecto durante las pruebas.
- Los servicios auxiliares se ejecutan dentro de la misma red Docker usando nombres de servicio, no `localhost`.

## Desarrollo asistido por IA

Este proyecto se desarrolló con asistencia de un agente de IA mediante **OpenCode**.

Mi contribución no consistió en escribir manualmente todo el código. Mi papel fue:

- definir el problema de negocio y los criterios de aceptación;
- aportar al agente el contexto de la aplicación y sus reglas;
- decidir qué automatizaciones eran seguras y cuáles debían requerir revisión humana;
- revisar los workflows, el código generado y las conexiones;
- detectar errores de integración y pedir correcciones;
- ejecutar y revisar pruebas locales;
- comprobar las diferencias entre la API, n8n, Docker y los servicios externos;
- documentar las limitaciones y decidir qué podía publicarse.

OpenCode actuó como herramienta de desarrollo y revisión asistida. Las decisiones de alcance, seguridad y aceptación fueron humanas.

## Trabajo colaborativo

El proyecto se realizó en colaboración con **Manon**.

- Manon y yo trabajamos sobre el mismo proyecto y coordinamos los workflows mediante GitHub.
- Las ramas de trabajo se integraron en `dev` mediante Pull Requests.
- `main` se reservó para la entrega integrada y revisada.
- El trabajo se organizó con historias de usuario, especificaciones, tareas, evidencias y revisión por pares.

La aplicación base de la tienda formaba parte del ejercicio. La aportación principal de este proyecto fue la automatización de los procesos que ocurren alrededor de esa aplicación.

## Ejemplos destacados

### Abonos a distancia

El flujo no confía ciegamente en un modelo de IA ni registra un pago solo porque el texto del correo parezca coincidir.

1. Filtra mensajes que no son pagos.
2. Envía a Groq únicamente el contenido mínimo necesario para extraer ordenante, importe y referencia.
3. Busca candidatos mediante la API.
4. Comprueba estado, fecha límite y saldo actual en la aplicación.
5. No registra el pago si hay ambigüedad, exceso, vencimiento o respuesta incierta.
6. Deriva los casos dudosos a revisión humana.

### Informe mensual y PDF

El workflow consulta la API, valida las respuestas, calcula importes en céntimos y genera un informe HTML. El PDF es opcional y se crea con un servicio local de Gotenberg, sin enviar datos a una plataforma PDF externa.

### Asistente de Telegram

El bridge de Telegram funciona como un adaptador aislado:

- valida que el mensaje provenga del propietario autorizado;
- se comunica con n8n mediante una clave interna;
- mantiene estado para evitar respuestas duplicadas;
- solo permite consultas acotadas de lectura;
- no tiene credenciales de la tienda ni puede crear movimientos financieros.

## Verificación

La copia contiene:

- tests unitarios de la lógica de los workflows;
- casos positivos, negativos y de datos vacíos;
- evidencias de ejecuciones controladas;
- especificaciones y documentación de configuración;
- exports JSON de n8n;
- Docker Compose reproducible para la aplicación, n8n y servicios opcionales.

Las pruebas locales no sustituyen una prueba completa de cada integración externa. Las credenciales, buzones, identificadores locales y secretos deben configurarse de forma independiente.

## Tecnologías

- **n8n** para automatizaciones y orquestación.
- **Docker Compose** para reproducir el entorno.
- **Python** para la API y el bridge de Telegram.
- **JavaScript** para lógica de validación y cálculo en workflows.
- **SQLite** como almacenamiento de la aplicación.
- **Groq** para extracción/intención limitada bajo controles de código.
- **SMTP/IMAP** para notificaciones y avisos bancarios.
- **Gotenberg Chromium** para conversión local HTML → PDF.
- **GitHub Projects y Pull Requests** para coordinación y revisión.

## Documentación técnica

- [Guía de la aplicación y API](docs/guia-de-la-app.md)
- [Abonos a distancia](docs/remote-deposits-setup.md)
- [Informe mensual y PDF](docs/monthly-report-setup.md)
- [Asistente de Telegram](docs/shop-telegram-assistant-setup.md)
- [Idempotencia de pagos](docs/payment-idempotency.md)
- [Mapa de procesos](docs/process-map/README.md)
- [Pruebas de workflows](workflows/tests/)

## Reproducir el entorno

```bash
cp .env.example .env
docker compose up -d
```

Los servicios opcionales se levantan por separado, reutilizando el mismo proyecto Compose:

```bash
docker compose \
  -f docker-compose.yml \
  -f docker-compose.monthly-pdf.yml \
  up -d --no-deps monthly-pdf
```

No se incluyen valores de credenciales en el repositorio. Para una instalación real hay que configurar la API key de la tienda, las credenciales de n8n y los servicios externos.

## Estado y límites

Este repositorio es una copia personal del proyecto académico y se publica como portfolio técnico cuando la revisión de secretos y datos esté completa.

Algunas integraciones requieren configuración local y autorización explícita antes de publicar o ejecutar workflows con efectos externos. La documentación distingue entre pruebas estáticas, pruebas locales, ejecuciones controladas e integraciones reales.
