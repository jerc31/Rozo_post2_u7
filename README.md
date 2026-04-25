# GeoSense – Ubicación, Mapas y Sensores en Flutter

## Autor

**Nombre:** Jhoseth Esneider Rozo Carrillo  
**Código:** 02230131027  
**Programa:** Ingeniería de Sistemas  
**Unidad:** Unidad 7 – Notificaciones, Permisos y Funcionalidades del Dispositivo  
**Actividad:** Post-Contenido 2  
**Fecha:** 24/04/2026

## Descripción del Proyecto

Este proyecto consiste en el desarrollo de una aplicación Flutter llamada GeoSense, enfocada en el uso de funcionalidades del dispositivo móvil como ubicación, mapas, permisos y sensores.

La aplicación permite obtener la ubicación actual del usuario, mostrarla en un mapa de Google Maps, representar visualmente una zona de geofencing básico alrededor de la posición inicial y leer en tiempo real los valores del acelerómetro del dispositivo.

Además, el proyecto implementa un flujo correcto de permisos usando `permission_handler`, obtiene la posición con `geolocator`, visualiza el mapa con `google_maps_flutter` y lee sensores mediante `sensor_plus`.

La actividad busca demostrar el manejo responsable de recursos del dispositivo, especialmente en el uso de streams, permisos, ubicación en tiempo real y cancelación de suscripciones para evitar errores o fugas de memoria.

## Objetivo del Proyecto

El objetivo principal es construir una aplicación Flutter que integre ubicación, mapas, sensores y geofencing visual, aplicando buenas prácticas de permisos y consumo de batería.

La aplicación permite:

- Solicitar permisos de ubicación al usuario.
- Detectar si el GPS está apagado.
- Mostrar mensajes claros cuando la ubicación no está disponible.
- Obtener la posición actual del dispositivo.
- Mostrar un mapa centrado en la ubicación del usuario.
- Dibujar un marcador sobre la posición actual.
- Mostrar un círculo de geofencing visual de 200 metros.
- Escuchar cambios de ubicación en tiempo real.
- Actualizar el marcador cuando el usuario se mueve.
- Leer valores del acelerómetro en tiempo real.
- Detectar cuando el dispositivo es agitado.
- Cambiar visualmente la tarjeta del sensor al detectar agitación.
- Cancelar correctamente los streams en el ciclo de vida de los widgets.

## Nombre del Repositorio

El repositorio público de GitHub debe tener el siguiente nombre:

**rozo-post2-u7**

## Prerrequisitos

Para ejecutar correctamente este proyecto se debe contar con el siguiente entorno:

- Flutter SDK 3.19 o superior.
- Dart 3.3 o superior.
- Android SDK con API mínima 26.
- Android Studio o Visual Studio Code con Flutter configurado.
- Emulador Android o dispositivo físico.
- Google Maps API Key habilitada desde Google Cloud Console.
- Permisos de ubicación configurados en Android.
- Conocimiento básico de widgets en Flutter.
- Conocimiento básico de FutureBuilder o StreamBuilder.
- Conocimiento básico de streams.
- Conocimiento básico del ciclo de vida de widgets Stateful.

Se recomienda utilizar un dispositivo físico para probar la ubicación y el acelerómetro de forma más realista. También es posible usar un emulador configurando la ubicación desde Extended Controls y simulando sensores desde las herramientas del emulador.

## Tecnologías Utilizadas

- Flutter
- Dart
- geolocator
- permission_handler
- google_maps_flutter
- sensor_plus
- Google Maps Platform
- Android SDK
- Android Emulator
- Google Cloud Console
- Streams
- StatefulWidget

## Arquitectura Implementada

El proyecto utiliza una estructura sencilla organizada por responsabilidades, separando la lógica de ubicación, el mapa y la lectura de sensores en archivos independientes.

La arquitectura general de funcionamiento es la siguiente:

