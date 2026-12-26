[English](Editing) · **Español**

# Edición

CyberNotes utiliza el editor TipTap (ProseMirror) para el texto enriquecido, con atajos Markdown, herramientas de documento y guardado automático.

![Notas flotantes de CyberNotes dispuestas sobre el espacio de trabajo principal](images/floating-note-es.png)

*Notas flotantes fijadas sobre la ventana principal.*

---

## Formato de texto enriquecido

### Estilos de texto
| Estilo | Cómo aplicarlo |
|---|---|
| **Negrita** | Ctrl+B |
| **Cursiva** | Ctrl+I |
| **Subrayado** | Ctrl+U |
| **Tachado** | Botón de la barra |
| **Resaltado** | Botón de la barra |
| **Tipo y tamaño de letra** | Combos de la barra (se aplican a la selección) |
| **Alineación** | Botones de la barra (izquierda, centro, derecha, justificado) |
| **Quitar formato** | Botón de la barra |

### Encabezados
| Encabezado | Atajo Markdown |
|---|---|
| **H1** | `# ` |
| **H2** | `## ` |
| **H3** | `### ` |

### Listas
| Tipo | Atajo Markdown |
|---|---|
| **Lista con viñetas** | `- ` o `* ` |
| **Lista numerada** | `1. ` |
| **Lista de tareas** | `- [ ] ` |

### Bloques
| Bloque | Atajo Markdown |
|---|---|
| **Bloque de código** | ` ``` ` |
| **Cita** | `> ` |
| **Línea horizontal** | `---` |

---

## Atajos Markdown

Escribe estos caracteres al principio de una línea para aplicar el formato al instante:
| Atajo | Resultado |
|---|---|
| `# ` | Encabezado 1 |
| `## ` | Encabezado 2 |
| `### ` | Encabezado 3 |
| `- ` o `* ` | Lista con viñetas |
| `1. ` | Lista numerada |
| `> ` | Cita |
| ` ``` ` | Bloque de código |
| `---` | Línea horizontal |

---

## Enlaces e imágenes

### Enlaces
- Inserta enlaces desde la barra o con Ctrl+K
- Edita la URL y el texto visible
- Abre los enlaces con un clic (Ctrl+clic en algunos contextos)

### Imágenes
- Inserta imágenes con el botón de la barra
- Se guardan en local, en `%APPDATA%\CyberNotes\images\`
- Cambia el tamaño y la alineación de las imágenes
- Controles de tamaño y alineación disponibles

---

## Herramientas de documento

### Estadísticas
La barra de estado muestra:
| Herramienta | Descripción |
|---|---|
| **Línea/Columna** | Posición actual del cursor |
| **Recuento de palabras** | Total de palabras de la nota |
| **Recuento de caracteres** | Total de caracteres |
| **Tiempo de lectura** | Duración estimada de la lectura |

### Minimap
- Actívalo en el menú **Más → Configuración rápida**.
- Muestra una vista general del documento y permite navegar haciendo clic.

### Numeración de líneas y guías de continuación
- Muestra u oculta la columna de números en **Más → Configuración rápida** o con el control estrecho del borde izquierdo del editor.
- La columna muestra los números de línea y las marcas de continuación de las líneas partidas en toda la nota.
- Haz clic derecho en la columna para mostrar u ocultar las guías de continuación.
- El contador total de líneas se activa por separado en **Más → Configuración rápida** y aparece en la barra de estado.

## Selectores de caracteres y emoji

Usa los botones **Σ** y de la carita sonriente de la barra del editor para abrir el mapa de caracteres o el selector de emoji.

- Explora las categorías o busca por carácter, nombre, palabra clave o punto de código Unicode.
- Haz clic en un elemento para insertarlo. Haz doble clic para insertarlo y cerrar el selector.
- Usa el botón de fijar para preparar varios elementos. Haz doble clic o usa **Añadir** para reunirlos y después copia la colección o insértala en la nota.
- La categoría **Recientes** deja a mano los elementos usados hace poco.

### Historial de versiones
- Instantáneas locales automáticas mientras editas (como máximo una cada 5 minutos, hasta 50 por nota)
- Se abre desde el botón de historial de la barra de la nota
- Previsualiza cualquier versión y restáurala con un clic (antes se conserva la versión actual)

### Cómo se guardan las instantáneas
Cada instantánea guarda el contenido anterior cada vez que se guarda una nota:
- Modo automático: las instantáneas se acumulan mientras escribes (con limitación, como máximo una cada 5 minutos por nota)
- Modo manual: una instantánea por guardado manual (Ctrl+S), con la misma limitación
- Límites: 50 instantáneas por nota (se eliminan las más antiguas) y 1 MB por revisión (se omiten las notas con muchas imágenes)
- Al restaurar una versión se guarda antes el contenido actual como instantánea, para no perder nada
- Todo 100 % local; las instantáneas no se incluyen en las copias de seguridad JSON

---

## Menú contextual

### Menú de selección de texto
Haz clic derecho sobre el texto seleccionado para ver:
| Acción | Descripción |
|---|---|
| **Cortar** | Elimina y copia al portapapeles |
| **Copiar** | Copia al portapapeles |
| **Pegar** | Inserta desde el portapapeles |
| **Negrita** | Activa o desactiva la negrita |
| **Cursiva** | Activa o desactiva la cursiva |
| **Enlace** | Inserta o edita un enlace |

### Corrección ortográfica
Corrección ortográfica multilingüe (diccionarios de Chromium):
- Las palabras mal escritas se subrayan en rojo
- Haz clic derecho para ver sugerencias
- Opción para añadir al diccionario
- La insignia del pie muestra los diccionarios activos: haz clic para activar o desactivar el corrector o habilitar varios idiomas a la vez (útil si escribes en dos idiomas)

Cada diccionario se descarga automáticamente la primera vez que lo activas (hace falta internet esa única vez); después todo funciona sin conexión, sin instalar nada manualmente.

Gestiona tus palabras personalizadas (añadidas con «Añadir al diccionario») en Configuración → General → Corrector ortográfico: busca en la lista, elimina palabras o añade nuevas.

---

## Guardado automático

### Cómo funciona
- Las notas se guardan solas mientras escribes
- 1500 ms de espera tras la última pulsación
- La protección de borradores evita perder datos
- Guardado manual con Ctrl+S

### Estados de guardado
El indicador aparece en el pie del editor y en la barra de las notas flotantes. Muestra el estado actual y, tras un guardado correcto, la hora. Al pasar el ratón o enfocarlo con el teclado se ve la fecha y hora completas.

| Estado | Indicador |
|---|---|
| **Guardado** | Los cambios están guardados; se muestra la hora del último guardado |
| **Guardando** | Hay una escritura en curso |
| **Pendiente** | Hay cambios esperando a guardarse. El guardado automático espera a que dejes de escribir; en modo manual, guarda con `Ctrl+S` |
| **Error** | El último guardado ha fallado |

### Barra de la nota flotante
Cuando una nota flotante es demasiado estrecha para mostrar todas las acciones, las acciones extra pasan a un menú Más al final de la barra.

---

## Interfaz de varias pestañas

### Pestañas
Abre varias notas a la vez:
- Cada pestaña muestra una nota
- Cambia de pestaña haciendo clic
- Cierra las pestañas individualmente
- La restauración de sesión recuerda las pestañas abiertas

### Acciones de pestaña
| Acción | Descripción |
|---|---|
| **Nueva pestaña** | Abre una nota nueva |
| **Cerrar pestaña** | Cierra la nota actual |
| **Arrastrar pestaña** | Reordena las pestañas |
