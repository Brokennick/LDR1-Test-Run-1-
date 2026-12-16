# LDR1 — Cronología de cambios

Versión actual: 2.1.17. Los intervalos designan ciclos funcionales, no una publicación única. No se han establecido las fechas de despliegue. Los hitos antiguos retoman el análisis funcional anterior, algunos de cuyos elementos siguen basándose en los títulos de los prototipos.

## v2.1.17 — Selectores de fuentes
- Listas superpuestas compactas con búsqueda y vista previa.

## v2.1.16 — Biblioteca tipográfica
- Treinta fuentes WOFF2 locales con búsqueda, vista previa, cursiva y espaciado.

## v2.1.15 — Guías magnéticas
- Los textos equivalentes de ambos trenes se alinean por su línea base y se conectan con una guía cian.

## v2.1.14 — Estilos de carteles
- Texto Premium más nítido, fuentes locales, estilos por elemento y guías magnéticas.

## v2.1.13 — Plantillas compartidas
- Biblioteca R4/R5 con revisiones, fondos privados y plantilla Premium original protegida.

## v2.1.12 — Plantillas de carteles
- El menú de generación amplía la vista previa y guarda la visibilidad y los textos personalizados de cada plantilla Premium.

## v2.1.11 — Carteles del tren
- Elige un fondo Premium y edita los textos. El PNG mantiene sus dimensiones originales.

## v2.1.10 — Calendario
- Un símbolo por jugador y día permite consultar todas las declaraciones.

## v2.1.9 — Ausencias
- Miembros, rotación R4 y Desert Storm muestran ausencias actuales y próximas. Los avisos diarios de trenes no cambian asignaciones.
- Cartel Premium actualizado, visor directo y tablas adaptables. El acceso de miembros requiere activación en el servidor.

## v2.1.8 — Rendimiento VS
- Las etiquetas y el gráfico indican los días afectados. Se agrupan los iconos repetidos y se mejora el botón de fuentes.

## v2.1.7 — Historial de VS
- Se indican las ausencias completas y la actividad reducida por semana sin modificar las puntuaciones.

## v2.1.6 — Renovación y optimización del OCR — VS y donaciones
- Importación múltiple móvil: copia binaria inmediata, decodificación alternativa y archivado compatible con HTTP local. Diagnósticos ocultos por defecto. Sin cambios SQL.
- Reconocimiento de rangos y puntuaciones, memoria OCR, validación contextual, diagnósticos JSON, caché y percentil exacto, paralelización adaptativa con modo secuencial en móviles. Coronas limitadas a rangos VIP. Sin cambios SQL.
- Lecturas independientes en paralelo en dispositivos compatibles, sin trabajadores adicionales. Modo secuencial en móviles o con recursos limitados, o mediante ?ocr=sequential. Diagnóstico de concurrencia añadido; reglas de reconocimiento y SQL sin cambios.
- Cálculo exacto del percentil sobre una copia de las luminancias, sin alterar el orden de los píxeles. Caché, reconocimiento, validación y SQL sin cambios.
- Confirmación adicional de donaciones mediante lecturas coincidentes, número de cifras y límites fiables; confirmación de rangos entre referencias de una misma captura. Se distinguen los puestos finales no observados de los errores. Sin cambios en reconocimiento, rendimiento ni SQL.
- Confirmación adicional de puntuaciones con tres lecturas coincidentes, dos con confianza positiva suficiente, número de cifras corroborado, rango e identidad fiables y límites coherentes. Se mantienen los avisos restantes. Sin cambios en reconocimiento, rendimiento ni SQL.
- Exportación JSON local de filas OCR, evidencias, alternativas, avisos, correcciones manuales y rendimiento. Reconocimiento sin cambios. Sin cambios SQL.
- Informe local de tiempos por etapa, llamadas a Tesseract y cargas paralelas, con copia y exportación JSON. Reconocimiento y validación sin cambios. Sin cambios SQL.
- Límites de puntuación comunes para recuperación y validación, confirmación de rangos mediante filas vecinas fiables y lecturas corroboradas. Las ambigüedades creíbles activan una relectura selectiva; las lecturas rechazadas se conservan en el diagnóstico. Diagnóstico de rangos en VS. Sin cambios SQL.
- Evaluación común de evidencias para rangos, identidades y puntuaciones de VS y donaciones. Las puntuaciones corroboradas pueden preseleccionarse dentro de límites fiables; las alternativas incompatibles siguen en los diagnósticos. Se conservan las correspondencias guardadas. Sin cambios SQL.
- Las asociaciones guardadas se reutilizan sin umbral de similitud, después de los nombres exactos y los alias. Se bloquean los destinos ausentes y las coincidencias ambiguas. Sin cambios SQL.
- Las coincidencias exactas tienen prioridad; las dudosas requieren revisión y los duplicados no se reasignan arbitrariamente. Se añade el diagnóstico de identidad. Sin cambios SQL.
- Consolidación OCR simplificada: aislar puntuaciones dudosas, reutilizar lecturas coincidentes y comprobar identidades duplicadas. Sin cambios SQL.
- Los diagnósticos de puntuación están disponibles para Donaciones y VS. Tras la consolidación se puede activar una nueva lectura selectiva; las correcciones requieren revisión manual. Sin cambios SQL.
- Las puntuaciones incoherentes entre dos puestos vecinos fiables activan una nueva lectura. Las correcciones requieren lecturas coincidentes y revisión manual. Sin cambios SQL.
- La reconstrucción de rangos también utiliza lecturas brutas y secuencias corroboradas. Los conflictos entre observaciones se resuelven con ayuda de puntuaciones vecinas fiables. Se conservan las alternativas y los huecos. Sin cambios SQL.
- Se conservan los rangos observados sin renumerarlos por puntuación. Las secuencias suficientemente corroboradas permiten corregir errores aislados y conservar huecos. Las puntuaciones ambiguas requieren revisión. Sin cambios SQL.

