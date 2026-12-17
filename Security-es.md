[English](Security) · **Español**

# Seguridad

CyberNotes incluye funciones de seguridad sólidas: desbloqueo con contraseña o PIN, códigos de recuperación sin conexión, bloqueo automático, escudo de privacidad y el gestor de teclas de bloqueo.

---

## Método de desbloqueo (contraseña o PIN)

### Elegir un método
1. Ve a Configuración → Seguridad
2. Elige **Método de desbloqueo**: contraseña o PIN (de 4 a 8 dígitos)
3. Escribe y confirma el secreto nuevo (se pide el actual para cambiarlo)
4. Los secretos se guardan con hash bcrypt; no se permite reutilizar el secreto actual

### Código de recuperación
Cada secreto de bloqueo debería tener un código de recuperación de un solo uso:
1. Después de guardar una contraseña o PIN sin código configurado, un diálogo muestra el código generado
2. Cópialo en un lugar seguro **fuera de este ordenador** y confirma para continuar
3. Regenera el código cuando quieras desde Configuración → Seguridad (el anterior deja de funcionar)
4. Campo de pista opcional, visible en la pantalla de bloqueo
5. Flujo de olvido en la pantalla de bloqueo: introduce el código y crea un secreto nuevo; el código es de un solo uso y se sustituye en el mismo paso, y el código nuevo se muestra antes de desbloquear
6. Tras cinco intentos fallidos en diez minutos, cada fallo adicional espera 30 segundos, duplicándose con bloqueos repetidos hasta 30 minutos; el mismo límite se aplica a contraseña y recuperación
7. Cambiar o quitar la contraseña revalida el secreto actual en el proceso principal

### Hash de la contraseña
- bcryptjs (JavaScript puro)
- Hash con sal
- Nada se guarda en texto plano

### Pantalla de bloqueo
Mientras está bloqueada:
- Se requiere la contraseña para desbloquear
- Las notas son inaccesibles
- Un temporizador muestra el tiempo transcurrido desde el bloqueo

---

## Bloqueo automático

### Configuración
Bloqueo automático tras un período de inactividad:
| Opción | Rango |
|---|---|
| **Tiempo de espera** | De 1 minuto a 24 horas |
| **Desactivado** | 0 (bloqueo automático apagado) |

### Cómo funciona
1. No se detecta actividad de teclado ni de ratón
2. La cuenta atrás llega al tiempo de espera
3. Aparece la pantalla de bloqueo
4. Se pide la contraseña para continuar

### Casos de uso
- Levantarte del ordenador
- Evitar accesos no autorizados
- Entornos compartidos o públicos

---

## Escudo de privacidad

### Qué hace
Cuando la aplicación se oculta o se minimiza:
- Se activa el escudo de pantalla
- Evita miradas indiscretas
- Oculta el contenido de las notas

### Cuándo se activa
| Disparador | Acción |
|---|---|
| **Minimizar** | Se activa el escudo |
| **Ocultar en la bandeja** | Se activa el escudo |
| **Cambiar a otra aplicación** | Se activa el escudo |

---

## Gestor de teclas de bloqueo

### Qué hace
Vigila Bloq Mayús, Bloq Num, Bloq Despl e Insert, y puede:
- Desactivar Bloq Mayús tras un período configurable de inactividad del teclado (de 5 segundos a 24 horas)
- Mostrar el estado activo y la cuenta atrás o el progreso en la barra de título
- Mostrar un aviso que se puede cerrar tras la desactivación automática
- Mostrar un aviso en pantalla cuando cambia una tecla notificada, con ancla por monitor, opacidad, duración temporal o persistente, pausa al pasar el ratón, cierre con clic, botón de cerrar al pasar el ratón y ocultación automática con una ventana en pantalla completa
- Reproducir un sonido compartido para cada tecla notificada

### Presets de sonido
| Preset | Descripción |
|---|---|
| **Click** | Clic mecánico |
| **Beep** | Pitido cibernético |
| **Chime** | Campanilla digital |
| **Glitch** | Destello glitch |

El interruptor maestro **Reproducir sonido de teclas Lock** silencia todo sonido de teclas de bloqueo sin perder el preset elegido. El preset y el alcance siguen las teclas notificadas elegidas en Configuración → Teclas de bloqueo.

### Alcance del sonido
| Alcance | Descripción |
|---|---|
| **Aplicación** | Sonido solo cuando CyberNotes tiene el foco |
| **Global** | Sonido cada vez que cambia una tecla notificada |

### Tecnología de audio
- Sintetizador de Web Audio API
- Sin archivos externos
- Generación de audio en JavaScript puro

---

## Cifrado de los datos

### Almacenamiento
- Base de datos SQLite (better-sqlite3) guardada en local
- Imágenes en los datos locales de la aplicación
- Sin transmisión de tus notas a la nube
- Las comprobaciones automáticas de actualizaciones contactan con GitHub; no se envían notas ni ajustes

### Qué permanece en local
| Dato | Ubicación |
|---|---|
| **Base de datos** | `%APPDATA%\CyberNotes\cybernotes.db` |
| **Imágenes** | `%APPDATA%\CyberNotes\images\` |
| **Configuración** | Tabla de configuración de SQLite |
| **Hash de la contraseña** | Tabla de configuración de SQLite |

### Política de privacidad

La declaración completa de la app, con la lista de conexiones automáticas y cómo desactivarlas, está en [PRIVACY.es.md](https://github.com/CyberGems/CyberNotes/blob/main/PRIVACY.es.md). La declaración general de la suite está en [cybergems.org/es/privacy](https://cybergems.org/es/privacy).

