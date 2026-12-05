# Propuesta del proyecto final: FutbolZone

## 1. Nombre de la aplicación y problema que resuelve

**FutbolZone** será una aplicación móvil desarrollada en Flutter para aficionados al fútbol que desean consultar información de distintas competiciones desde un solo lugar. Actualmente, parte de la información futbolística está repartida entre diferentes plataformas y algunas aplicaciones incluyen publicidad frecuente o reservan ciertas funciones mediante suscripciones, lo que puede interrumpir la consulta o limitar el acceso. FutbolZone busca reunir partidos, horarios, resultados y tablas de posiciones en una experiencia sencilla, organizada y personalizable, con acceso directo a las funciones principales sin depender de múltiples aplicaciones. También permitirá guardar equipos y partidos favoritos para consultarlos rápidamente.

## 2. Usuario objetivo

Aficionados al fútbol que utilizan un teléfono Android y desean consultar partidos, resultados y posiciones de ligas nacionales e internacionales. Está dirigida especialmente a estudiantes y usuarios que buscan una aplicación práctica y fácil de utilizar.

## 3. Pantallas principales y bocetos

La propuesta contempla cinco pantallas:

1. **Inicio:** resumen de partidos en vivo, resultados recientes y próximos encuentros.
2. **Partidos:** calendario de encuentros por fecha, con horarios, equipos y marcadores.
3. **Ligas:** clasificación de equipos, puntos y resultados de una competición seleccionada.
4. **Favoritos:** equipos y partidos que el usuario haya guardado.
5. **Ajustes:** preferencias de apariencia, notificaciones y competiciones de interés.

El archivo [bocetos_futbolzone.png](assets/bocetos_futbolzone.png) contiene el boceto visual inicial de estas cinco pantallas. Los nombres de equipos y marcadores que aparecen en el boceto son ilustrativos, no datos reales.

## 4. API pública y almacenamiento local

### API seleccionada

Se propone utilizar **football-data.org API v4** para consultar datos futbolísticos.

Documentación oficial: https://docs.football-data.org/general/v4/index.html

Recursos que se planea utilizar:

- Competiciones disponibles: `/v4/competitions`
- Partidos de una competición: `/v4/competitions/{code}/matches`
- Tabla de posiciones: `/v4/competitions/{code}/standings`

La API requiere enviar el encabezado `X-Auth-Token` con un token obtenido mediante registro. El plan gratuito tiene límites de uso y acceso a un conjunto limitado de competiciones; antes de implementar cada pantalla se verificará qué competiciones están disponibles para la cuenta.

### Datos guardados localmente

Se utilizará `shared_preferences` para guardar:

- Equipos favoritos seleccionados por el usuario.
- Partidos favoritos.
- Competición o liga seleccionada.
- Preferencia de tema claro u oscuro.
- Preferencia para activar o desactivar notificaciones.

Los resultados y horarios oficiales se consultarán desde la API; los favoritos y preferencias permanecerán guardados en el dispositivo.

## 5. Sensor o permiso que utilizará

La aplicación solicitará el **permiso de notificaciones** en Android para poder enviar recordatorios relacionados con partidos próximos o eventos de los equipos favoritos.

El usuario podrá activar o desactivar estas notificaciones desde la pantalla de Ajustes. La aplicación no solicitará acceso a ubicación ni a cámara en esta primera versión.

## Alcance inicial

La primera versión se enfocará en consultar partidos, resultados y clasificaciones de las competiciones disponibles en el plan de la API, guardar favoritos y permitir configurar las notificaciones. Las funciones dependerán de la disponibilidad de datos y de los límites del servicio seleccionado.