- La aplicación inicia y solicita los permisos necesarios.
- El servicio de ubicación valida si el GPS está activo.
- Si el permiso es concedido, se obtiene la posición actual.
- El mapa se centra en las coordenadas del usuario.
- Se muestra un marcador en la ubicación actual.
- Se dibuja un círculo de geofencing visual alrededor de la posición inicial.
- Un stream de ubicación escucha cambios de posición.
- El marcador se actualiza sin recargar el mapa.
- El widget del acelerómetro escucha eventos del sensor en tiempo real.
- Si la magnitud del movimiento supera el umbral definido, se detecta agitación.
- Las suscripciones se cancelan correctamente al salir de la pantalla.

Esta arquitectura permite mantener el código organizado y facilita la validación de cada checkpoint solicitado.

## Estructura del Proyecto

La estructura principal del proyecto es la siguiente:

- lib
  - main.dart
  - services
    - location_service.dart
  - widgets
    - map_view.dart
    - accelerometer_widget.dart
  - screens
    - home_screen.dart
- capturas
  - permiso_ubicacion.png
  - gps_desactivado.png
  - mapa_marcador_geofencing.png
  - marcador_actualizado_emulador.png
  - acelerometro_valores.png
  - acelerometro_agitacion.png
- android
  - app
    - src
      - main
        - AndroidManifest.xml
- pubspec.yaml
- README.md

La carpeta `capturas` contiene las evidencias solicitadas para los tres checkpoints de la actividad.

## Capas del Proyecto

### services

Esta capa contiene la lógica relacionada con servicios del dispositivo.

- **location_service:** gestiona la solicitud de permisos, la validación del GPS, la obtención de la posición actual y el stream de actualizaciones de ubicación.

### widgets

Esta capa contiene los componentes visuales reutilizables.

- **map_view:** muestra el mapa, centra la cámara en la posición actual, dibuja el marcador del usuario y representa el círculo de geofencing.
- **accelerometer_widget:** muestra los valores del acelerómetro y detecta cuando el dispositivo está siendo agitado.

### screens

Esta capa contiene la pantalla principal de la aplicación.

- **home_screen:** integra el mapa y el widget del acelerómetro dentro de la interfaz principal.

### capturas

Esta carpeta contiene las evidencias visuales requeridas por la actividad.

- Captura de la solicitud de permiso de ubicación.
- Captura del mapa con marcador y geofencing.
- Captura de actualización del marcador al simular movimiento.
- Captura de valores del acelerómetro.
- Captura de detección de agitación.
- Captura de manejo del GPS desactivado, si aplica.

## Configuración de Dependencias

El proyecto utiliza las siguientes dependencias principales:

- `geolocator`, para obtener la ubicación actual y escuchar cambios de posición.
- `permission_handler`, para solicitar y validar permisos de ubicación.
- `google_maps_flutter`, para mostrar el mapa de Google Maps dentro de la aplicación.
- `sensor_plus`, para leer eventos del acelerómetro del dispositivo.

Estas dependencias permiten acceder a funcionalidades reales del dispositivo y cumplir con los requisitos del laboratorio.

## Configuración de Google Maps API Key

Para que el mapa funcione correctamente, se configuró una API Key de Google Maps en Google Cloud Console.

La API Key debe estar habilitada para el uso de Google Maps en Android. Además, debe agregarse en la configuración nativa del proyecto Android dentro del archivo `AndroidManifest.xml`.

La clave se registra dentro de la sección de la aplicación para que `google_maps_flutter` pueda cargar el mapa correctamente.

Es importante verificar que la API Key esté activa, que tenga habilitada la API de Maps SDK for Android y que no existan restricciones mal configuradas que impidan su uso desde el emulador o dispositivo físico.

## Configuración de Permisos

La aplicación requiere permisos de ubicación para acceder a la posición del dispositivo.

Los permisos configurados son:

- Ubicación precisa.
- Ubicación aproximada.

El flujo de permisos se maneja desde la aplicación usando `permission_handler`. Si el permiso aún no ha sido concedido, la aplicación lo solicita al usuario. Si el permiso es denegado, se muestra un mensaje claro. Si el permiso es denegado permanentemente, se guía al usuario hacia los ajustes de la aplicación.

También se valida si el servicio de ubicación o GPS está encendido. Si está desactivado, la aplicación informa el problema sin lanzar una excepción no manejada.

## Funcionamiento General de la Aplicación

La aplicación inicia mostrando una pantalla que integra el mapa y el panel del acelerómetro.

