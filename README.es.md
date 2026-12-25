<h1 align="center">
  <img src="https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/logo.webp?raw=true" height="80" alt="Self Photos Logo" />
  <p>Self Photos</p>
</h1>

<p align="center"><a href="./README.md">English</a> | <a href="./README.zh.md">中文</a> | <a href="./README.de.md">Deutsch</a> | Español | <a href="./README.fr.md">Français</a> | <a href="./README.hi.md">हिन्दी</a> | <a href="./README.it.md">Italiano</a> | <a href="./README.ja.md">日本語</a> | <a href="./README.pt.md">Português</a> | <a href="./README.ru.md">Русский</a></p>

**Self Photos** es una **aplicación de escritorio multiplataforma para gestionar fotos y vídeos**, creada con Rust. Es compatible con Windows, macOS y Linux (próximamente), y cuenta con aplicaciones para Android e iOS que permiten hacer copias de seguridad de los álbumes del móvil en el ordenador. Sus funciones principales son:

**Todas tus fotos, por fin en un solo lugar: deja que tu agente de IA fotográfica personal las organice por ti.**

<p align="center">
  <a href="https://github.com/SelfPhotos/SelfPhotos/releases/latest/"><b>⬇️ Descargar aplicación de escritorio (Windows / macOS)</b></a>
  &nbsp;|&nbsp;
  <a href="https://selfphotos.com/download"><b>⬇️ Descargar aplicación de escritorio y Android/iOS</b></a>
</p>