## v2.1.1 — Regreso a la navegación normal
- El modo de página independiente está disponible en Administración > Solución de problemas, solo para administradores. Un botón de retorno restablece la navegación persistente en el módulo actual, incluso en sesiones ya independientes. Sin cambios SQL ni de lógica de negocio.

## v2.1.0 — Identidades permanentes, navegación persistente y base CSS
- Los trenes, la rotación R4/R5 y las asignaciones oficiales de Desert Storm usan ID de miembros, conservando los nombres históricos. El menú y la barra permanecen al cambiar de módulo; las páginas independientes siguen disponibles. Se armonizan los estilos comunes. Se requieren las migraciones 19–22 y la de DS; queda pendiente la validación en producción.
- Las asignaciones oficiales de DS se pueden vincular a los ID de miembros mediante el guardado existente tras comprobar la revisión y los nombres registrados. La navegación carga los módulos anteriores en un marco aislado del mismo origen; el menú y la barra permanecen visibles y se puede volver a la página independiente.
- Los sorteos, exclusiones, estadísticas e historiales de trenes y la rotación R4/R5 utilizan los ID de miembros. Se conservan los alias históricos y las selecciones manuales mantienen su prioridad en la generación normal.

## v2.0.9 — Gestión de ausencias
- Los miembros declaran, modifican y cancelan ausencias o actividad reducida sin aprobación. R4/R5 también pueden actuar en nombre de un miembro y consultar un calendario semanal o mensual con búsqueda e historial. Fechas inclusivas en hora del servidor, aviso de solapamiento, registro del autor y último editor, cancelaciones conservadas y acceso seguro. Requiere la migración 18. Sin cambios automáticos en trenes, DS u objetivos.

## v2.0.8 — Idioma coreano
- Se añade el coreano como undécimo idioma en las interfaces públicas, de miembros y de administración, las exportaciones de imágenes, los ajustes y pruebas locales de notificaciones y ambos historiales de cambios. Se mantienen los diez idiomas anteriores y la escritura RTL del árabe. Queda por verificar el envío de notificaciones push en coreano desde el servidor.

## v2.0.7 — Perfil y rendimiento de miembros
- Mi rendimiento ya no carga ni muestra el historial de trenes, disponible en Mis trenes y en Administración. Mi perfil personal agrupa las solicitudes de cambio de alias y cumpleaños en una sección sujeta a aprobación R4/R5, separada de la seguridad de la cuenta. Los formularios, las aprobaciones y los permisos no cambian.
- Administración de miembros: columna Última actividad personalizable, ordenable y filtrable por fecha, con indicador de presencia y actualización automática. Se guarda una sola fecha por cuenta, actualizada como máximo cada dos minutos durante el uso real; sin historial de actividad. Requiere la migración 17.

## v2.0.6 — Categorías de potencia T1
- Mi T1 muestra cinco categorías motivadoras, una distribución colectiva anónima sin clasificación individual, la categoría propia y la participación. Solo se cuentan las potencias de miembros activos actualizadas hace menos de 21 días. Configuración (R4/R5): cuatro umbrales en millones, inicialmente 10 / 20 / 35 / 50 M, editables sin cupos, con validación, historial y protección contra cambios simultáneos. El progreso personal de 30 días usa la última medición disponible en esa fecha, si existe. Migración 16: acceso mediante funciones protegidas; las potencias individuales de otros miembros siguen siendo privadas. DS sigue usando la potencia real.

