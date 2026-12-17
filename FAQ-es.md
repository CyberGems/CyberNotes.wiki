[English](FAQ) · **Español**

# Preguntas frecuentes

Preguntas generales sobre las funciones, la configuración y la resolución de problemas de CyberNotes.

---

## General

### ¿Qué es CyberNotes?
CyberNotes es una aplicación de escritorio para tomar notas centrada en la privacidad, con texto enriquecido, carpetas, pestañas y notas flotantes. Guarda todos los datos 100 % en local, en una base de datos SQLite (better-sqlite3 con WAL), sin nube, sin cuentas y sin seguimiento.

### ¿CyberNotes es gratuito?
Sí. CyberNotes es gratuito y de código abierto bajo la licencia GPL-3.0-only. Puedes ayudar a que siga siendo gratuito [aquí](https://github.com/CyberGems/CyberNotes#%EF%B8%8F-donate).

### ¿Dónde se guardan mis datos?
Todos los datos se guardan en local, en `%APPDATA%\CyberNotes\`. No se envía nada a servidores externos.

### ¿Puedo usar CyberNotes sin conexión?
Sí. CyberNotes funciona completamente sin conexión. Solo la comprobación de actualizaciones necesita internet.

---

## Edición

### ¿Qué editor usa CyberNotes?
CyberNotes usa TipTap (ProseMirror) para el texto enriquecido con atajos Markdown.

### ¿Puedo usar Markdown?
Sí. Escribe los atajos Markdown (`##`, `>`, `-`, etc.) para aplicar el formato al instante.

### ¿Admite imágenes CyberNotes?
Sí. Inserta imágenes en las notas. Se guardan en local, en `%APPDATA%\CyberNotes\images\`.

### ¿Hay corrector ortográfico?
Sí. Corrección ortográfica multilingüe con una insignia en el pie para cambiar de diccionario. Consulta [Edición](Editing-es#corrección-ortográfica).

### ¿Las notas se guardan automáticamente?
Sí. El guardado automático está activado por defecto y Ctrl+S guarda manualmente. El pie del editor y las notas flotantes muestran el estado del guardado y la hora del último guardado correcto; al pasar el ratón o enfocarlo con el teclado se ve la fecha y hora completas.

---

## Organización

### ¿Puedo organizar las notas en carpetas?
Sí. Crea carpetas con nombres, iconos y colores personalizados. Arrastra las notas entre carpetas.

### ¿Cómo marco una nota como favorita?
Haz clic en la estrella o haz clic derecho → Alternar favorita. Las notas con estrella aparecen en el filtro Favoritos.

### ¿Puedo buscar notas?
Sí. Búsqueda de texto completo en títulos, vistas previas y contenido.

### ¿Admite pestañas CyberNotes?
Sí. Abre varias notas en pestañas. La restauración de sesión recuerda las pestañas abiertas.

---

## Seguridad

### ¿Cómo establezco una contraseña maestra?
Ve a Configuración → Seguridad → elige un método de desbloqueo (contraseña o PIN de 4 a 8 dígitos). Tu secreto se guarda con hash bcrypt. Guarda el código de recuperación que se muestra después.

### He olvidado la contraseña maestra
Haz clic en «¿Olvidaste tu contraseña?» en la pantalla de bloqueo e introduce tu código de recuperación para crear un secreto nuevo. Sin un código configurado no se puede recuperar el acceso: exporta las notas si puedes o, si no, hay que reiniciar la base de datos.

### ¿Qué es el bloqueo automático?
El bloqueo automático protege tus notas tras un período de inactividad. Ajusta el tiempo de espera en Configuración → Seguridad.

### ¿Qué es el escudo de privacidad?
El escudo de privacidad oculta el contenido de las notas cuando la aplicación se minimiza o se oculta, para evitar miradas indiscretas.

### ¿Qué son los ajustes de teclas de bloqueo?
Configuración → Teclas de bloqueo puede desactivar Bloq Mayús tras un período ajustable de inactividad del teclado en el editor. La barra de título muestra su estado y la cuenta atrás, y un aviso que se puede cerrar confirma la desactivación automática. La misma pestaña configura un aviso en pantalla para Bloq Mayús, Bloq Num, Bloq Despl e Insert, el sonido compartido con su interruptor maestro y una vista previa de cada tecla notificada. El aviso se pausa al pasar el ratón, se cierra con un clic y puede quedarse hasta que se cierre.

---

## Personalización

### ¿Qué temas hay disponibles?
- CyberNotes (predeterminado)
- Gray
- Light

### ¿Puedo cambiar el color de acento?

Sí. **Configuración → Apariencia → Color de acento** ofrece once colores, incluidos **Original (cian)**, el predeterminado, **Índigo**, el antiguo original, y **Plata**. La selección se aplica a CyberNotes y Claro y se guarda al reiniciar. Gris permanece neutro y conserva tu selección para los otros temas. Consulta [Color de acento](Customization-es#color-de-acento) para ver la lista completa.

### ¿Puedo usar un fondo personalizado?
Sí. Establece un fondo propio en Configuración → Apariencia.

### ¿Puedo ajustar los efectos de cristal?
Sí. Configura la intensidad del desenfoque (0–40 px) y la opacidad de la superposición (0–95 %).

### ¿CyberNotes es multilingüe?
Sí. Interfaz completa en inglés, español, alemán, francés, italiano y portugués (Brasil), con cambio instantáneo.

---

## Datos

### ¿Puedo exportar las notas?
Sí. Exporta en Markdown, HTML o como copia de seguridad JSON. Consulta [Copias de seguridad](Backup-es).

### ¿Puedo importar notas?
Sí. Importa desde una copia de seguridad JSON. Antes de importar se crea automáticamente una copia de seguridad. Consulta [Copias de seguridad](Backup-es).

### ¿Cómo hago una copia de seguridad de mis datos?
Exporta a JSON para una copia completa con todas las notas, carpetas, metadatos e imágenes. CyberNotes también puede crear copias automáticas con la periodicidad que elijas: cada copia es un único archivo portable con la base de datos y las imágenes, guardado en la carpeta que decidas y conservando entre 1 y 7 copias. Restaura cualquiera desde Configuración → Copias y datos. Consulta [Copias de seguridad](Backup-es) para todas las opciones.

### ¿Puedo borrarlo todo de una vez?
Sí. Configuración → Copias y datos incluye una acción en la Zona de peligro que elimina permanentemente notas, carpetas, notas adhesivas, imágenes, estadísticas y ajustes, incluida la contraseña de acceso. Las copias automáticas se conservan. No se puede deshacer.

---

## Resolución de problemas

### Windows muestra un aviso de SmartScreen al instalar
Es normal en las versiones nuevas hasta que Windows les dé reputación suficiente; consulta [Instalación y configuración](Installation-and-Setup-es#windows-smartscreen): haz clic en **Más información** y después en **Ejecutar de todos modos**.

### Las notas no se guardan
- Comprueba si el guardado automático está activado
- Prueba a guardar manualmente (Ctrl+S)
- Verifica que quede espacio libre en el disco

### El atajo global no funciona
- Comprueba si hay conflictos con otras aplicaciones
- Verifica el atajo en Configuración → Sistema
- Prueba otra combinación de teclas

### CyberNotes no arranca
- Asegúrate de que las dependencias de Node.js están instaladas
- Prueba a ejecutarlo como Administrador
- Revisa el Visor de eventos de Windows por si hay errores

### El corrector ortográfico no funciona
- Verifica los ajustes de idioma
- Comprueba que el corrector esté activado (insignia del pie)
- Un idioma recién activado necesita internet una vez para descargar su diccionario

---

## Colaborar

### ¿Cómo informo de un error?
Abre una incidencia en [GitHub Issues](https://github.com/CyberGems/CyberNotes/issues) con:
- Versión de CyberNotes
- Versión de Windows
- Pasos para reproducirlo
- Comportamiento esperado frente al obtenido

### ¿Cómo aporto código?
1. Haz un fork del repositorio
2. Crea una rama para tu función
3. Envía una solicitud de cambios
4. Describe tus cambios en la descripción de la solicitud

### ¿Cómo ayudo con las traducciones?
Los textos de la interfaz están en `src/languages.ts`. Envía una solicitud de cambios con tu traducción.

### ¿Cómo puedo donar?
Consulta la [sección Donar](https://github.com/CyberGems/CyberNotes#%EF%B8%8F-donate) del README principal.
