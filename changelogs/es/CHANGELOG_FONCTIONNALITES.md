# LDR1 — Historial funcional

Versión actual: 2.1.17. Los intervalos agrupan los cambios identificados; no garantizan una atribución exhaustiva a cada subversión. Los prototipos con nombre se describen a partir de sus títulos y contexto; los hitos numerados se basan en los símbolos añadidos al código y las notas existentes. Ninguna prueba PROD ni fecha de despliegue confirmada.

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

## Portal comunitario unificado
- v2.0.9 : Los miembros declaran, modifican y cancelan ausencias o actividad reducida sin aprobación. R4/R5 también pueden actuar en nombre de un miembro y consultar un calendario semanal o mensual con búsqueda e historial. Fechas inclusivas en hora del servidor, aviso de solapamiento, registro del autor y último editor, cancelaciones conservadas y acceso seguro. Requiere la migración 18. Sin cambios automáticos en trenes, DS u objetivos.
- v2.0.8 : Se añade el coreano como undécimo idioma en las interfaces públicas, de miembros y de administración, las exportaciones de imágenes, los ajustes y pruebas locales de notificaciones y ambos historiales de cambios. Se mantienen los diez idiomas anteriores y la escritura RTL del árabe. Queda por verificar el envío de notificaciones push en coreano desde el servidor.
- v2.0.7 : Mi rendimiento ya no carga ni muestra el historial de trenes, disponible en Mis trenes y en Administración. Mi perfil personal agrupa las solicitudes de cambio de alias y cumpleaños en una sección sujeta a aprobación R4/R5, separada de la seguridad de la cuenta. Los formularios, las aprobaciones y los permisos no cambian. Administración de miembros: columna Última actividad personalizable, ordenable y filtrable por fecha, con indicador de presencia y actualización automática. Se guarda una sola fecha por cuenta, actualizada como máximo cada dos minutos durante el uso real; sin historial de actividad. Requiere la migración 17.
- v2.0.6 : Mi T1 muestra cinco categorías motivadoras, una distribución colectiva anónima sin clasificación individual, la categoría propia y la participación. Solo se cuentan las potencias de miembros activos actualizadas hace menos de 21 días. Configuración (R4/R5): cuatro umbrales en millones, inicialmente 10 / 20 / 35 / 50 M, editables sin cupos, con validación, historial y protección contra cambios simultáneos. El progreso personal de 30 días usa la última medición disponible en esa fecha, si existe. Migración 16: acceso mediante funciones protegidas; las potencias individuales de otros miembros siguen siendo privadas. DS sigue usando la potencia real.
- v2.0.5 : Cada miembro registra su potencia T1; los R4/R5 autorizados gestionan las potencias de todos los miembros activos. Historial con fechas y aviso a partir de 21 días. Preasignación de Desert Storm por rango según la estrategia V1, vista previa editable de P1/P2 sin bloqueos ni reutilización automática del plan anterior, contadores de ocupación y confirmación antes de guardar. Filtros T1 por estado, contadores y orden por alias, potencia o fecha. Reloj con cambio entre hora del servidor y hora local, con preferencia guardada en el navegador; los horarios de alertas y eventos siguen el modo ST/LT, con conversión según la fecha e indicación del cambio de día. Las fechas del calendario, los datos guardados y la programación de notificaciones conservan la hora del servidor. La barra superior se reorganiza sin solaparse y la composición de DS se adapta al ancho disponible sin desplazamiento horizontal. La entrada de T1 utiliza el formato 31.86 con el sufijo M visible y un ejemplo claro. El campo compacto integra la M a la derecha del valor. La cabecera móvil mantiene el menú y el reloj en la misma fila; los controles de Desert Storm están centrados y alineados. El área de miembros ofrece Mi rendimiento (Jugador, Alianza, Historial VS, Historial de donaciones), Mis trenes (historial personal y asignaciones futuras marcadas como modificables y excluidas de los totales) y las Notas de versión trasladadas desde Administración. Limitación conocida: la barra superior aún puede ocupar tres filas en algunos anchos intermedios; la consolidación CSS queda para una versión posterior. El perfil personal se traslada al área de miembros; se elimina la sección de configuración vacía.
- v2.0.4 : Las cuentas se gestionan desde la ficha del miembro, con último acceso y alias de acceso/OCR. El ascenso a R4/R5 sigue siendo explícito; el descenso conserva la cuenta si no hay restricciones manuales. Los administradores independientes pueden vincularse manualmente. Lista de miembros compacta con columnas personalizables guardadas por dispositivo y ficha lateral de tres pestañas (información, cuenta web y trenes). Se conservan filtros y ordenación; los permisos no cambian. Lista de miembros más compacta en PC y móvil, desplazamiento natural, filtros por estado de cuenta y ordenación móvil. Los rangos desconocidos se señalan sin cambiar datos ni permisos.
- v2.0.3 : Los historiales de rendimiento y las clasificaciones de miembros se adaptan a pantallas estrechas; se ajustan la rotación R4 y los formularios de acceso. Los mensajes distinguen credenciales incorrectas, límites de intentos y errores técnicos sin revelar si existe una cuenta.
- v2.0.2 : Los administradores pueden consultar y ordenar el último inicio de sesión correcto de las cuentas de miembros y administradores. Se distinguen las cuentas sin crear, sin sesiones previas y los datos no disponibles; los colores indican la antigüedad.
- v2.0.1 : Las solicitudes de alias y cumpleaños aparecen al principio de la gestión de miembros; el panel se abre automáticamente si hay solicitudes pendientes. En el área de miembros, el seguimiento de VS y donaciones pasa a llamarse Historial VS e Historial de donaciones. En administración, las secciones pasan a llamarse Gestión de la planificación, Gestión de miembros y Cuentas del sitio web.
- v2.0.0 : Navegación común para visitantes, miembros y administradores según sus permisos; perfil personal, rendimiento propio seleccionado inicialmente, fechas día/mes y aprobación de cumpleaños por otro R4/R5. Contraseña temporal configurable en el servidor.