## v2.0.5 — Potencia T1 y preasignación DS
- Cada miembro registra su potencia T1; los R4/R5 autorizados gestionan las potencias de todos los miembros activos. Historial con fechas y aviso a partir de 21 días. Preasignación de Desert Storm por rango según la estrategia V1, vista previa editable de P1/P2 sin bloqueos ni reutilización automática del plan anterior, contadores de ocupación y confirmación antes de guardar. Filtros T1 por estado, contadores y orden por alias, potencia o fecha. La entrada de T1 utiliza el formato 31.86 con el sufijo M visible y un ejemplo claro. El campo compacto integra la M a la derecha del valor.
- Reloj con cambio entre hora del servidor y hora local, con preferencia guardada en el navegador; los horarios de alertas y eventos siguen el modo ST/LT, con conversión según la fecha e indicación del cambio de día. Las fechas del calendario, los datos guardados y la programación de notificaciones conservan la hora del servidor. La barra superior se reorganiza sin solaparse y la composición de DS se adapta al ancho disponible sin desplazamiento horizontal.
- La cabecera móvil mantiene el menú y el reloj en la misma fila; los controles de Desert Storm están centrados y alineados. El área de miembros ofrece Mi rendimiento (Jugador, Alianza, Historial VS, Historial de donaciones), Mis trenes (historial personal y asignaciones futuras marcadas como modificables y excluidas de los totales) y las Notas de versión trasladadas desde Administración.
- Limitación conocida: la barra superior aún puede ocupar tres filas en algunos anchos intermedios; la consolidación CSS queda para una versión posterior.
- El perfil personal se traslada al área de miembros; se elimina la sección de configuración vacía.

## v2.0.4 — Gestión unificada de miembros y cuentas
- Las cuentas se gestionan desde la ficha del miembro, con último acceso y alias de acceso/OCR. El ascenso a R4/R5 sigue siendo explícito; el descenso conserva la cuenta si no hay restricciones manuales. Los administradores independientes pueden vincularse manualmente.
- Lista de miembros compacta con columnas personalizables guardadas por dispositivo y ficha lateral de tres pestañas (información, cuenta web y trenes). Se conservan filtros y ordenación; los permisos no cambian.
- Lista de miembros más compacta en PC y móvil, desplazamiento natural, filtros por estado de cuenta y ordenación móvil. Los rangos desconocidos se señalan sin cambiar datos ni permisos.

## v2.0.3 — Diseño adaptable e inicio de sesión
- Los historiales de rendimiento y las clasificaciones de miembros se adaptan a pantallas estrechas; se ajustan la rotación R4 y los formularios de acceso. Los mensajes distinguen credenciales incorrectas, límites de intentos y errores técnicos sin revelar si existe una cuenta.

## v2.0.2 — Último inicio de sesión de las cuentas
- Los administradores pueden consultar y ordenar el último inicio de sesión correcto de las cuentas de miembros y administradores. Se distinguen las cuentas sin crear, sin sesiones previas y los datos no disponibles; los colores indican la antigüedad.

## v2.0.1 — Solicitudes de cambio prioritarias
- Las solicitudes de alias y cumpleaños aparecen al principio de la gestión de miembros; el panel se abre automáticamente si hay solicitudes pendientes. En el área de miembros, el seguimiento de VS y donaciones pasa a llamarse Historial VS e Historial de donaciones. En administración, las secciones pasan a llamarse Gestión de la planificación, Gestión de miembros y Cuentas del sitio web.

## v2.0.0 — Portal comunitario unificado
- Navegación común para visitantes, miembros y administradores según sus permisos; perfil personal, rendimiento propio seleccionado inicialmente, fechas día/mes y aprobación de cumpleaños por otro R4/R5. Contraseña temporal configurable en el servidor.

## v1.59.0 — Análisis del rendimiento
- Semanas de referencia más claras, formato numérico uniforme y registro de correcciones de objetivos.
- Compara el rendimiento de jugadores y alianza, sigue objetivos con fecha y consulta los justificantes en el archivo OCR. La tabla de la alianza es más compacta y se incluye el serbio en alfabeto latino.

## v1.58.7 — Archivos de importación OCR
- Las capturas se suben durante el escaneo y se vinculan al confirmar. Los seguimientos de Donaciones y VS permiten descargar las fuentes de la semana.