Cuando se abre la pantalla, el servicio de ubicación verifica primero si el GPS está activo. Luego revisa el estado del permiso de ubicación. Si el permiso es concedido, se obtiene la posición actual del dispositivo.

Con esa ubicación, el mapa se centra en las coordenadas del usuario con un nivel de zoom adecuado. También se agrega un marcador indicando la posición actual y se dibuja un círculo de geofencing básico de 200 metros alrededor de la posición inicial.

Después de cargar la ubicación inicial, la aplicación escucha cambios de posición en tiempo real. Cuando el usuario se mueve o se simula una nueva ubicación desde el emulador, el marcador se actualiza sin recargar todo el mapa.

Al mismo tiempo, el widget del acelerómetro muestra los valores X, Y y Z del sensor. Si el dispositivo se agita, la tarjeta cambia visualmente para indicar que se detectó movimiento fuerte.

## Servicio de Ubicación

El servicio de ubicación centraliza la lógica relacionada con permisos y posición del dispositivo.

Sus responsabilidades principales son:

- Verificar si el GPS está habilitado.
- Solicitar permisos de ubicación cuando sea necesario.
- Detectar permisos denegados.
- Detectar permisos denegados permanentemente.
- Obtener la posición actual con precisión alta.
- Exponer un stream de ubicación para seguimiento en tiempo real.
- Aplicar un filtro de distancia para evitar actualizaciones innecesarias.

El uso de un filtro de distancia permite reducir actualizaciones por ruido del sensor y ayuda a cuidar el consumo de batería.

## Mapa y Geofencing Visual

El mapa se muestra usando Google Maps dentro de Flutter.

Cuando la ubicación inicial está disponible, el mapa se centra en la posición actual del usuario y muestra un marcador personalizado. También se dibuja un círculo alrededor de la ubicación inicial con un radio de 200 metros.

Este círculo representa un geofencing básico de forma visual. En esta actividad, el geofence no ejecuta acciones automáticas al entrar o salir del área, sino que sirve como representación gráfica de una zona de interés.

El marcador del usuario se actualiza cuando cambia la ubicación, pero el círculo de geofencing permanece centrado en la posición inicial. Esto permite diferenciar la posición actual del usuario frente al área definida originalmente.

## Lectura del Acelerómetro

La aplicación incluye un widget que escucha los eventos del acelerómetro en tiempo real.

El acelerómetro permite obtener los valores de movimiento en los ejes:

- X
- Y
- Z

La aplicación calcula la magnitud del movimiento usando esos valores. Si la magnitud supera el umbral definido, se considera que el dispositivo fue agitado.

Cuando se detecta agitación, la tarjeta del acelerómetro cambia de color para mostrar una alerta visual. Cuando el movimiento vuelve a la normalidad, la tarjeta regresa a su estado original.

Este comportamiento demuestra el uso de sensores del dispositivo y la actualización de la interfaz en tiempo real.

## Buenas Prácticas de Consumo de Batería

El proyecto aplica buenas prácticas para evitar consumo innecesario de batería.

Entre las prácticas utilizadas se encuentran:

- Solicitar solo el permiso de ubicación necesario.
- Usar ubicación en primer plano.
- Aplicar un filtro de distancia para las actualizaciones de ubicación.
- Evitar actualizaciones demasiado frecuentes por ruido del sensor.
- Cancelar el stream de ubicación al salir de la pantalla.
- Cancelar el stream del acelerómetro al destruir el widget.
- No mantener suscripciones activas cuando la pantalla ya no está visible.
- Evitar recargar el mapa completo cuando solo cambia el marcador.

Estas prácticas ayudan a que la aplicación sea más eficiente y respetuosa con los recursos del dispositivo.

## Checkpoint 1: Permisos y Ubicación Operativos

En este checkpoint se verifica que la aplicación maneje correctamente los permisos y la ubicación actual del dispositivo.

Condiciones verificadas:

