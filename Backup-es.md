[English](Backup) · **Español**

# Copias de seguridad

CyberNotes guarda notas, carpetas, metadatos e imágenes en el dispositivo, así que una copia es un único archivo portable que tú controlas. La exportación, la importación y las copias automáticas están en **Configuración → Respaldo y Datos**.

## Exportar

| Formato | Contenido |
|---|---|
| **Markdown** | Texto plano con formato markdown |
| **HTML** | Documento HTML con estilos |
| **JSON** | Copia completa con todos los metadatos |

La exportación JSON es la que conviene conservar como copia: incluye todas las carpetas y notas, y las imágenes van dentro del mismo archivo, así que se mantiene portable entre equipos.

## Importar

1. Ve a Configuración → Respaldo y Datos → **Importar**
2. Selecciona el archivo de copia JSON
3. Se guarda una instantánea de la base de datos actual antes de importar
4. Las notas y carpetas del archivo se **fusionan** con tu biblioteca; las notas existentes se conservan

Para reemplazar la biblioteca con una copia en lugar de fusionarla, usa **Restaurar…** en la lista de copias automáticas.

## Copias automáticas

| Ajuste | Opciones / Predeterminado |
|---|---|
| **Copia automática** | Activada por defecto |
| **Frecuencia** | Cada 6 horas, 12 horas, diaria (predeterminado) o semanal |
| **Copias conservadas** | 1, 3 (predeterminado), 5 o 7; las más antiguas se eliminan automáticamente |
| **Carpeta de copias** | Cualquier carpeta (predeterminado: dentro de la carpeta de datos de CyberNotes) |

Cada copia automática es un único archivo JSON portable que lleva la base de datos y las imágenes juntas. Usa **Crear copia ahora** para crear una copia al instante y **Restaurar…** para recuperar una copia desde la propia aplicación.

## Qué no incluye una copia

Las instantáneas del historial de versiones se guardan localmente y **no** forman parte de las copias JSON. Consulta [Edición](Editing-es) para saber cómo funcionan.

## Relacionado

- [Configuración](Settings-es) — la sección Gestión de datos y los detalles de la base de datos
- [Edición](Editing-es) — historial de versiones e instantáneas
- [Instalación y configuración](Installation-and-Setup-es) — dónde se guardan las notas y las imágenes
