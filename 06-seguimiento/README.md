# 6. Seguimiento de ubicación en tiempo real

## 6.1. Introducción

Hasta ahora hemos obtenido una única posición del dispositivo.

Sin embargo, algunas aplicaciones necesitan conocer los cambios de ubicación mientras el usuario se desplaza.

Algunos ejemplos son:

- Aplicaciones de navegación.
- Aplicaciones deportivas.
- Aplicaciones de seguimiento de rutas.
- Aplicaciones de transporte.
- Aplicaciones de reparto.

Para implementar esta funcionalidad utilizaremos los flujos de posición de `geolocator`.

## 6.2. Obtener actualizaciones de posición

El método:

```dart
Geolocator.getPositionStream()
```

devuelve un `Stream` que permite recibir nuevas posiciones a medida que se producen.

Cada evento contiene un objeto `Position`.

## 6.3. Configurar LocationSettings
Podemos indicar algunos parámetros de la localización.
```dart
const locationSettings = LocationSettings(
  accuracy: LocationAccuracy.high,
  distanceFilter: 10,
);
```

**accuracy**
Indica la precisión que solicitamos.

Algunas opciones habituales son:
- `LocationAccuracy.low`
- `LocationAccuracy.medium`
- `LocationAccuracy.high`
- `LocationAccuracy.best`
La disponibilidad y el comportamiento pueden variar según la plataforma.

**distanceFilter**
Indica la distancia mínima aproximada, expresada en metros, que debe producirse para recibir una nueva actualización.

En el ejemplo se utiliza un valor de 10 metros.

## 6.4. Escuchar el flujo de posiciones
```dart
import 'dart:async';

import 'package:geolocator/geolocator.dart';

StreamSubscription<Position>? positionSubscription;

void startTracking() {

  const locationSettings = LocationSettings(
    accuracy: LocationAccuracy.high,
    distanceFilter: 10,
  );

  positionSubscription =
      Geolocator.getPositionStream(
    locationSettings: locationSettings,
  ).listen(
    (Position position) {

      print(
        'Latitud: ${position.latitude}',
      );

      print(
        'Longitud: ${position.longitude}',
      );

    },
    onError: (error) {
      print('Error de seguimiento: $error');
    },
  );
}
```

Cada vez que se recibe una nueva posición se ejecuta la función registrada en listen().

## 6.5. Detener el seguimiento
Para detener el flujo debemos cancelar la suscripción.
```dart
Future<void> stopTracking() async {

  await positionSubscription?.cancel();

  positionSubscription = null;
}
```

Es importante cancelar la suscripción cuando el usuario deja de necesitar el seguimiento.

## 6.6. Evitar suscripciones duplicadas
No debemos permitir que se inicien varias escuchas simultáneamente.

Antes de crear una nueva suscripción podemos comprobar si ya existe una activa:
```dart
void startTracking() {

  if (positionSubscription != null) {
    return;
  }

  const settings = LocationSettings(
    accuracy: LocationAccuracy.high,
    distanceFilter: 10,
  );

  positionSubscription =
      Geolocator.getPositionStream(
    locationSettings: settings,
  ).listen((position) {

    print(
      '${position.latitude}, ${position.longitude}',
    );

  });
}
```

## 6.7. Integrar el seguimiento en un StatefulWidget
En una pantalla Flutter podemos guardar la última posición recibida:
```dart
Position? currentPosition;

StreamSubscription<Position>? positionSubscription;

void startTracking() {

  const settings = LocationSettings(
    accuracy: LocationAccuracy.high,
    distanceFilter: 10,
  );

  if (positionSubscription != null) {
    return;
  }

  positionSubscription =
      Geolocator.getPositionStream(
    locationSettings: settings,
  ).listen((position) {

    if (!mounted) return;

    setState(() {
      currentPosition = position;
    });

  });
}
```

Para detener el seguimiento:
```dart
Future<void> stopTracking() async {
  await positionSubscription?.cancel();
  positionSubscription = null;
}
```

Y debemos liberar la suscripción cuando se destruye el widget:
```dart
@override
void dispose() {
  positionSubscription?.cancel();
  super.dispose();
}
```

Antes de iniciar el flujo, la aplicación debe haber comprobado que el servicio está activo y que dispone de los permisos adecuados.

## 6.8. Representar el recorrido en un mapa
Podemos guardar las posiciones recibidas en una lista:
```dart
final List<LatLng> routePoints = [];
```

Cada vez que llega una posición:
```dart
routePoints.add(
  LatLng(
    position.latitude,
    position.longitude,
  ),
);
```

Google Maps permite representar recorridos mediante `Polyline`.

Ejemplo:
```dart
final Set<Polyline> polylines = {
  Polyline(
    polylineId: const PolylineId('route'),
    points: routePoints,
    width: 5,
  ),
};
```

Debemos actualizar el estado de la pantalla cuando cambie la lista para que el mapa pueda representar el recorrido actualizado.

## 6.9. Consumo de batería
El seguimiento continuo puede consumir mucha batería.

Para reducir el consumo:
- Utiliza la precisión mínima necesaria.
- Ajusta distanceFilter a la funcionalidad.
- Detén el seguimiento cuando el usuario termine.
- Evita realizar operaciones costosas en cada evento.
- No mantengas el GPS activo sin necesidad.

## 6.10. Privacidad
El seguimiento de ubicación puede revelar información muy sensible.

Por ello:
- Informa claramente de que el seguimiento está activo.
- Ofrece un botón para detenerlo.
- No guardes recorridos si no es necesario.
- No compartas ubicaciones sin consentimiento.
- Evita realizar seguimiento oculto.
El seguimiento en segundo plano requiere configuración y permisos adicionales que no se desarrollan en esta unidad.

## 6.11. Actividades
**Actividad 1. Seguimiento básico**
Crea una pantalla que muestre las coordenadas actualizadas del dispositivo.

**Actividad 2. Iniciar y detener**
Añade botones para iniciar y detener el seguimiento.

**Actividad 3. Contador de posiciones**
Muestra cuántas actualizaciones se han recibido.

**Actividad 4. Marcador dinámico**
Actualiza un marcador del mapa cada vez que llega una nueva posición.

**Actividad 5. Dibujar un recorrido**
Guarda las coordenadas recibidas y representa el recorrido mediante una Polyline.

**Actividad 6. Investigación**
Explica cómo afectan la precisión y el intervalo de actualización al consumo de batería.