## v1.58.6 — Rendimiento del jugador
- La vista de rendimiento reúne el perfil del miembro, sus clasificaciones de Donaciones y VS y el historial de trenes.
- Las capturas originales de OCR se archivan de forma privada y se consultan desde Rendimiento.

## v1.58.5 — Leyenda del tren
- Una marca verde identifica la generación normal y las tres líneas de la leyenda quedan alineadas.

## v1.58.4 — Generación del tren
- Un borde rojo y un signo de exclamación destacan la regeneración completa del plan del tren.

## v1.58.3 — Aplazamiento de la rotación R4
- Una asignación manual a un miembro de rango R1 a R3 aplaza el turno R4. La leyenda explica qué conserva o sustituye cada botón.
- La lista de miembros muestra los filtros activos y el número de resultados.

## v1.58.2 — Asignaciones manuales del tren
- La generación normal conserva las asignaciones manuales del tren. «Regenerar todo» sustituye las asignaciones manuales ordinarias tras una confirmación.

## v1.58.1 — Acceso a la administración
- Se corrigió un bucle de redirección al abrir la administración en Netlify.

## v1.58.0 — Consolidación y mantenimiento a largo plazo
- Esta versión reúne la rotación R4 y el sorteo optimizado del tren, el uso compartido seguro de Desert Storm y los controles de publicación. Turnstile sigue desactivado.

## v1.57.64 — Seguridad antes de la publicación
- El uso compartido de Desert Storm utiliza funciones protegidas y conserva los enlaces válidos. El inicio de sesión puede usar Turnstile al configurar Supabase Auth.

## v1.57.63 — Reglas del tren y controles de publicación
- El sorteo cubre el mayor número posible de plazas válidas. Los cumpleaños aplazan el turno de la rotación R4 y los del 29 de febrero se celebran el 28 en años no bisiestos.

## v1.57.62 — Últimas correcciones técnicas
- Se corrigió el reloj de administración, se añadieron los textos faltantes y se reforzaron las comprobaciones de publicación.
- Si no se pueden cargar las clasificaciones, la planificación vuelve a la última semana cargada. Los sorteos usan solo las clasificaciones de la semana anterior.

## v1.57.61 — Consolidación técnica
- Cálculo compartido de la fecha en el módulo de trenes, documentación, comprobaciones y empaquetado de producción verificado.

## v1.57.60 — Imagen Premium del tren
- El fondo Premium tiene una carpeta propia para facilitar la incorporación de otros estilos de anuncio.

## v1.57.59 — Organización de las hojas de estilo
- Las hojas de estilo se agrupan en /styles/. Se retiraron las imágenes sin uso y la página independiente de demostración del tren.

## v1.57.58 — Acceso a la administración desde el sitio público
- Un candado junto al botón Tema abre la administración con la sesión y los permisos existentes.
- Scripts agrupados por módulo. Netlify sigue redirigiendo las antiguas rutas de administración.

## v1.57.57 — Rutas de administración
- Las páginas de administración se agrupan bajo /admin/. Las direcciones anteriores redirigen a las páginas correspondientes.

## v1.57.56 — Traducciones históricas y promedios de trenes
- Se corrigieron las traducciones de las entradas antiguas. El orden manual usa los recuentos hasta el domingo y una antigüedad mínima de una semana.

## v1.57.55 — Títulos de las notas de versión
- Se corrigió el título del historial por funciones en checo y árabe.

## v1.57.54 — Orden de los selectores manuales de trenes
- En ambos trenes, los menús de Conductor y VIP ordenan por los promedios semanales de cada rol y después por apodo. Los miembros sin fecha de ingreso válida aparecen después de aquellos con promedios calculables. Se conservan ambos contadores y la asignación automática.

## v1.57.53 — Notas de versión multilingües
- Ambos historiales completos siguen el idioma elegido, con lectura de derecha a izquierda en árabe y un respaldo en francés si falta una traducción.

## v1.57.48 → v1.57.52 — Ampliación de las notas de versión
- Ampliación del historial a los archivos antiguos y posterior organización por funcionalidad.
- Cronología consolidada abierta por defecto; vista por funcionalidad disponible en segundo lugar.
- Corrección de solapamientos: cada versión pertenece a un único bloque cronológico.
- Títulos simplificados: solo se muestra la última versión del ciclo, con el intervalo detallado al desplegarlo.