## v1.59.0
- Semanas de referencia más claras, formato numérico uniforme y registro de correcciones de objetivos.

## Rutas de administración
- v1.58.1 : Se corrigió un bucle de redirección al abrir la administración en Netlify.
- v1.57.57 : Las páginas de administración se agrupan bajo /admin/. Las direcciones anteriores redirigen a las páginas correspondientes.

## Traducciones históricas y promedios de trenes
- v1.57.56 : Se corrigieron las traducciones de las entradas antiguas. El orden manual usa los recuentos hasta el domingo y una antigüedad mínima de una semana.

## Títulos de las notas de versión
- v1.57.55 : Se corrigió el título del historial por funciones en checo y árabe.

## Orden de los selectores manuales de trenes
- v1.57.54 : En ambos trenes, los menús de Conductor y VIP ordenan por los promedios semanales de cada rol y después por apodo. Los miembros sin fecha de ingreso válida aparecen después de aquellos con promedios calculables. Se conservan ambos contadores y la asignación automática.

## Notas de versión multilingües
- v1.57.53 : Ambos historiales completos siguen el idioma elegido, con lectura de derecha a izquierda en árabe y un respaldo en francés si falta una traducción.

## Gestión de trenes
- Prototipos del 2–3 de diciembre: gestión de miembros y trenes, vista mensual, selección manual, exclusión de R4 y de las dos semanas anteriores; corrección de la rotación R4.
- Tactical V24–26: anuncio en idioma seleccionable, guardado automático de la planificación, menciones de cumpleaños.
- Tactical V30–36: dos trenes por día, gestión de conflictos de cumpleaños, semana de clasificación y avisos de sorteo.
- v1.56.4: selector manual específico.
- v1.57.21–27: anuncio de tres columnas, colores por día, estilo Premium y posicionamiento de cumpleaños.
- v1.57.31–40: origen por plaza, contadores históricos, estadísticas por antigüedad, cumpleaños fuera del cálculo, equidad del 25 %, contadores separados y orden contextual.
- v1.57.41–47: bloqueo inicial J+14 sustituido por S-2, bloques plegables, parámetros automáticos y alineaciones.
- v1.58.5 : Una marca verde identifica la generación normal y las tres líneas de la leyenda quedan alineadas.
- v1.58.4 : Un borde rojo y un signo de exclamación destacan la regeneración completa del plan del tren.
- v1.58.3 : Una asignación manual a un miembro de rango R1 a R3 aplaza el turno R4. La leyenda explica qué conserva o sustituye cada botón.
- v1.58.2 : La generación normal conserva las asignaciones manuales del tren. «Regenerar todo» sustituye las asignaciones manuales ordinarias tras una confirmación.
- v1.57.63 : El sorteo cubre el mayor número posible de plazas válidas. Los cumpleaños aplazan el turno de la rotación R4 y los del 29 de febrero se celebran el 28 en años no bisiestos.

## Gestión de miembros
- v1.58.6 : La vista de rendimiento reúne el perfil del miembro, sus clasificaciones de Donaciones y VS y el historial de trenes.
- v1.58.3 : La lista de miembros muestra los filtros activos y el número de resultados.
- Prototipos del 2 de diciembre: filtros, formulario de alta separado, confirmación de eliminación y migración de miembros/trenes.
- Tactical V48: cola de guardado de cambios de miembros.
- v1.53.2–3: anulación de eliminación y adaptación de la disposición.
- v1.55.7 (variante): gestión del cambio de nombre.
- v1.57.28–30: detalles móviles, contadores por rol, indicador de guardado y búsqueda simplificada.

