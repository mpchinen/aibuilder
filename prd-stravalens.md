## Contexto y Problema
En la app de Strava quiero consultar más ágilmente una actividad de una
fecha determinada. Tampoco hay forma fácil de comparar actividades por
distancia (ej: comparar todos mis 10K entre sí).

## Objetivos
Agilizar la consulta de actividades guardadas en Strava, tanto por fecha
como por distancia, y poder comparar actividades entre sí.

## Requerimientos Funcionales
- RF-01: El usuario debe tener cuenta en Strava.
- RF-02: El sistema debe conectarse a Strava a través del conector MCP
de Claude.
- RF-03: El usuario debe poder buscar una actividad ingresando una fecha.
- RF-04: El usuario debe poder comparar dos o más actividades de una
misma distancia (ej: 10K vs 10K).

## Requerimientos No Funcionales
- RNF-01:La API key del modelo no debe estar en el código; se lee de la variable
  de entorno ANTHROPIC_API_KEY

## Criterios de Aceptación
AC-01 (RF-02): Dado un usuario sin conexión a Strava, cuando pide una
consulta, entonces el sistema muestra un mensaje de error indicando que
debe conectarse, en vez de fallar sin explicación.

AC-02 (RF-03): Dada una fecha con actividad registrada, cuando el
usuario consulta esa fecha, entonces el sistema muestra distancia,
tiempo y pace de esa actividad.

AC-03 (RF-04): Dadas dos actividades de la misma distancia, cuando el
usuario pide compararlas, entonces el sistema muestra el pace y tiempo
de cada una lado a lado.

## Fuera de Alcance
No reemplaza la app de Strava (no sube ni edita actividades).
No da recomendaciones de entrenamiento.
Uso personal, un solo usuario.

## Riesgos y Dependencias
Riesgo: Perder la conexión a Strava → mitigación: guardar localmente el
historial de actividades, con opción de actualizarlo cada tanto.

Dependencia: Strava (cuenta activa + conector MCP configurado en Claude).
