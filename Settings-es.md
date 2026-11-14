[English](Settings) · **Español**

# Configuración

CyberNotes ofrece numerosas opciones de configuración desde la ventana de Configuración.

---

## Categorías de configuración

### General
| Opción | Descripción |
|---|---|
| **Tema** | CyberNotes, Gray, Light |
| **Intensidad del color** | 0–100 % |
| **Idioma** | Inglés / Español |
| **Nombre para el saludo** | Nombre usado en los saludos según la hora |
| **Fondo personalizado** | Ruta de la imagen de fondo |
| **Desenfoque de cristal** | 0–40 px |
| **Opacidad de la superposición** | 0–95 % |
| **Guardado automático** | Activa o desactiva el guardado automático |
| **Buscar actualizaciones automáticamente** | Comprueba las actualizaciones al iniciar |
| **Recordar la última nota** | Restaura la última nota abierta |
| **Recomendaciones de la suite** | Franja «Acerca de» y entrada en el menú de la bandeja |

### Configuración rápida
Abre **Más → Configuración rápida** en la barra de título para los controles habituales del editor:

| Control | Descripción |
|---|---|
| **Minimap** | Muestra u oculta la vista general del documento |
| **Contador de líneas** | Muestra el total de líneas en la barra de estado |
| **Columna de números** | Muestra u oculta la numeración junto al editor |
| **Indicadores de teclado** | Muestra los estados CAPS, NUM e INS en el pie |
| **Recuento de palabras** | Muestra el recuento de palabras en la barra de estado |
| **Barra flotante** | Muestra u oculta la barra que aparece al seleccionar texto |


---

### Seguridad
| Opción | Descripción |
|---|---|
| **Método de desbloqueo** | Contraseña o PIN de 4 a 8 dígitos |
| **Contraseña maestra** | Establece o cambia el secreto (se pide el actual) |
| **Código de recuperación** | Código de un solo uso, pista y regeneración |
| **Tiempo de bloqueo automático** | De 1 min a 24 h (0 = desactivado) |
| **Escudo de privacidad** | Escudo de pantalla al ocultar la aplicación |

---

### Editor
| Opción | Descripción |
|---|---|
| **Tipografía del editor** | Fuente base del editor |
| **Barra flotante** | Mini barra al seleccionar texto (activada por defecto) |
| **Botones de la barra** | Elige los botones visibles; los ocultos pasan al menú Más |
| **Indicadores de teclado** | Muestra CAPS, NUM e INS en el pie del editor |

---

### Notas flotantes
| Opción | Descripción |
|---|---|
| **Atajo global** | Atajo global configurable (por defecto: `Alt+Shift+F`) para crear una nota flotante desde cualquier aplicación |
| **Color por defecto** | Elige entre 10 colores (incluido Cyber Red) o Aleatorio para las notas nuevas |
| **Opacidad por defecto** | Opacidad de la ventana de las notas recién creadas (20 %–100 %) |
| **Fijar por defecto** | Mantiene las notas flotantes nuevas siempre encima |
| **Zoom por defecto** | Nivel de zoom inicial (70 %–150 %) |
| **Tamaño de ventana por defecto** | Compacta (240×260), Normal (280×320), Ancha (360×300) o Grande (420×460) |
| **Restaurar al iniciar** | Vuelve a abrir las notas flotantes al arrancar CyberNotes |
| **Visibilidad en la barra de tareas** | Oculta las notas flotantes de la barra de tareas de Windows |

---

### Estadísticas
| Opción | Descripción |
|---|---|
| **Contar estadísticas** | Aperturas y días activos en local (activado por defecto) |
| **Mostrar estadísticas** | Calcula bajo demanda |
| **Reiniciar estadísticas** | Borra el historial con confirmación |

---

### Bloq Mayús
| Opción | Descripción |
|---|---|
| **Desactivar por inactividad** | Apaga Bloq Mayús tras un período sin teclear en el editor; elige un retardo de 5 segundos a 24 horas |
| **Estado en la barra de título** | Muestra el estado y la cuenta atrás o el progreso; tras la desactivación aparece un aviso que se puede cerrar |
| **Preset de sonido** | Off, Click, Beep, Chime, Glitch |
| **Alcance del sonido** | Solo aplicación o Global |

---

### Sistema
| Opción | Descripción |
|---|---|
| **Atajo de mostrar/ocultar** | Atajo global (por defecto Alt+Shift+N, con restauración y validación; consulta Atajos de teclado) |
| **Cerrar a la bandeja** | El botón de cerrar minimiza a la bandeja |
| **Minimizar a la bandeja** | El botón de minimizar oculta en la bandeja |
| **Inicio automático** | Arranca con Windows |
| **Límites de la ventana** | Posición y tamaño guardados |
| **IDs de notas abiertas** | Pestañas de restauración de sesión |

---

## Gestión de datos

### Exportar
Exporta tus notas:
| Formato | Descripción |
|---|---|
| **Markdown** | Texto plano con formato Markdown |
| **HTML** | Documento HTML con estilos |
| **JSON** | Copia completa con todos los metadatos |

### Importar
Restaura desde una copia de seguridad:
1. Ve a Configuración → Copias y datos → **Importar**
2. Selecciona el archivo JSON de la copia
3. Se crea automáticamente una copia de seguridad antes de importar
4. Se restauran las notas

### Ubicación de la exportación
- Elige cualquier carpeta de destino
- La copia incluye todas las carpetas y notas
- Las imágenes se incluyen en la copia JSON

### Copias de seguridad automáticas
Copias programadas que se crean en segundo plano (Configuración → Copias y datos):

| Opción | Valores |
|---|---|
| **Copia automática** | Activada por defecto |
| **Frecuencia** | Cada 6 horas, 12 horas, diaria (por defecto) o semanal |
| **Copias conservadas** | 1, 3 (por defecto), 5 o 7; las más antiguas se eliminan solas |
| **Carpeta de copias** | Cualquier carpeta (por defecto, dentro de la carpeta de datos de CyberNotes) |

- Cada copia es un único archivo JSON portable que incluye juntos la base de datos y las imágenes
- Usa **Copiar ahora** para crear una copia al momento y **Restaurar…** para recuperar una desde la aplicación

---

## Base de datos

### Almacenamiento
- better-sqlite3 (SQLite con journaling WAL)
- Un único archivo de base de datos: `cybernotes.db`
- Ubicación: `%APPDATA%\CyberNotes\`

### Rendimiento
- El journaling WAL conserva cada escritura automáticamente (sin volcado manual)
- Minimiza las operaciones de disco
- Consultas ligeras para la lista (sin el HTML del contenido)
- El contenido completo se carga solo al abrir la nota

### Imágenes
- Guardadas en `%APPDATA%\CyberNotes\images\`
- Referenciadas desde el contenido de la nota
- Miniatura extraída de la primera imagen

---

## Reinicio

### Restablecimiento de fábrica
Restablece todos los ajustes a sus valores por defecto:
1. Ve a Configuración → Sistema
2. Haz clic en **Restablecimiento de fábrica**
3. Confirma el restablecimiento

> ⚠️ Esto borra todos los ajustes. Las notas se conservan salvo que las elimines expresamente.

---

## Zona de peligro

### Eliminar todos los datos
Elimina permanentemente todos los datos (Configuración → Copias y datos → Zona de peligro):
1. Haz clic en **Eliminar todo**
2. Confirma el aviso

> ⚠️ Elimina notas, carpetas, notas adhesivas, imágenes, estadísticas y ajustes, incluida la contraseña de acceso. Las copias automáticas se conservan. No se puede deshacer.