- La aplicación solicita el permiso de ubicación al iniciar.
- Si el usuario niega el permiso, la aplicación muestra un mensaje claro.
- Si el permiso está denegado permanentemente, se permite abrir la configuración de la aplicación.
- Si el GPS está apagado, la aplicación muestra un error controlado.
- La posición actual se obtiene correctamente.
- El mapa se centra en las coordenadas del usuario.
- El mapa usa un nivel de zoom cercano a 16.
- El círculo de geofencing de 200 metros se muestra alrededor de la posición inicial.

Este checkpoint confirma que el flujo de permisos y ubicación funciona correctamente.

## Evidencia del Permiso de Ubicación

La siguiente captura muestra la solicitud del permiso de ubicación en la aplicación.

![Permiso de ubicación](capturas/permiso_ubicacion.png)

Esta evidencia demuestra que la aplicación solicita el permiso necesario antes de acceder a la ubicación del dispositivo.

## Evidencia de GPS Desactivado

La siguiente captura muestra el manejo del caso en el que el GPS se encuentra desactivado.

![GPS desactivado](capturas/gps_desactivado.png)

Esta evidencia demuestra que la aplicación maneja el error de ubicación de forma controlada y no genera una excepción no manejada.

## Checkpoint 2: Mapa y Geofencing Visual

En este checkpoint se verifica el funcionamiento del mapa, el marcador de ubicación y el círculo de geofencing.

Condiciones verificadas:

- El mapa carga correctamente con la API Key de Google Maps.
- No aparece el mensaje de error relacionado con uso de desarrollo.
- La posición actual se muestra con un marcador.
- El círculo de geofencing se dibuja correctamente.
- El radio visual del geofence es de 200 metros.
- Al simular movimiento en el emulador, el marcador se actualiza.
- El mapa no se recarga completamente al actualizar la ubicación.
- El círculo de geofencing permanece centrado en la posición inicial.
- Al salir de la pantalla, se cancela la suscripción de ubicación.
- No aparecen errores en Logcat relacionados con streams activos.

Este checkpoint confirma que el mapa y la ubicación en tiempo real funcionan correctamente.

## Evidencia del Mapa con Marcador y Geofencing

La siguiente captura muestra el mapa centrado en la ubicación actual, con el marcador del usuario y el círculo de geofencing.

![Mapa con marcador y geofencing](capturas/mapa_marcador_geofencing.png)

Esta evidencia demuestra que la API Key funciona correctamente y que la representación visual del geofence se muestra alrededor de la posición inicial.

## Evidencia de Actualización del Marcador

La siguiente captura muestra la actualización del marcador después de simular una nueva ubicación en el emulador.

![Marcador actualizado](capturas/marcador_actualizado_emulador.png)

Esta evidencia demuestra que el marcador se actualiza en tiempo real sin recargar todo el mapa.

## Checkpoint 3: Sensores en Tiempo Real

En este checkpoint se verifica la lectura del acelerómetro y la detección de agitación del dispositivo.

Condiciones verificadas:

- Los valores X, Y y Z del acelerómetro se muestran en pantalla.
- Los valores se actualizan en tiempo real.
- Al agitar el dispositivo, la aplicación detecta el movimiento.
- La tarjeta del acelerómetro cambia visualmente al detectar agitación.
- Al dejar de agitar, la tarjeta regresa a su estado normal.
- La suscripción del sensor se cancela correctamente en el ciclo de vida del widget.
- No se observan fugas de memoria relacionadas con streams activos.

Este checkpoint confirma que la aplicación integra correctamente sensores del dispositivo.

## Evidencia de Valores del Acelerómetro

La siguiente captura muestra los valores del acelerómetro actualizándose en tiempo real.

![Valores del acelerómetro](capturas/acelerometro_valores.png)

Esta evidencia demuestra que la aplicación recibe datos reales del sensor del dispositivo.

## Evidencia de Detección de Agitación

La siguiente captura muestra la tarjeta del acelerómetro cambiando de estado al detectar agitación.

![Detección de agitación](capturas/acelerometro_agitacion.png)

Esta evidencia confirma que la aplicación detecta correctamente movimientos fuertes del dispositivo.

## Capturas del Proyecto

Las evidencias solicitadas se encuentran en la carpeta `/capturas/`.

## Solicitud de Permiso de Ubicación

![Permiso de ubicación](capturas/permiso_ubicacion.png)

## Manejo de GPS Desactivado

