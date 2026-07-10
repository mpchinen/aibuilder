## Contexto y Problema
En la app de Strava quiero consultar más ágilmente una actividad de una
fecha determinada. Tampoco hay forma fácil de comparar actividades por
distancia (ej: comparar todos mis 10K entre sí). Además, quiero que otras personas puedan usar la misma herramienta con sus propias
cuentas de Strava, de forma independiente.

## Objetivos
Agilizar la consulta de actividades guardadas en Strava, tanto por fecha
como por distancia, y poder comparar actividades entre sí, usando
lenguaje natural en vez de filtros estructurados. Permitir que múltiples
usuarios (inicialmente, compañeros del curso) conecten su propia cuenta
de Strava y usen la herramienta de forma independiente, viendo
únicamente sus propios datos.

## Requerimientos Funcionales
Nota de versión: para este MVP, la integración es vía archivo
CSV/exportación de Strava subido manualmente por cada usuario (no hay
conexión OAuth ni sincronización automática en tiempo real). La
integración directa con la API de Strava queda planteada como evolución
futura del proyecto (ver Fuera de Alcance).

- RF-01: El sistema debe importar las actividades del usuario a partir
del archivo CSV/exportación de Strava que el usuario sube (ver RF-02).
(Tener cuenta en Strava y poder exportar el archivo es una precondición
del usuario, no una función del sistema; se deja registrada como
dependencia más abajo.)
- RF-02: El sistema debe permitir que cada usuario suba su propio
archivo CSV/exportación de actividades de Strava, de forma independiente
de los demás usuarios.
- RF-03: El usuario debe poder buscar una actividad describiéndola en
lenguaje natural (ej. "qué corrí el 3 de mayo", "mi carrera de ayer").
El sistema debe usar IA (Claude) para interpretar la fecha mencionada y
traducirla a una consulta estructurada sobre la API de Strava.
- RF-04: El usuario debe poder comparar actividades describiendo el
criterio en lenguaje natural (ej. "comparame mis mejores 10K del año",
"comparame mis carreras de Palermo"). El sistema debe usar IA para
interpretar la distancia/criterio mencionado, filtrar las actividades
correspondientes en Strava y armar la comparación. El sistema debe
aplicar un rango de tolerancia (ej. ±300 m) para decidir qué actividades
cuentan como de la misma distancia, e indicar cuáles incluyó.
- RF-05: El sistema debe identificar y separar los datos de cada usuario
(gestión de sesión/usuario), de forma que cada uno solo vea sus propias
actividades.
- RF-06: El sistema debe permitir al usuario volver a subir/reemplazar
su archivo CSV para incorporar actividades nuevas (no hay sincronización
automática en tiempo real en esta versión).
- RF-07: Cuando una consulta por fecha (RF-03) devuelve más de una
actividad en el mismo día, el sistema debe listar todas las actividades
encontradas, no solo la primera.
- RF-08: Cuando una consulta por fecha (RF-03) no encuentra actividades
registradas, el sistema debe informarlo explícitamente al usuario, en
vez de fallar o devolver una respuesta vacía.

## Requerimientos No Funcionales
- RNF-01: La API key del modelo no debe estar en el código; se lee de la
  variable de entorno ANTHROPIC_API_KEY. Este modelo es el que interpreta
  las consultas en lenguaje natural de RF-03 y RF-04.
- RNF-02: Los archivos CSV subidos por cada usuario deben validarse y
  sanitizarse antes de procesarse (formato esperado, sin contenido
  malicioso), y almacenarse de forma aislada por usuario.
- RNF-03: Una búsqueda por fecha (RF-03) debe devolver una respuesta en
  menos de 5 segundos bajo condiciones normales de uso.
- RNF-04: El sistema debe soportar comparar hasta 10 actividades
  simultáneamente (RF-04); pedidos que excedan ese límite deben
  informarlo al usuario en vez de degradar silenciosamente el
  rendimiento.
- RNF-05: Los datos de actividades de un usuario (ruta, ubicación,
  nombre de la actividad, etc.) no deben ser visibles para otros
  usuarios (ver RF-05), salvo que el propio usuario habilite
  explícitamente compartir un dato puntual (ej. pace/tiempo agregado,
  si se implementa un ranking en el futuro).
  - Transparencia: como administradora de la base de datos, la
  desarrolladora conserva acceso técnico a los datos de todos los
  usuarios; esto no está mitigado por cifrado en esta versión y se deja
  documentado como limitación conocida.

## Criterios de Aceptación
AC-01 (RF-02): Dado un usuario que no subió su archivo CSV/exportación de
Strava, cuando pide una consulta, entonces el sistema muestra un mensaje
indicando que debe subir su archivo, en vez de fallar sin explicación.

AC-02 (RF-03): Dado el mensaje "qué corrí el 3 de mayo" (o una fecha
equivalente con actividad registrada), cuando el usuario lo envía,
entonces el sistema interpreta la fecha, consulta Strava y muestra
distancia, tiempo y pace de esa actividad.

