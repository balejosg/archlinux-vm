# Arch Linux VM para VirtualBox (Edición Agentes IA + Python)

Máquina virtual oficial de Arch Linux configurada para desarrollo con **Python**, administración de sistemas, contenedores y trabajo con **agentes de IA** (`agy`, `opencode` y `herdr`). Diseñada para trabajar de forma sincronizada con tu editor en el equipo anfitrión mediante la carpeta compartida `~/trabajo`.

## 🚀 Descarga
Puedes descargar el archivo `.ova` listo para importar en VirtualBox desde la web oficial o directamente desde GitHub Releases:

* 🌐 **Página Web / GitHub Pages**: [https://balejosg.github.io/archlinux-vm/](https://balejosg.github.io/archlinux-vm/)
* 📖 **Caso de Estudio (Cómo se hizo con IA)**: [https://balejosg.github.io/archlinux-vm/como-se-hizo.html](https://balejosg.github.io/archlinux-vm/como-se-hizo.html)
* 📦 **Descarga directa (.ova, ~1.3 GB)**: [ArchLinux.ova (v1.6.0)](https://github.com/balejosg/archlinux-vm/releases/download/v1.6.0/ArchLinux.ova)
* ☕ **Edición DAM1 (.ova)**: [ArchLinux-DAM1.ova (v1.6.0)](https://github.com/balejosg/archlinux-vm/releases/download/v1.6.0/ArchLinux-DAM1.ova) — la misma imagen con JDK 21 y Maven, con los plugins básicos de Maven ya descargados

---

## 🔑 Credenciales y Configuración

| Parámetro | Valor |
| :--- | :--- |
| **Usuario** | `alumno` |
| **Contraseña** | `alumno` |
| **Permisos** | Administrador completo (`sudo`) |
| **Python Toolchain** | **Python 3** (`python`, `pip`, `psutil`, `requests`, `rich`) |
| **Agentes IA y AUR** | `agy` (Antigravity CLI), `opencode`, `herdr` y `paru` |
| **Contenedores** | `docker` y `docker compose` (usuario en grupo `docker`) |
| **Herramientas de Análisis** | `ripgrep` (`rg`), `fd`, `tree`, `htop`, `glances`, `jq` |
| **Carpeta compartida Host** | Preconfigurada en `/home/alumno/trabajo` |
| **Localización** | España (`es_ES.UTF-8`, zona horaria `Europe/Madrid`) |
| **Teclado** | Español (`KEYMAP=es`) |
| **SSH** | Habilitado (`sshd`) en puerto anfitrión `2222` |
| **Terminal Web (`ttyd`)** | `http://localtest.me:7681` o `http://127.0.0.1:7681` (para copiar/pegar URL y código de `agy` desde Firefox) |
| **Servidor web (`nginx`)** | `http://localtest.me:8080` o `http://127.0.0.1:8080` (puerto 80 de la VM; ficheros en `/srv/http`) |
| **Guest Additions** | `virtualbox-guest-utils` activo |

---

## 🐍 Entorno de Desarrollo y Agentes IA

### 1. Agentes Preconfigurados
Los agentes (`agy`, `opencode` y `herdr`) vienen preinstalados y configurados con directrices técnicas en `AGENTS.md` para ayudar en el desarrollo con **Python**, scripts de Bash, Docker y administración de sistemas.

### 2. Estructura de Contexto en `~/trabajo`
```text
~/trabajo/
├── proyectos/             <-- Proyectos desarrollados desde tu editor en el host
├── AGENTS.md              <-- Directrices del asistente de IA
└── LEEME.txt              <-- Resumen de uso rápido
```

---

## 📁 Cómo vincular tu carpeta local de trabajo

1. En VirtualBox: **Dispositivos ➡️ Carpetas compartidas ➡️ Preferencias...**
2. Añade (+) tu carpeta local (donde guardas tus proyectos).
3. Nombre de la carpeta: **`trabajo`**
4. Marca: **Automontar** y **Hacer permanente**.
5. Al arrancar la VM se montará sola en `~/trabajo` (o escribe `montar-trabajo` en la terminal).

---

## 💡 ¿Cómo se creó esta máquina y este proyecto con un Agente?

Todo este proyecto (la descarga de la imagen oficial, la configuración de la VM, la web en GitHub Pages, la release y el rol pedagógico) fue generado íntegramente mediante una conversación en lenguaje natural con un agente de IA.

Puedes ver la transcripción real y las instrucciones paso a paso para reproducirlo desde cualquier Linux aquí:
👉 **[Ver el Caso de Estudio Completo](https://balejosg.github.io/archlinux-vm/como-se-hizo.html)**

### Resumen rápido para reproducirlo:
1. **En tu Linux (Host)**: Asegúrate de tener instalado `virtualbox` y `git`.
2. **Elige tu agente**:
   * **Opción A (Antigravity CLI)**: `paru -S antigravity-cli` y ejecuta `agy`.
   * **Opción B (OpenCode - 100% Libre y Gratuito)**: `curl -fsSL https://opencode.ai/install | bash` y ejecuta `opencode`.
3. **Pega la primera petición**:
   > *«quiero que me prepares una vm con arch para Virtualbox. Debe tener un usuario de tipo sudo y un servidor ssh. el usuario será alumno:alumno»*