![GPS desactivado](capturas/gps_desactivado.png)

## Mapa con Marcador y Geofencing

![Mapa con marcador y geofencing](capturas/mapa_marcador_geofencing.png)

## Actualización de Marcador en el Emulador

![Marcador actualizado](capturas/marcador_actualizado_emulador.png)

## Valores del Acelerómetro

![Valores del acelerómetro](capturas/acelerometro_valores.png)

## Detección de Agitación

![Detección de agitación](capturas/acelerometro_agitacion.png)

## Instrucciones para Configurar la API Key

Para que el mapa funcione correctamente, se deben seguir estos pasos:

1. Ingresar a Google Cloud Console.
2. Crear o seleccionar un proyecto existente.
3. Habilitar Maps SDK for Android.
4. Generar una API Key.
5. Configurar las restricciones necesarias para Android.
6. Agregar la API Key al proyecto Flutter en la configuración nativa de Android.
7. Ejecutar nuevamente la aplicación.
8. Verificar que el mapa cargue correctamente.

Si el mapa muestra un mensaje de error o no carga, se debe revisar que la API esté habilitada, que la clave sea correcta y que las restricciones permitan el uso desde la aplicación.

## Instrucciones para Simular Ubicación en el Emulador

Para probar el movimiento del usuario desde el emulador se deben seguir estos pasos:

1. Ejecutar la aplicación en un emulador Android.
2. Abrir el panel de opciones del emulador.
3. Ingresar a Extended Controls.
4. Seleccionar la opción Location.
5. Escribir una latitud y longitud.
6. Enviar la nueva ubicación al emulador.
7. Observar que el marcador del mapa se actualiza.
8. Confirmar que el círculo de geofencing permanece en la posición inicial.

Esta prueba permite validar que la aplicación escucha cambios de ubicación en tiempo real.

## Instrucciones para Simular Sensores

Para probar el acelerómetro en un emulador se pueden usar las herramientas de sensores incluidas en Android Emulator.

Pasos sugeridos:

1. Ejecutar la aplicación en el emulador.
2. Abrir Extended Controls.
3. Entrar a la sección de sensores.
4. Modificar la orientación o movimiento del dispositivo virtual.
5. Observar los valores X, Y y Z en pantalla.
6. Generar un movimiento fuerte para superar el umbral de agitación.
7. Confirmar que la tarjeta cambia visualmente.
8. Detener el movimiento y validar que la tarjeta vuelve a su estado normal.

En un dispositivo físico, esta prueba se realiza moviendo o agitando el teléfono cuidadosamente.

## Manejo de Streams y Ciclo de Vida

El proyecto utiliza streams para escuchar cambios de ubicación y eventos del acelerómetro.

Para evitar fugas de memoria, las suscripciones se cancelan cuando los widgets dejan de estar activos.

Esta práctica es importante porque los streams pueden seguir emitiendo datos aunque la pantalla ya no esté visible. Si no se cancelan correctamente, pueden generarse errores, consumo innecesario de batería o referencias retenidas en memoria.

El proyecto valida este comportamiento revisando que no aparezcan errores en Logcat al salir de la pantalla.

## Análisis de Funcionamiento

La aplicación cumple el objetivo de integrar funcionalidades reales del dispositivo en Flutter.

El flujo de ubicación permite solicitar permisos, validar el estado del GPS y mostrar la posición actual en un mapa. La integración con Google Maps permite representar visualmente tanto la ubicación del usuario como una zona de geofencing básica.

El acelerómetro permite leer datos del sensor en tiempo real y responder visualmente ante movimientos fuertes. Esto demuestra el uso de sensores físicos del dispositivo y la actualización dinámica de la interfaz.

El uso correcto de streams y la cancelación de suscripciones en el ciclo de vida del widget permiten evitar fugas de memoria y errores al salir de la pantalla.

## Capturas de pantalla

Las siguientes evidencias se encuentran en la carpeta `/evidencias/`:

## Solicitud de permisos de app

![Captura permisos](evidencias/captura%201.png)

## Mapa y Geofencing

![Captura mapa](evidencias/captura%202.png)

## Sensores en tiempo real

![Captura sensores](evidencias/captura%203.png)