## v1.57.45 → v1.57.47 — Configuración y ergonomía de los trenes
- Agrupación de la rotación R4 y la equidad en un bloque plegable, cerrado por defecto.
- Guardado automático de valores válidos; eliminación de los botones Guardar.
- Dos columnas en PC, una en móvil; estado guardado localmente.
- Alineación de campos, títulos y gráficos; media general en el resumen común.

## v1.57.44 — Introducción de las notas de versión
- Creación de la página Configuración > Notas de versión e integración del registro de cambios en el sitio.

## v1.57.41 → v1.57.43 — Protección y consulta de trenes
- Bloqueo de las semanas S-2 y anteriores; semana anterior, actual y futuras editables. El plazo inicial J+14 (día +14) se sustituye por esta regla semanal.
- Candados y desactivación de las modificaciones y generaciones afectadas; protección SQL opcional distribuida por separado.
- Asignación semanal y vista mensual plegables de forma independiente, con memorización local.

## v1.57.37 → v1.57.40 — Equidad y selección de beneficiarios
- Cumpleaños excluidos de los contadores y restricciones habituales; corrección de conflictos y avisos.
- Sorteo R2/R3 del fin de semana: 75 % de azar y 25 % de equidad por defecto, según el déficit de trenes por mes de antigüedad; ponderación configurable.
- Contadores separados de Conductor y VIP, orden contextual por rol dentro de grupos de prioridad y después alfabético.

## v1.57.31 → v1.57.36 — Historial y estadísticas de trenes
- Origen individual de las asignaciones (manual, automático o desconocido), registrado en slot_origins.
- Antiguos miembros excluidos del selector manual; miembros inactivos aún disponibles manualmente.
- Contadores limitados al final de la semana actual, sin semanas futuras.
- Estadísticas plegables por mes de ingreso y antigüedad, filtros de estado y rol; inicialización más fiable.
- Traducción de las estadísticas y del selector de temas a los nueve idiomas.

## v1.57.28 → v1.57.30 — Ergonomía de la gestión de miembros
- Detalles en móvil, contadores de Conductor, VIP y total.
- Indicador de guardado junto al alias y búsqueda simplificada.

## v1.57.23 → v1.57.27 — Cartel Premium
- Introducción del estilo ilustrado Premium, del selector de estilo y de la página de demostración.
- Fondo ilustrado único en formato vertical 1024 × 1536; optimización del calendario y de los textos.
- Ajuste de la ventana de generación y de las menciones de cumpleaños junto al día correspondiente.

## v1.57.21 → v1.57.22 — Anuncio de los dos trenes diarios
- Calendario de tres columnas: día, tren 1 y tren 2; Conductor y VIP apilados.
- Colores por día: rosa lunes/martes, cian miércoles, rojo jueves/viernes, amarillo sábado/domingo.

## v1.57.12 → v1.57.20 — Mejora de la fiabilidad del OCR de clasificaciones
- Reconstrucción de bloques de donaciones, consolidación de observaciones, control de conflictos de rango y recuperación de rangos inciertos.
- Ajustes de lectura de puntuaciones y diagnósticos; detalle de v1.57.19 no aislado.

## v1.57.7 → v1.57.11 — Seguimiento de clasificaciones
- Mediana, objetivos y resaltado de resultados; presentación del historial.

## v1.57.0 → v1.57.6 — Memoria y diagnóstico OCR
- Memoria de reconocimiento, lectura de puntuaciones agrupadas, diagnóstico y cotejo de puntuaciones.

## v1.56 → v1.56.11 — Seguimiento de VS/Donaciones y OCR
- Páginas de seguimiento separadas, selección manual, mejoras de reconocimiento de alias y capturas.
- Listas de combate de Desert Storm y códigos de posición.

## v1.55 → v1.55.7 — Mapa de Desert Storm
- Asignación rápida, códigos de posición, leyenda, zoom y nomenclatura; gestión del cambio de nombre de miembros en una variante.

## v1.51 → v1.54 — Historial y ergonomía
- Historial de actividad, restauración, presentación de diferencias, anulación de eliminación y adaptación de la interfaz de miembros.

## v1.49 → v1.50 — Navegación
- Menú móvil y navegación común; primera base numerada disponible.

## Tactical V24 → V48 — Trenes, navegación y OCR
- Anuncios multilingües, guardado automático, cumpleaños, doble tren, avisos, importación OCR y revisión de clasificaciones.

## Tactical V2 → V22 — Mapa táctico
- Evolución de la leyenda, notas, composición y exportaciones.

## Prototipos del 2–4 de diciembre de 2026
- Gestión de miembros y trenes, notificaciones, administración, temas y Desert Storm público y después oficial.
