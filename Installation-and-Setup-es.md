[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía explica cómo instalar CyberNotes, compilarlo desde el código fuente y mantenerlo actualizado.

---

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 de 64 bits o posterior |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 2 GHz o equivalente |
| **Memoria** | 4 GB |
| **Espacio en disco** | ~200 MB |
| **Entorno de ejecución** | Ninguno (Electron incluye todas las dependencias) |
| **Privilegios** | Usuario estándar |
---

## Métodos de instalación

### Instalador (recomendado)
1. Descarga el instalador más reciente desde [Versiones](https://github.com/CyberGems/CyberNotes/releases/latest)
2. Ejecuta el instalador `.exe`
3. Sigue el asistente de instalación
4. Abre CyberNotes

### Qué hace el instalador
- Instala la aplicación
- Crea accesos directos en el menú Inicio
- Crea un acceso directo en el escritorio (opcional)
- Ofrece iniciar con Windows

### Versión portable
1. Descarga la compilación portable desde versiones
2. Ejecútala directamente, sin instalación
3. La configuración se guarda en la carpeta de la aplicación

### Windows SmartScreen

Windows puede mostrar un aviso de SmartScreen la primera vez que ejecutes el instalador de CyberNotes; es normal hasta que Windows le dé reputación suficiente al archivo. Lo mismo puede ocurrir al abrir la versión portable.

Para continuar:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

---

## Primer arranque

En el primer inicio con un perfil nuevo, CyberNotes muestra una pantalla de bienvenida antes de crear cualquier nota:

1. Elige el idioma de la interfaz; las notas de bienvenida se crean en ese idioma
2. Elige un tema, con vista previa en vivo mientras decides
3. Opcionalmente, escribe el nombre que se usará en los saludos según la hora (puedes omitirlo)
4. Elige **Comenzar** u **Omitir** para completar la configuración y crear las notas de bienvenida, o cierra la aplicación desde la pantalla de bienvenida para dejar la configuración inicial pendiente hasta el próximo inicio

Las bibliotecas existentes omiten esta pantalla. No hay ninguna entrada de menú para volver a abrirla después de la configuración.

---

## Compilar desde el código fuente

### Requisitos previos
| Herramienta | Versión |
|---|---|
| **Node.js** | v18+ (se recomienda LTS) |
| **npm** | La más reciente |

### Preparación

```powershell
# Clonar el repositorio
git clone https://github.com/CyberGems/CyberNotes.git
cd CyberNotes

# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm run dev
```

### Compilar para producción

```powershell
# Compilar la aplicación Electron con instalador
npm run build:electron
```

### Resultados de la compilación
| Salida | Ubicación |
|---|---|
| **Instalador NSIS** | `release/CyberNotes_Setup_X.X.X.exe` |
| **Portable** | `release/CyberNotes_Portable_X.X.X.exe` |

---

## Inicio automático

CyberNotes puede abrirse automáticamente al iniciar sesión:

### Activar o desactivar
- **Configuración** → Sistema → **Inicio automático**
- O bien: Configuración de Windows → Aplicaciones → Inicio → Activa CyberNotes

---

## Actualización automática

### Cómo funciona
1. CyberNotes consulta las versiones de GitHub al iniciar
2. Comprobación en segundo plano cada 6 horas
3. Una barra de progreso muestra el estado de la descarga
4. Se descarga y reinicia automáticamente al terminar

### Opciones de actualización
| Opción | Descripción |
|---|---|
| **Buscar actualizaciones automáticamente** | Activa o desactiva la comprobación de actualizaciones |

### Actualización manual
1. Ve a Configuración → Sistema → **Buscar actualizaciones**
2. O bien: descarga el instalador más reciente desde versiones

---

## Bandeja del sistema

Consulta [Bandeja del sistema](System-Tray-es) para el menú completo, el panel de ayuda y el comportamiento de la bandeja.

---

## Ubicación de los datos

### Ubicaciones predeterminadas
| Dato | Ubicación |
|---|---|
| **Base de datos** | `%APPDATA%\CyberNotes\cybernotes.db` |
| **Imágenes** | `%APPDATA%\CyberNotes\images\` |
| **Configuración** | Tabla de configuración de SQLite |

---

## Desinstalación

### Desinstalación estándar
1. Configuración de Windows → Aplicaciones → Aplicaciones instaladas
2. Busca CyberNotes → Haz clic en **Desinstalar**

### Qué se elimina
- Archivos del programa
- Accesos directos del menú Inicio
- Entrada de inicio automático

### Qué se conserva
- La base de datos y las imágenes (en `%APPDATA%\CyberNotes`)

> ⚠️ Para eliminar todos los datos, borra manualmente `%APPDATA%\CyberNotes` después de desinstalar.
