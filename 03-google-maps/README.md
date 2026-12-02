# 3. Integración de Google Maps

## 3.1. Introducción

Una de las funcionalidades más habituales de las aplicaciones móviles es mostrar información geográfica mediante mapas.

Flutter permite integrar Google Maps utilizando el paquete `google_maps_flutter`.

Con este paquete podemos:

- Mostrar mapas interactivos.
- Cambiar el centro del mapa.
- Modificar el nivel de zoom.
- Añadir marcadores.
- Mostrar información asociada a los marcadores.
- Mover la cámara mediante programación.

Documentación:

[https://pub.dev/packages/google_maps_flutter](https://pub.dev/packages/google_maps_flutter)

## 3.2. Instalación

Desde el terminal ejecutamos:

```bash
flutter pub add google_maps_flutter
```

Después importamos el paquete:
```dart
import 'package:google_maps_flutter/google_maps_flutter.dart';
```

## 3.3. Configurar Google Maps Platform
Para utilizar Google Maps necesitamos una clave de API.

**Paso 1. Acceder a Google Cloud**
Accedemos a:

[https://console.cloud.google.com/](https://console.cloud.google.com/)

Creamos un proyecto o seleccionamos uno existente.

**Paso 2. Habilitar los servicios**
Debemos habilitar los SDK correspondientes a las plataformas que utilicemos:
- Maps SDK for Android.
- Maps SDK for iOS.

**Paso 3. Crear una clave de API**
Desde el apartado de credenciales creamos una clave de API.

**Paso 4. Restringir la clave**
Es importante limitar el uso de la clave:
- Restringirla a la aplicación Android o iOS correspondiente.
- Restringir las API que puede utilizar.
- No publicar claves sin restricciones en repositorios públicos.
Consulta siempre la documentación actual de Google Maps Platform.

## 3.4. Configuración de Android
En el archivo:

`android/app/src/main/AndroidManifest.xml`

Debemos configurar la clave dentro de la etiqueta application.

Ejemplo:
```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="TU_CLAVE_DE_API" />
```

Sustituye TU_CLAVE_DE_API por la clave creada en Google Cloud.

No utilices una clave de ejemplo en una aplicación real.

## 3.5. Configuración de iOS
Para iOS debemos seguir las instrucciones de configuración de Google Maps Platform y del paquete google_maps_flutter.

La configuración depende de la versión del SDK y del proyecto iOS.

Consulta:

https://pub.dev/packages/google_maps_flutter

## 3.6. Mostrar un mapa
Vamos a crear una pantalla que muestre un mapa centrado en Madrid.
```dart
import 'package:flutter/material.dart';
import 'package:google_maps_flutter/google_maps_flutter.dart';

class MapPage extends StatelessWidget {
  const MapPage({super.key});

  static const LatLng madrid = LatLng(
    40.4168,
    -3.7038,
  );

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Mi primer mapa'),
      ),
      body: GoogleMap(
        initialCameraPosition: const CameraPosition(
          target: madrid,
          zoom: 12,
        ),
      ),
    );
  }
}
```

## 3.7. Elementos importantes
**GoogleMap**
Es el widget que representa el mapa.
```dart
GoogleMap(...)
```

**CameraPosition**
Define la posición inicial de la cámara.
```dart
const CameraPosition(
  target: LatLng(40.4168, -3.7038),
  zoom: 12,
)
```

**LatLng**
Representa una coordenada geográfica.
```dart
const LatLng(40.4168, -3.7038)
```

**Zoom**
Controla el nivel de ampliación del mapa.

Un valor pequeño muestra una zona más amplia y un valor grande muestra más detalle.

## 3.8. Añadir marcadores
Los marcadores permiten señalar lugares concretos.

Creamos un conjunto de marcadores:
```dart
final Set<Marker> markers = {
  const Marker(
    markerId: MarkerId('centro'),
    position: LatLng(40.4168, -3.7038),
    infoWindow: InfoWindow(
      title: 'Madrid',
      snippet: 'Centro de la ciudad',
    ),
  ),
};
```

Después lo pasamos al widget GoogleMap:
```dart
GoogleMap(
  initialCameraPosition: const CameraPosition(
    target: LatLng(40.4168, -3.7038),
    zoom: 12,
  ),
  markers: markers,
)
```

## 3.9. Añadir varios marcadores
Podemos mostrar diferentes lugares:
```dart
final Set<Marker> markers = {
  const Marker(
    markerId: MarkerId('lugar1'),
    position: LatLng(40.4168, -3.7038),
    infoWindow: InfoWindow(title: 'Puerta del Sol'),
  ),
  const Marker(
    markerId: MarkerId('lugar2'),
    position: LatLng(40.4153, -3.7074),
    infoWindow: InfoWindow(title: 'Plaza Mayor'),
  ),
  const Marker(
    markerId: MarkerId('lugar3'),
    position: LatLng(40.4194, -3.6927),
    infoWindow: InfoWindow(title: 'Museo del Prado'),
  ),
};
```

## 3.10. Mover la cámara mediante programación
Para controlar la cámara necesitamos un GoogleMapController.

Ejemplo de una variable que podemos declarar en un StatefulWidget:
```dart
GoogleMapController? mapController;
```

Cuando se crea el mapa recibimos el controlador:
```dart
void onMapCreated(GoogleMapController controller) {
  mapController = controller;
}
```

Podemos mover la cámara mediante `animateCamera()`:
```dart
Future<void> goToMadrid() async {
  await mapController?.animateCamera(
    CameraUpdate.newLatLngZoom(
      const LatLng(40.4168, -3.7038),
      15,
    ),
  );
}
```

En el widget GoogleMap conectamos el evento:
```dart
GoogleMap(
  initialCameraPosition: const CameraPosition(
    target: LatLng(40.4168, -3.7038),
    zoom: 12,
  ),
  onMapCreated: onMapCreated,
)
```

## 3.11. Liberar recursos
Si utilizamos un controlador, debemos gestionar su ciclo de vida correctamente.

En un `StatefulWidget` podemos liberar el controlador cuando se destruye el estado:
```dart
@override
void dispose() {
  mapController?.dispose();
  super.dispose();
}
```

## 3.12. Actividades
**Actividad 1. Mi primer mapa**
Crea una pantalla que muestre un mapa centrado en tu localidad.

**Actividad 2. Marcadores**
Añade tres marcadores de lugares conocidos.

Cada marcador debe tener un título y una descripción.

**Actividad 3. Cambiar el zoom**
Añade dos botones para acercar y alejar el mapa.

**Actividad 4. Navegar entre lugares**
Crea varios botones que permitan mover la cámara a diferentes marcadores.

**Actividad 5. Configuración**
Documenta los pasos que has seguido para crear y restringir la clave de Google Maps.
