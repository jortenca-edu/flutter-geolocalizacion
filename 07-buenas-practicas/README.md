# 7. Buenas prácticas y solución de problemas

## 7.1. Introducción

Las aplicaciones que utilizan sensores y geolocalización necesitan gestionar correctamente los permisos, los recursos del dispositivo y los posibles errores.

No basta con conseguir que el mapa aparezca en pantalla: debemos garantizar que la aplicación sea segura, eficiente y fácil de utilizar.

## 7.2. Solicitar únicamente los permisos necesarios

Antes de solicitar un permiso debemos explicar al usuario para qué lo necesitamos.

Por ejemplo:

- Una aplicación que muestra la ubicación mientras se utiliza puede necesitar permiso de ubicación en primer plano.
- Una aplicación que únicamente muestra un mapa sin localizar al usuario puede no necesitar permisos de ubicación.
- Una aplicación que realiza seguimiento en segundo plano necesita una configuración y permisos adicionales.

No debemos solicitar permisos que nuestra aplicación no utiliza.

## 7.3. Gestionar los permisos denegados

El usuario puede rechazar la solicitud de ubicación.

Nuestra aplicación debe contemplar esta situación y mostrar un mensaje comprensible.

También debemos distinguir entre:

- Permiso concedido.
- Permiso denegado.
- Permiso denegado permanentemente.
- Ubicación aproximada.
- Ubicación precisa.

No debemos bloquear funcionalidades que no necesiten la ubicación.

## 7.4. Comprobar el servicio de ubicación

Aunque el usuario haya concedido permisos, el servicio de ubicación puede estar desactivado.

Por eso debemos comprobar:

```dart
bool serviceEnabled =
    await Geolocator.isLocationServiceEnabled();
```

Si está desactivado, informaremos al usuario.

## 7.5. Gestionar errores
Las operaciones de geolocalización pueden fallar.

Es recomendable utilizar `try/catch`:
```dart
try {

  Position position =
      await Geolocator.getCurrentPosition();

  print(position.latitude);
  print(position.longitude);

} catch (e) {

  print('No se pudo obtener la ubicación: $e');

}
```

En una aplicación real debemos mostrar mensajes adaptados a cada situación.

Algunos problemas posibles son:
- Servicio de ubicación desactivado.
- Permiso denegado.
- Error al obtener la posición.
- Tiempo de espera agotado.
- Problemas de configuración de Google Maps.
- Clave de API incorrecta.

## 7.6. Comprobar las coordenadas
Debemos recordar que el orden de las coordenadas es:
```dart
LatLng(
  position.latitude,
  position.longitude,
)
```

Un error habitual consiste en intercambiar los valores.

También debemos tener en cuenta los rangos válidos:
|Coordenada	|Rango|
|---|---|
|Latitud	|-90 a 90|
|Longitud	|-180 a 180|

## 7.7. Gestionar correctamente los Streams
Cuando utilizamos sensores o seguimiento de ubicación, debemos cancelar las suscripciones.

Ejemplo:
```dart
StreamSubscription<Position>? subscription;
```

Para detener la escucha:
```dart
await subscription?.cancel();
subscription = null;
```

También debemos cancelar las suscripciones en `dispose()` cuando pertenezcan a una pantalla.

## 7.8. Evitar actualizaciones innecesarias
Los sensores y la geolocalización pueden producir muchos eventos.

No debemos actualizar toda la interfaz si no es necesario.

Algunas recomendaciones:
- Actualizar únicamente los componentes que necesitan los datos.
- Evitar cálculos complejos en cada evento.
- Ajustar la frecuencia de lectura.
- Evitar mover la cámara del mapa continuamente si dificulta la navegación.
- Cancelar los flujos cuando la funcionalidad termina.

## 7.9. Seguridad de las claves de Google Maps
Las claves de API no deben publicarse sin restricciones.

Debemos:
1. Crear una clave específica para el proyecto.
2. Restringirla por aplicación.
3. Limitar las API que puede utilizar.
4. Revisar periódicamente su configuración.
5. Evitar subir credenciales privadas al repositorio.
Consulta la documentación de Google Maps Platform para conocer las opciones de seguridad disponibles.

## 7.10. Problemas frecuentes con Google Maps
|Problema	|Posible solución|
|---|---|
|El mapa aparece en blanco	|Comprobar la clave y la activación del SDK|
|Error de autorización	|Revisar las restricciones de la clave|
|No aparece la ubicación del usuario	|Comprobar permisos y configuración|
|Los marcadores no se actualizan	|Revisar el estado y la reconstrucción del widget|
|El mapa no se muestra en iOS	|Revisar la configuración específica de iOS|
|El mapa no se muestra en Android	|Revisar el Manifest y el SDK habilitado|

## 7.11. Lista de comprobación
Antes de entregar una aplicación que utilice geolocalización, comprueba:
- [ ] La aplicación explica para qué necesita la ubicación.
- [ ] Los permisos están declarados correctamente.
- [ ] Se comprueba que el servicio de ubicación esté activo.
- [ ] Se gestionan los permisos denegados.
- [ ] Se muestra correctamente la latitud y la longitud.
- [ ] Los marcadores aparecen en la posición correcta.
- [ ] Se cancelan las suscripciones.
- [ ] Existe una forma de detener el seguimiento.
- [ ] La clave de Google Maps está restringida.
- [ ] No se almacenan datos personales innecesarios.
- [ ] Se muestran mensajes comprensibles ante los errores.

## 7.12. Actividades
**Actividad 1. Analizar errores**
Provoca diferentes situaciones de error y documenta cómo responde tu aplicación.

**Actividad 2. Mejorar mensajes**
Sustituye los mensajes técnicos por mensajes comprensibles para el usuario.

**Actividad 3. Optimización**
Revisa tu aplicación y busca operaciones que se estén ejecutando innecesariamente.

**Actividad 4. Seguridad**
Explica qué riesgos existen si publicamos una clave de Google Maps sin restricciones.

**Actividad 5. Privacidad**
Redacta un pequeño texto que explique al usuario por qué tu aplicación necesita conocer su ubicación.