## Clasificaciones y OCR
- v1.59.0 : Compara el rendimiento de jugadores y alianza, sigue objetivos con fecha y consulta los justificantes en el archivo OCR. La tabla de la alianza es más compacta y se incluye el serbio en alfabeto latino.
- v1.58.7 : Las capturas se suben durante el escaneo y se vinculan al confirmar. Los seguimientos de Donaciones y VS permiten descargar las fuentes de la semana.
- v1.58.6 : Las capturas originales de OCR se archivan de forma privada y se consultan desde Rendimiento.
- Tactical V39–41: importación de capturas, reconocimiento de filas, revisión de rangos y puntuaciones, detección de incertidumbres.
- Tactical V44–46: consolidación por rango, borrado de clasificaciones y control de incoherencias.
- v1.56: páginas separadas de VS y Donaciones y seguimiento histórico.
- v1.56.7–11: detección de capturas personales, cotejo de alias e informe de lectura.
- v1.57.0–4: memoria OCR, lectura de puntuaciones agrupadas, diagnóstico y cotejo de puntuaciones.
- v1.57.7–11: mediana, objetivos y resaltado de resultados, historial.
- v1.57.12–18: reconstrucción de bloques de donaciones, consolidación de observaciones, lectura de rangos y recuperación de rangos inciertos.
- v1.57.20: ajustes adicionales de lectura.

## Desert Storm
- Prototipos del 3 de diciembre: dos fases, objetivos, reserva y escuadrón móvil comunes, mantenimiento de asignaciones y exportación de imagen.
- Archivos del 4 de diciembre: herramienta pública multilingüe, intercambio de copias editables, selector de equipo, ergonomía y exportación móvil; integración oficial y composición plegable.
- Tactical V3–22: leyenda, notas, composición en tabla, ajustes de encuadre y traducciones de exportación.
- v1.53: etiquetas de fases.
- v1.55–55.6: asignación rápida, códigos de posición, leyenda de estado, zoom y nomenclatura.
- v1.56.5–6: presentación de listas de combate y códigos de posición.

## Eventos y notificaciones
- Archivos del 2 de diciembre: eventos multicolores, alertas diabólicas, selección de notificaciones y reloj ST; variantes de reloj en tiempo real y compacto.
- Archivos del 4 de diciembre: agrupación de alertas y corrección de botones.
- v1.49: presencia de módulos de calendario, eventos confirmados, reloj y push.

## Administración y seguridad
- v1.57.58 : Un candado junto al botón Tema abre la administración con la sesión y los permisos existentes.
- Archivos del 2–4 de diciembre: cuentas nominativas, abandono del código único, gestión manual de administradores, derechos idénticos y protección de la cuenta adminldr1.
- v1.51–53.3: historial de actividad, restauración, presentación de cambios e indicación de restauraciones.
- v1.57.41–42: protección del historial de trenes en la interfaz; protección SQL distribuida por separado.
- v1.57.44: notas de versión integradas; v1.57.48–51: historial funcional y cronología consolidada sin solapamientos.

## Interfaz e idiomas
- Archivos del 2–4 de diciembre: idioma común en nueve idiomas, navegación móvil unificada, armonización de temas e iconos.
- Tactical V27–29: menú lateral, controles de idioma y tema, visualización de versión.
- v1.49–50: navegación y menú móvil, gestión del fondo y de la ventana modal.
- v1.57.36: localización de temas y estadísticas.
- v1.57.43–47: bloques plegables y alineación de parámetros y gráficos.

## Simuladores y herramientas
- Archivo del 4 de diciembre: restauración de la leyenda de estrellas UR/SSR del simulador.
- v1.49: presencia del simulador, calculadora de cofres, tareas secretas y directorio de servidores; no se ha establecido su fecha de creación inicial.

## Infraestructura
- v1.58.0 : Esta versión reúne la rotación R4 y el sorteo optimizado del tren, el uso compartido seguro de Desert Storm y los controles de publicación. Turnstile sigue desactivado.
- v1.57.64 : El uso compartido de Desert Storm utiliza funciones protegidas y conserva los enlaces válidos. El inicio de sesión puede usar Turnstile al configurar Supabase Auth.
- v1.57.62 : Se corrigió el reloj de administración, se añadieron los textos faltantes y se reforzaron las comprobaciones de publicación. Si no se pueden cargar las clasificaciones, la planificación vuelve a la última semana cargada. Los sorteos usan solo las clasificaciones de la semana anterior.
- v1.57.61 : Cálculo compartido de la fecha en el módulo de trenes, documentación, comprobaciones y empaquetado de producción verificado.
- v1.57.60 : El fondo Premium tiene una carpeta propia para facilitar la incorporación de otros estilos de anuncio.
- v1.57.59 : Las hojas de estilo se agrupan en /styles/. Se retiraron las imágenes sin uso y la página independiente de demostración del tren.
- v1.57.58 : Scripts agrupados por módulo. Netlify sigue redirigiendo las antiguas rutas de administración.
- Archivo de migración de miembros/trenes del 2 de diciembre: scripts de migración a PROD.
- v1.49: presencia de módulos de base de datos, autenticación, manifiesto y service worker.
- Los archivos acreditan estados del código, no fechas de despliegue ni el éxito de las migraciones.