AC-03 (RF-04): Dado el mensaje "comparame mis mejores 10K del año" (o un
criterio de distancia equivalente con al menos dos actividades),
entonces el sistema identifica las actividades correspondientes y
muestra el pace y tiempo de cada una lado a lado, ordenadas de mejor a
peor.

AC-04 (RF-05): Dados dos usuarios distintos con sus propias cuentas
conectadas, cuando cada uno consulta sus actividades, entonces cada uno
ve únicamente las suyas.

AC-05 (RF-03/RF-04): Dado un mensaje sin fecha ni distancia reconocible
(ej. "mostrame algo"), entonces el sistema pide una aclaración en vez de
fallar o inventar una respuesta.

AC-06 (RF-06): Dado un usuario que sube una nueva versión de su archivo
CSV con actividades adicionales, cuando lo sube, entonces las
actividades nuevas quedan disponibles para consulta.

AC-07 (RF-07): Dada una fecha con dos o más actividades registradas,
cuando el usuario consulta esa fecha, entonces el sistema lista cada
actividad por separado, con su distancia, tiempo y pace.

AC-08 (RF-08): Dada una fecha sin actividades registradas, cuando el
usuario consulta esa fecha, entonces el sistema responde indicando que
no encontró actividades ese día, en vez de fallar o devolver un
resultado vacío.

AC-09 (RF-01): Dado un archivo CSV recién subido, cuando termina de
procesarse, entonces el sistema importa las actividades encontradas
antes de habilitar la primera consulta.

AC-10 (RF-04): Dada una comparación por distancia con actividades
cercanas pero no exactas al criterio pedido (ej. 9.8 km o 10.3 km
cuando se pide "10K"), entonces el sistema aplica el rango de
tolerancia definido e indica explícitamente qué actividades incluyó y
por qué, en vez de incluir o excluir sin explicación.

AC-11 (Calidad del archivo): Dado un archivo CSV con formato inesperado,
columnas faltantes o contenido corrupto, entonces el sistema informa el
problema específico en vez de fallar sin explicación o importar datos
incorrectos.

AC-12 (Calidad de datos): Dada una actividad con datos incompletos (sin
distancia o sin tiempo registrado), entonces el sistema indica qué dato
falta en vez de mostrar un pace o valor calculado incorrecto (ej.
"0:00/km" o un valor infinito).

## Fuera de Alcance
No reemplaza la app de Strava (no sube ni edita actividades).
No da recomendaciones de entrenamiento.
Uso en grupo cerrado: compañeros del curso, sin registro público abierto
ni onboarding masivo.
Integración directa con la API de Strava (OAuth2, sincronización
automática en tiempo real) queda fuera de esta versión — se plantea
como una siguiente iteración del proyecto, una vez validado el MVP con
archivos CSV.

## Stack Técnico
- Front + Back: Next.js (React + API routes en un mismo proyecto), en
vez de separar en un backend independiente (Express/FastAPI), para no
sumar infraestructura innecesaria en el MVP.
- Base de datos: PostgreSQL hosteado (ej. Supabase o Neon, free tier).
Es necesario porque la app va a ser usada por varios usuarios
(compañeros del curso) de forma remota, no solo desde localhost — un
archivo SQLite no persiste de forma confiable en despliegues serverless
(ej. Vercel).
  - Alternativa: SQLite, solo si el uso final es una demo local sin
  acceso remoto de otros usuarios.
- Si se usa Supabase, su autenticación integrada puede resolver buena
parte de RF-05 (separar datos por usuario) sin desarrollo adicional.
- Modelo de IA: Claude, vía la variable ANTHROPIC_API_KEY (RNF-01), para
interpretar las consultas en lenguaje natural de RF-03/RF-04.

## Riesgos y Dependencias
Riesgo: El archivo CSV puede quedar desactualizado si el usuario no lo
vuelve a exportar/subir → mitigación: mostrar la fecha de la última
actualización y recordarle al usuario que puede volver a subirlo
(RF-06).

Riesgo: El formato de exportación de Strava puede variar o cambiar con
el tiempo → mitigación: validar el formato esperado al subir el archivo
y avisar si no coincide (ver AC-11).

Riesgo: Un archivo CSV de un usuario podría exponerse o mezclarse con el
de otro por error de implementación → mitigación: almacenamiento
aislado por usuario (RNF-02).

Dependencia: Strava (cuenta activa por usuario + posibilidad de exportar
manualmente el historial de actividades en un formato CSV/GPX
compatible).

Riesgo: Exposición de datos si se guardan más campos de los necesarios
→ mitigación: guardar solo fecha, distancia, tiempo y pace; no guardar
ruta ni ubicación GPS si ninguna funcionalidad del MVP la usa.

Nota: si en una siguiente versión se avanza con la integración directa
por API (Fuera de Alcance), habría que definir además cómo se guarda el
acceso (tokens), cómo se sincronizan las actividades, y qué pasa si
Strava cambia permisos o la conexión falla — puntos que este MVP evita
al trabajar con archivo.