[![Ver el vídeo de presentación de Self Photos](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-introduction-poster.jpg?raw=true)](https://selfphotos.com)

## ✨ Funciones principales

### 💽 Biblioteca multimedia unificada

Escanea fotos y vídeos de tu ordenador, teléfonos, discos externos, WebDAV y NAS (por SMB) y reúnelos en una única biblioteca local; rutas de escaneo flexibles, reglas de exclusión, umbrales de tamaño de archivo, supervisión de archivos en tiempo real y reescaneo manual para fuentes de red.

### 📱 Copia de seguridad automática del móvil

Vincula la aplicación móvil con la aplicación de escritorio en la misma red local para realizar automáticamente copias de seguridad de fotos y vídeos originales de Android e iOS en tu ordenador.

### 📱 Copia de seguridad flexible del móvil

Haz copias de seguridad por álbum, rango de fechas o tipo (fotos / vídeos); conserva la calidad original sin compresión; sincroniza favoritos y álbumes; usa los nombres de álbum para las carpetas de copia; personaliza los directorios de copia, las reglas de subcarpetas y de nombres de archivo; gestiona varios dispositivos de forma independiente; haz copias de Live Photos; migra opcionalmente datos antiguos al cambiar rutas o reglas.

### ⌨️ Navegación tipo escritorio

Diseños de cuadrícula, cascada, carrusel y rotación; miniaturas redimensionables; arrastrar para seleccionar varias fotos; selección por arrastre entre grupos; cuadrícula adaptable; agrupar fotos por día; navegación fluida en bibliotecas grandes.

### 🗓️ Navegación por línea de tiempo

Organiza automáticamente por hora de captura, deduce fechas cuando faltan metadatos, salta rápidamente a fechas y años, y muestra una vista de calendario al pasar el cursor.

### 👀 Vista previa al pasar el cursor y reproducción de vídeo

Pasa el cursor para previsualizar rápidamente fotos y vídeos, reproduce vídeos directamente en la aplicación y pasa el cursor sobre un vídeo para ver su progreso.

### 😀 Reconocimiento facial

Agrupa automáticamente a la misma persona, con opciones para nombrar, fijar, personalizar la portada de cada persona, ocultar personas, buscar por persona, encontrar fotos de grupo, ver el recuento de fotos de cada persona y restablecer la agrupación de personas cuando sea necesario.

### 🔍 Búsqueda de imágenes con IA

Describe contenido en lenguaje natural para encontrar con precisión fotos y vídeos, buscar vídeos, leer texto en imágenes con OCR o buscar por nombre de archivo.

### 🔎 Búsqueda y filtros avanzados

Entrada de búsqueda unificada en la barra superior, filtros combinados en varias páginas: fecha de captura, personas, ciudad, valoración, estado de Live Photo, hora del día, forma de la foto, tamaño de archivo, formato de archivo, dimensiones de la imagen, marca del teléfono y más.

### 🗂️ Categorías inteligentes

La IA reconoce escenas en fotos y vídeos y agrupa momentos similares en unos 90 etiquetas de grupos como animales, comida y bebida y paisajes naturales, con filtrado, ordenación y búsqueda.

### ✨ Organización con agentes

Usa el agente dedicado de gestión de biblioteca fotográfica de la barra lateral para búsquedas profundas y organizar álbumes; puede entender imágenes, encontrar las fotos adecuadas, crear carpetas, consultar información de rutas, listar directorios, copiar o mover archivos y usar OCR y categorías inteligentes.

### 🔗 Compatibilidad con MCP

Conecta Self Photos con agentes de IA generales como ChatGPT Desktop, Claude Desktop, WorkBuddy, Codex Desktop, Cursor, GitHub Copilot y Cline para buscar, entender y organizar tu biblioteca fotográfica mediante MCP.

### 🧹 Limpieza de duplicados

Detecta archivos duplicados entre discos locales y NAS; agrupa por directorio; ordena y selecciona por lotes; conserva solo los archivos de una carpeta; mueve los archivos seleccionados a la papelera con un clic o elimínalos directamente en recursos compartidos SMB tras confirmación.

### 📁 Conservar la estructura de carpetas

Muestra los medios según la estructura de carpetas local, navega en vista plana o de árbol, lista de carpetas en mosaico, recuerda el estado del árbol de carpetas expandido y mueve, copia, elimina y renombra archivos o carpetas directamente.

### 🗂️ Organización completa

Valora con estrellas fotos y vídeos sincronizados con XMP; edita metadatos EXIF, hora de captura y ubicación; páginas dedicadas para vídeos y capturas de pantalla; encuentra y gestiona fotos sin hora de captura o sin ubicación.

### 🗺️ Recuerdos en el mapa

Revisa fotos en un mapa por ubicación, navega por ciudad, consulta una línea de tiempo en el panel del mapa y cambia el tamaño de la barra lateral del mapa; la información de ubicación se queda solo en local.

### 📚 Álbumes temáticos

Reúne fotos de distintas fuentes en álbumes para organizarlas sin mover los archivos originales; los álbumes recuerdan los dispositivos de origen y admiten valoración, filtros y acciones por lotes.

### 🧰 Herramientas productivas

Centro de tareas y cola de tareas, centro de notificaciones, importación y gestión de dispositivos, migración de copias de seguridad, gestión y limpieza de caché, ubicar en carpeta, copiar archivos al portapapeles, arrastrar carpetas a la aplicación para añadir rutas de escaneo, atajos de teclado, comportamiento en bandeja del sistema / barra de menús, actualizaciones automáticas, nuevos temas y guía de primer inicio.

### 🔒 Compromiso con la privacidad

Las fotos permanecen siempre en local y nunca se suben a la nube. Conserva los originales en tu propio almacenamiento y navega por tu biblioteca sin conexión.

### 🖥️ Aplicación de escritorio multiplataforma

Creada con Rust para Windows y macOS, con Linux próximamente; incluye actualizaciones automáticas, compatibilidad con varios idiomas e integración nativa con el sistema.

> 👏 Únete a [Discord](https://discord.gg/VCqXcAz6Js) | Síguenos en [X(Twitter)](https://x.com/wikkefly)

## 1. Escanea discos de PC/Mac/Linux, móviles, WebDAV y fotos de NAS y reúnelos en un solo lugar

Self Photos puede escanear fotos y vídeos de tu ordenador, discos externos y NAS, e indexar recuerdos dispersos en una única biblioteca multimedia local. Navega por fotos de ordenadores, móviles, discos externos y almacenamiento en red en un solo lugar.

- **Crear una biblioteca local unificada**: extrae automáticamente la hora de captura, la ubicación y otra información de los metadatos EXIF y muéstrala en las páginas de línea de tiempo y mapa
- **Escanear discos locales**: añade fotos de carpetas de todo el ordenador
- **Hacer copia del móvil**: haz copia de seguridad de fotos de Android o iPhone en tu ordenador
- **Escanear discos externos**: navega por fotos y vídeos en discos portátiles
- **Escanear medios del NAS**: escanea e indexa fotos y vídeos en NAS directamente mediante SMB, sin copiar antes los archivos al ordenador
- **Conectar almacenamiento WebDAV**: incorpora fotos de almacenamiento compatible con WebDAV a tu biblioteca
- **Reglas de escaneo flexibles**: especifica rutas de escaneo, excluye carpetas y configura reglas de rutas anidadas; establece un umbral de tamaño de archivo para filtrar iconos, imágenes en caché y otros archivos pequeños
- **Supervisión de archivos y escaneo manual**: supervisa en tiempo real los cambios de discos locales (añadidos, eliminados o movidos) y actualiza la biblioteca automáticamente; las fuentes no locales como NAS se pueden actualizar con un clic
- **Detección de Live Photo**: cuando se encuentra una foto y un vídeo con el mismo nombre de archivo en el mismo directorio, se asocian automáticamente como Live Photo

![Screenshot: scan select](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/scan-screenshot.webp?raw=true)

## 2. Haz copias de seguridad de los álbumes móviles en el ordenador

Instala la aplicación móvil de Self Photos y vincúlala con la aplicación de escritorio en la misma red local para hacer copias de seguridad de fotos y vídeos de dispositivos Android e iOS en tu ordenador o en un disco externo.

- **Copia automática**: tras seleccionar álbumes móviles, las fotos y vídeos nuevos se sincronizan automáticamente con tu ordenador
- **Copia por rango de fechas**: haz copia solo de fotos y vídeos de un periodo reciente o elige el rango completo
- **Copia por tipo**: elige de forma predeterminada copiar solo fotos, solo vídeos o ambos
- **Calidad original**: guarda fotos y vídeos originales sin compresión ni pérdida de calidad
- **Gestión independiente de varios dispositivos**: establece carpetas de copia separadas para distintos teléfonos, con reglas para subcarpetas y nombres de archivo generados, como `E:/Backup/iPhone 16 Pro Max/2025/2025-12/2025.12.01_IMG_1234.jpg`
- **Transferencia por red local**: las copias no usan datos móviles; la velocidad depende de tu red local y del rendimiento del disco

![Screenshot: mobile app](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/screenshot-mobile.webp?raw=true)

## 3. Revive recuerdos con la línea de tiempo

Self Photos organiza automáticamente tu biblioteca según la hora real de captura de fotos y vídeos, analizando los metadatos EXIF para extraer horas de captura precisas.

- **Salto rápido de fechas**: salta rápidamente a un año, mes o día concreto mediante la línea de tiempo y la navegación por fechas
- **Navegación fluida en bibliotecas grandes**: experiencia de escritorio optimizada que sigue siendo fluida incluso con millones de fotos
- **Vista previa al pasar el cursor**: pasa el cursor para previsualizar rápidamente fotos y vídeos, lo que agiliza mucho la navegación y el filtrado
- **Reproductor de vídeo integrado**: reproduce vídeos directamente en la aplicación, con formatos compatibles según los códecs del sistema

![Screenshot: timeline](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/timeline.webp?raw=true)

## 4. Reconocimiento facial

Self Photos reconoce inteligentemente rostros en fotos y vídeos, agrupa automáticamente a la misma persona en una persona gestionable y la pone a disposición en la línea de tiempo, carpetas y otras páginas.

- **Agrupación automática de rostros**: reconoce inteligentemente rostros en fotos y vídeos y fusiona automáticamente varios rostros de la misma persona en una sola para mostrarlos juntos
- **Nombrar y fijar personas**: nombra a las personas reconocidas y fíjalas para encontrar rápidamente a las importantes
- **Buscar por persona**: busca fotos y vídeos por persona en cualquier lista de fotos
- **Encontrar fotos de grupo**: selecciona varias personas a la vez para encontrar rápidamente fotos en las que aparezcan todas
- **Ocultar personas que no quieres ver**: oculta cualquier persona con un clic si no quieres que aparezca mientras navegas
- **Portada personalizada**: cambia la foto de portada de cada persona y elige la más representativa

![Screenshot: face recognition](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/face-recognition.webp?raw=true)

## 5. Reconocimiento de imágenes con IA, búsqueda avanzada y categorías inteligentes

Self Photos incluye modelos de IA integrados que entienden el contenido de fotos y vídeos y permiten buscar directamente en tu biblioteca con lenguaje natural.

- **Reconocimiento de contenido con IA**: los modelos de IA reconocen inteligentemente sujetos, escenas y detalles en fotos y vídeos, lo que permite buscar por texto
- **Búsqueda en lenguaje natural**: introduce lenguaje natural para buscar fotos y vídeos coincidentes, sin etiquetado manual
- **Consultas largas precisas**: busca con frases largas sin problema, como «un niño jugando con un globo azul mientras sus padres se besan al fondo», y la IA encontrará con precisión la foto objetivo y la colocará en primer lugar
- **Categorías inteligentes**: los temas comunes se categorizan de forma predeterminada, para que veas los resultados en cuanto los abras
- **Búsqueda avanzada**: describe una escena, encuentra un vídeo, lee texto en imágenes con OCR o busca por nombre de archivo.
- **Encontrar imágenes por descripción**: describe lo que buscas en lenguaje natural
- **Buscar vídeos**: encuentra vídeos en tu biblioteca por contenido
- **Buscar texto en imágenes (OCR)**: localiza fotos que contengan texto
- **Buscar nombres de archivo**: encuentra archivos directamente por nombre
- **Combinar decenas de filtros**: acumula condiciones como fecha de captura, personas y ubicación. Por ejemplo, encuentra un Live Photo con un amigo, tomado de noche en una ciudad concreta el año pasado. Filtra por fecha de captura, personas, ciudad, valoración, estado de Live Photo, hora del día, forma de la foto, tamaño de archivo, formato de archivo, dimensiones de la imagen, marca del teléfono y más.

![Screenshot: advanced search](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-advanced-search.webp?raw=true)

- **Categorías inteligentes**: la IA reconoce escenas en tus fotos y agrupa momentos similares para que puedas volver a los recuerdos que tienes en mente. Las escenas comunes se organizan automáticamente, incluidas comidas juntos, cumpleaños, bodas, acampadas, senderismo, atardeceres, playas, flores, gatos, perros, museos, hot pot, ciclismo, esquí, fuegos artificiales, natación, castillos, ruinas, documentos, mapas, recibos, entradas, tartas, fruta, postres, barbacoa, pan, lagos, bosques, ríos, nieve, cascadas, árboles, hojas, caballos, conejos, pájaros y océano.

![Screenshot: smart categories](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-smart-catalog.webp?raw=true)

## 6. Un agente que organiza tu biblioteca fotográfica

Dile a tu agente de IA cómo quieres organizar tus fotos. Puede entender imágenes, encontrar las fotos adecuadas y crear carpetas o álbumes para encargarse del trabajo desde la búsqueda hasta el archivo.

- **Leer y entender imágenes**: los agentes de IA pueden entender el contenido de tus fotos
- **Encontrar fotos**: pide las fotos que tienes en mente y deja que el agente las encuentre
- **Crear carpetas**: deja que el agente organice fotos en carpetas
- **Crear álbumes**: deja que el agente recopile fotos en álbumes

![Screenshot: agent organizing a photo library](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-agent-case.webp?raw=true)

## 7. Conecta tu biblioteca con los agentes de IA que usas

Mediante MCP, los agentes de IA generales compatibles pueden usar Self Photos como capa multimedia compartida para buscar, entender y organizar fotos en sus propios flujos de trabajo.

Funciona con clientes como Claude, Codex Desktop, WorkBuddy, OpenClaw, Hermes, Cursor, GitHub Copilot y Cline.

Consulta la [guía de conexión MCP](https://selfphotos.com/en/third-party-app-mcp-access) para ver los pasos de configuración de la aplicación de escritorio.

![Screenshot: connect to Self Photos via MCP](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/connect-to-selfphotos-via-mcp.webp?raw=true)

## 8. Detección de duplicados y limpieza con un clic

- **Detección de duplicados**: identifica inteligentemente fotos y vídeos duplicados, incluidos los duplicados entre discos locales y NAS
- **Agrupar por directorio**: agrupa automáticamente los duplicados por el nombre del directorio en el que están, para revisarlos y limpiarlos directorio a directorio; esto coincide con los patrones reales de duplicados, donde a menudo aparecen archivos duplicados en dos directorios similares
- **Selección manual o automática**: en cada grupo de duplicados, elige manualmente qué fotos eliminar, u ordena por nombre de archivo, ruta, tamaño o número de duplicados y elige conservar la primera, la última o los archivos del directorio actual
- **Limpieza con un clic**: tras la selección por lotes, mueve las fotos seleccionadas a la papelera. En archivos en SMB, donde no hay papelera, la aplicación preguntará antes de eliminarlos permanentemente para que no pierdas la oportunidad de recuperarlos.

![Screenshot: duplicate detection](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/duplicate.webp?raw=true)

## 9. Explora y gestiona mediante la estructura de carpetas local

Servicios como Google Photos e Immich restan importancia a la estructura de carpetas. Como gestor de fotos local, Self Photos respeta la estructura de carpetas que ya tienes, porque puede contener tu historial de organización, como la agrupación en carpetas y el nombre de archivos. Cuando Self Photos escanea tus fotos, mantiene intactas la estructura de carpetas y los nombres de archivo.

- **Explorar por carpeta en las fuentes de datos**: la página de fuentes de datos muestra los archivos en jerarquía de carpetas de forma predeterminada, presentando claramente dónde están
- **Vista plana o de árbol**: explora tus carpetas en vista plana o de árbol, al estilo de aplicaciones fotográficas clásicas como Picasa
- **Gestionar como el Explorador de archivos o Finder**: explora y organiza fotos igual que en el Explorador de Windows o el Finder de Mac, y mueve, copia, elimina y renombra archivos directamente en la aplicación, sin cambiar al Explorador o Finder
- **Los agentes entienden la jerarquía de carpetas**: el agente de gestión fotográfica usa la jerarquía de carpetas como contexto para reconocer mejor las fotos y ayudarte a organizarlas

![Screenshot: folder view](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/selfphotos-folder-view.webp?raw=true)

## 10. Revive recuerdos en un mapa

Si tus fotos incluyen información de ubicación, Self Photos puede mostrarlas en un mapa.

- **Revisar fotos por lugar**: encuentra rápidamente en el mapa fotos y vídeos tomados en un lugar
- **Privacidad primero**: Self Photos es local-first y prioriza la privacidad. Tus recursos fotográficos permanecen siempre en local y nunca se suben a la nube, incluidos los metadatos.

![Screenshot: map](https://github.com/SelfPhotos/SelfPhotos/blob/main/assets/map-screenshot.webp?raw=true)

## 11. Nuestro firme compromiso con la privacidad

- **Privacidad primero**: Self Photos es local-first y prioriza la privacidad. Tus recursos fotográficos permanecen siempre en local y nunca se suben a la nube, incluidos los metadatos.
- **Conserva los originales en tu almacenamiento**: elige un ordenador, disco duro o NAS. Puedes reunir y navegar por fotos locales sin subir los originales.
- **Navega por tu biblioteca sin conexión**: las fotos almacenadas en tu ordenador se pueden navegar y organizar cuando no tienes conexión.
- **Garantía de seguridad**: nunca modificamos ni eliminamos tus fotos a menos que elijas hacerlo al organizar en la aplicación. De forma predeterminada, las eliminaciones solo mueven archivos a la papelera, dándote la oportunidad de recuperarte de errores.

# ⬇️ Descargar

- GitHub (solo escritorio): [https://github.com/SelfPhotos/SelfPhotos/releases/latest](https://github.com/SelfPhotos/SelfPhotos/releases/latest)
- Sitio web oficial (aplicación de escritorio y Android/iOS): [https://selfphotos.com/download](https://selfphotos.com/download)
