# 📝 OpenTodo: Gestor de tareas autohospedado y local-first

[![GitHub release](https://img.shields.io/github/v/release/OpenTodoApp/OpenTodo?style=flat-square&logo=github)](https://github.com/OpenTodoApp/OpenTodo/releases)
[![Docker Pulls](https://img.shields.io/docker/pulls/ghcr.io/opentodoapp/opentodo?style=flat-square&logo=docker)](https://github.com/OpenTodoApp/OpenTodo/pkgs/container/opentodo)
[![License](https://img.shields.io/github/license/OpenTodoApp/OpenTodo?style=flat-square)](https://github.com/OpenTodoApp/OpenTodo/blob/main/LICENSE)
[![Discord](https://img.shields.io/discord/1077397397397397397?style=flat-square&logo=discord&label=Discord)](https://discord.gg/mmSsuCRduD)

## 📋 Descripción general

**OpenTodo** es una aplicación de gestión de tareas de código abierto diseñada para ejecutarse en tu propio servidor. Adopta un enfoque **local-first**: cada dispositivo mantiene una copia completa de los datos, permitiendo leer y escribir sin conexión; los cambios se sincronizan cuando hay conectividad.

El backend es un único binario Go con SQLite embebido, sin dependencias externas, y el frontend es una PWA React que funciona en navegador, iOS y Android. El proyecto está licenciado bajo **AGPL-3.0**, no tiene telemetría, ni niveles de pago, ni cuenta centralizada.

> **Un solo contenedor o binario, una base de datos SQLite, cero configuración obligatoria y funcionamiento offline real en todos los dispositivos.**

## ✨ Características principales

- **Captura en lenguaje natural**: Escribe tareas como las dices: *"Llamar a Sara el miércoles que viene a las 3pm #trabajo p1"* y OpenTodo extrae fecha, hora, proyecto y prioridad. Soporta dictado, menú compartir del móvil, extensiones de navegador (Chrome, Firefox) y reenvío de correo.
- **Planificación diaria y semanal**: La vista Hoy muestra lo vencido y lo pendiente. Arrastra tareas al calendario Día o Semana con estimaciones de duración para ver si el día encaja (time-blocking).
- **Modo Foco con temporizadores**: Abre una tarea en Foco y usa Pomodoro, Flowtime o cuenta atrás. El tiempo se registra automáticamente en la tarea.
- **Colaboración y uso compartido**: Comparte proyectos con familia o equipo como visor, editor o admin. Asigna tareas, comenta y edita offline; los cambios se fusionan al reconectar.
- **Datos tuyos, portables y cifrados**: Todo vive en una carpeta del servidor. Exporta/importa en cualquier momento, programa copias de seguridad cifradas a disco, S3 o WebDAV. Cifrado de extremo a extremo opcional: el servidor solo guarda texto cifrado.
- **Importación desde otras apps**: Importa desde Todoist, TickTick, Things, Super Productivity, Microsoft To Do, Apple Reminders y más, con vista previa y deshacer.
- **Notas, hábitos e IA opcional**: Escribe notas junto a las tareas y conviértelas en tareas. Rastrea hábitos con rachas y recordatorios. Asistente de IA y MCP desactivados por defecto, cada cambio reversible.
- **Integraciones y extensibilidad**: CLI `ot`, plugin Obsidian, CalDAV para apps de calendario, API REST con especificación OpenAPI 3.1 estable en 1.x, nodos n8n.

## 📋 Requisitos del sistema

- Docker y Docker Compose (recomendado)
- Go 1.27+ y Node 22+ para compilar desde fuente
- GNU Make
- Arquitectura linux/amd64 o linux/arm64 (imagen multiarch)
- Mínimo ~20 MB RAM en reposo, funciona en Raspberry Pi 3 o VPS de 512 MB

## 🐳 Instalación

### Docker Compose (recomendado)

Clona el repositorio y levanta el contenedor. Los datos persisten en el volumen `opentodo-data`. La primera visita crea la cuenta de propietario sin configuración adicional.

```bash
git clone https://github.com/OpenTodoApp/OpenTodo.git
cd OpenTodo
docker compose up -d
```

### Docker run rápido

Una sola orden para probar en local. El volumen `opentodo-data` guarda la base de datos SQLite.

```bash
docker run -d -p 8080:8080 -v opentodo-data:/data ghcr.io/opentodoapp/opentodo:stable
```

### Binario único

Descarga el binario para tu SO/arquitectura desde la última release y ejecútalo. Sirve en puerto 8080 y guarda datos en `./data`.

```bash
# Ejemplo Linux amd64
wget https://github.com/OpenTodoApp/OpenTodo/releases/latest/download/opentodo-linux-amd64
chmod +x opentodo-linux-amd64
./opentodo-linux-amd64
```

### Desde código fuente

Requiere Go 1.27+, Node 22+ y Make. Compila la web y el servidor en `bin/opentodo` y lo arranca en puerto 8080.

```bash
git clone https://github.com/OpenTodoApp/OpenTodo.git
cd OpenTodo
make run
```

## ⚙️ Configuración

1. **Variables de entorno principales** — Todas son opcionales con valores por defecto seguros. Se definen en `.env` junto a `docker-compose.yml` o en el panel de Coolify.

   ```bash
   # URL pública para cookies seguras y comprobación Origin
   OPENTODO_BASE_URL=https://todo.ejemplo.com
   
   # Publicar solo en localhost detrás de proxy inverso
   OPENTODO_BIND=127.0.0.1
   
   # Puerto del contenedor (por defecto 8080)
   OPENTODO_PORT=8080
   
   # Permitir registro tras la primera cuenta (por defecto false)
   OPENTODO_ALLOW_SIGNUP=false
   
   # Token de configuración inicial (16+ chars)
   OPENTODO_SETUP_TOKEN=token-seguro
   
   # Código de configuración único desde logs ("required" para activar)
   OPENTODO_SETUP_CODE=required
   
   # Nivel de log: debug, info, warn, error
   OPENTODO_LOG_LEVEL=info
   
   # Activar CalDAV (/dav/)
   OPENTODO_CALDAV=true
   
   # Activar endpoint MCP (/mcp/)
   OPENTODO_MCP=true
   
   # Web push para recordatorios (on por defecto, "off" para desactivar)
   OPENTODO_PUSH=off
   
   # Límites de importación (MB)
   OPENTODO_IMPORT_MAX_MB=20
   
   # Días de retención en papelera (0 = manual)
   OPENTODO_TRASH_RETENTION_DAYS=30
   ```

2. **Configuración de copias de seguridad programadas** — Preajustes aplicados solo en el primer arranque; luego gana la UI en Ajustes → Copias de seguridad.

   ```bash
   OPENTODO_BACKUP_DESTINATION=local        # local | s3 | webdav
   OPENTODO_BACKUP_SCHEDULE=daily           # off | hourly | daily | weekly
   OPENTODO_BACKUP_TIME=03:00
   OPENTODO_BACKUP_KEEP=7
   OPENTODO_BACKUP_LOCAL_DIR=/data/backups
   
   # Para S3:
   OPENTODO_BACKUP_S3_ENDPOINT=https://s3.eu-central-1.amazonaws.com
   OPENTODO_BACKUP_S3_REGION=eu-central-1
   OPENTODO_BACKUP_S3_BUCKET=mi-bucket
   OPENTODO_BACKUP_S3_ACCESS_KEY=...
   OPENTODO_BACKUP_S3_SECRET_KEY=...
   
   # Cifrado de backup:
   OPENTODO_BACKUP_PASSPHRASE_FILE=/run/secrets/opentodo_backup_passphrase
   ```

3. **Single Sign-On (OIDC)** — Variables que bloquean los campos en Ajustes → Single sign-on si se definen.

   ```bash
   OPENTODO_OIDC_ISSUER=https://sso.ejemplo.com/realms/home
   OPENTODO_OIDC_CLIENT_ID=opentodo
   OPENTODO_OIDC_CLIENT_SECRET=secreto
   OPENTODO_OIDC_DISPLAY_NAME=Mi SSO
   OPENTODO_OIDC_SSO_ONLY=false
   ```

4. **Email a tarea (IMAP)** — Convierte correos enviados a una dirección en tareas. Requiere las cuatro variables juntas.

   ```bash
   OPENTODO_EMAIL_ADDRESS=tarea@ejemplo.com
   OPENTODO_EMAIL_IMAP_HOST=imap.ejemplo.com:993
   OPENTODO_EMAIL_IMAP_USER=tarea@ejemplo.com
   OPENTODO_EMAIL_IMAP_PASSWORD=secreto
   OPENTODO_EMAIL_IMAP_MAILBOX=INBOX
   OPENTODO_EMAIL_POLL_SECONDS=60
   OPENTODO_EMAIL_PROCESSED=move:OpenTodo/Procesados
   ```

## 🚀 Primeros pasos

1. **Despliega** usando Docker Compose (recomendado) o cualquiera de los métodos de instalación.
2. **Accede** a la interfaz web en `http://localhost:8080` (o tu dominio configurado).
3. **Crea la cuenta de propietario** en la primera visita — no requiere configuración previa.
4. **Configura** tu URL base (`OPENTODO_BASE_URL`) si usas proxy inverso para cookies seguras y PWA.
5. **Opcional**: Activa CalDAV, MCP, backups programados, OIDC o email-a-tarea mediante variables de entorno.
6. **Instala la PWA** desde el navegador (escritorio/móvil) o descarga las apps nativas iOS/Android.
7. **Importa** tus tareas desde Todoist, TickTick, Things, etc. usando la herramienta de importación integrada.

## 💡 Casos de uso

- Gestión personal de tareas y proyectos con metodología GTD
- Tableros Kanban para planificación visual
- Uso familiar: listas de la compra, tareas del hogar, recordatorios compartidos
- Equipos pequeños: asignación de tareas, comentarios, historial de cambios
- Uso offline en viajes o zonas sin cobertura: edición completa y sincronización posterior
- Migración desde Todoist, TickTick, Things, Microsoft To Do, Apple Reminders
- Automatización vía CLI, API REST, CalDAV, webhooks, MCP o nodos n8n

## 🔒 Acceso remoto seguro

Para exponer OpenTodo de forma segura en internet:

- Usa un **proxy inverso** (Traefik, Nginx Proxy Manager, Caddy) con **TLS automático** (Let's Encrypt).
- Configura `OPENTODO_BASE_URL=https://todo.tudominio.com` y `OPENTODO_BIND=127.0.0.1`.
- Habilita **Authelia, Authentik o Cloudflare Access** delante del proxy para 2FA y políticas de acceso.
- Considera **Tailscale / WireGuard** para acceso solo VPN sin exponer puertos públicos.
- Activa `OPENTODO_SETUP_TOKEN` y `OPENTODO_SETUP_CODE=required` para proteger la configuración inicial.

## 🛠️ Gestión y mantenimiento

### Actualizaciones

Las etiquetas de imagen: `:stable` (última release), `:1` (serie 1.x), `:1.13` (línea 1.13), `:1.13.2` (versión fija), `:latest` (rama main). Las actualizaciones desde 0.1.0 funcionan directamente y no hay cambios rotundos dentro de 1.x.

```bash
docker compose pull
docker compose up -d
```

### Copias de seguridad manuales

Desde la UI: Ajustes → Copias de seguridad → Crear ahora. O vía CLI `ot backup create`. Los backups incluyen base de datos, adjuntos y configuración; pueden cifrarse con frase de paso.

```bash
ot backup create --destination local --passphrase "frase-segura"
```

### Restauración

Sustituye el volumen `opentodo-data` por uno restaurado o usa `ot backup restore` apuntando al archivo de backup. El servidor debe estar detenido al restaurar el volumen directamente.

```bash
docker compose down
# Restaurar volumen opentodo-data desde backup
docker compose up -d
```

### Monitorización y salud

Healthcheck integrado (`/opentodo healthcheck`) cada 30s. Logs en stdout con nivel configurable. Métricas básicas expuestas en `/metrics` (formato Prometheus) si se habilita en configuración avanzada.

```bash
docker compose logs -f opentodo
# Comprobar estado
curl -f http://localhost:8080/health
```

### Stack técnico

- **Go 1.27** (backend, binario único, SQLite embebido)
- **React 18 + TypeScript** (frontend PWA)
- **Vite** (build y HMR en desarrollo)
- **IndexedDB** (persistencia local-first en cliente)
- **SQLite** (base de datos servidor, archivo único)
- **Hybrid Logical Clocks + log de operaciones por campo** (sync)
- **OpenAPI 3.1** (API REST estable en 1.x)
- **CalDAV** (integración calendarios)
- **MCP** (Model Context Protocol para IA)
- **Distroless static Debian 12** (imagen runtime ~50 MB)

## 📝 Licencia

**AGPL-3.0** — Código abierto, sin telemetría, sin niveles de pago, sin cuenta centralizada.  
Ver [LICENSE](https://github.com/OpenTodoApp/OpenTodo/blob/main/LICENSE) en el repositorio.

---

> 📖 **Artículo original**: [OpenTodo: Gestor de tareas autohospedado y local-first](https://genbyte.blogspot.com/2026/12/opentodo-gestor-de-tareas-autohospedado.html)  
> 🎥 **Vídeo tutorial**: [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)  
> 💬 **Comunidad**: [Discord](https://discord.gg/mmSsuCRduD) | [GitHub Discussions](https://github.com/OpenTodoApp/OpenTodo/discussions)