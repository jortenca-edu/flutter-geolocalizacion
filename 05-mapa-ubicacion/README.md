# 5. Mostrar la ubicación en un mapa

## 5.1. Introducción

En las unidades anteriores hemos aprendido a:

- Mostrar mapas mediante `google_maps_flutter`.
- Obtener coordenadas con `geolocator`.
- Gestionar los permisos de ubicación.

Ahora vamos a combinar ambos paquetes.

El objetivo será crear una pantalla que muestre un mapa y permita centrarlo en la ubicación actual del usuario.

## 5.2. Funcionamiento

La aplicación realizará las siguientes operaciones:

1. Mostrará un mapa centrado inicialmente en Madrid.
2. El usuario pulsará el botón «Localizarme».
3. La aplicación comprobará los permisos.
4. Obtendrá la posición actual.
5. Añadirá un marcador en el mapa.
6. Moverá la cámara hasta la posición obtenida.

## 5.3. Código completo

Creamos una pantalla denominada `MyLocationPage`.

```dart
import 'package:flutter/material.dart';
import 'package:geolocator/geolocator.dart';
import 'package:google_maps_flutter/google_maps_flutter.dart';

class MyLocationPage extends StatefulWidget {
  const MyLocationPage({super.key});

  @override
  State<MyLocationPage> createState() => _MyLocationPageState();
}

class _MyLocationPageState extends State<MyLocationPage> {

  GoogleMapController? mapController;

  Position? position;

  bool loading = false;

  String? error;

  Future<Position> determinePosition() async {

    bool serviceEnabled =
        await Geolocator.isLocationServiceEnabled();

    if (!serviceEnabled) {
      throw Exception(
        'Activa los servicios de ubicación',
      );
    }

    LocationPermission permission =
        await Geolocator.checkPermission();

    if (permission == LocationPermission.denied) {
      permission = await Geolocator.requestPermission();
    }

    if (permission == LocationPermission.denied) {
      throw Exception(
        'No se ha concedido el permiso',
      );
    }

    if (permission == LocationPermission.deniedForever) {
      throw Exception(
        'Permiso denegado permanentemente. '
        'Revisa los ajustes de la aplicación.',
      );
    }

    return await Geolocator.getCurrentPosition();
  }

  Future<void> locateMe() async {

    setState(() {
      loading = true;
      error = null;
    });

    try {

      Position newPosition = await determinePosition();

      if (!mounted) return;

      setState(() {
        position = newPosition;
      });

      LatLng target = LatLng(
        newPosition.latitude,
        newPosition.longitude,
      );

      await mapController?.animateCamera(
        CameraUpdate.newLatLngZoom(
          target,
          16,
        ),
      );

    } catch (e) {

      if (!mounted) return;

      setState(() {
        error = e.toString();
      });

    } finally {

      if (mounted) {
        setState(() {
          loading = false;
        });
      }
    }
  }

  @override
  Widget build(BuildContext context) {

    final LatLng initialTarget = position == null
        ? const LatLng(40.4168, -3.7038)
        : LatLng(
            position!.latitude,
            position!.longitude,
          );

    final Set<Marker> markers = {
      if (position != null)
        Marker(
          markerId: const MarkerId('my-location'),
          position: initialTarget,
          infoWindow: const InfoWindow(
            title: 'Mi ubicación',
          ),
        ),
    };

    return Scaffold(
      appBar: AppBar(
        title: const Text('Mi ubicación'),
      ),
      body: Column(
        children: [

          Expanded(
            child: GoogleMap(
              initialCameraPosition: CameraPosition(
                target: initialTarget,
                zoom: 12,
              ),
              onMapCreated: (controller) {
                mapController = controller;
              },
              markers: markers,
              myLocationEnabled: false,
            ),
          ),

          if (position != null)
            Padding(
              padding: const EdgeInsets.all(8),
              child: Text(
                'Latitud: ${position!.latitude}\n'
                'Longitud: ${position!.longitude}\n'
                'Precisión: ${position!.accuracy} metros',
              ),
            ),

          if (error != null)
            Padding(
              padding: const EdgeInsets.all(8),
              child: Text(
                error!,
                style: const TextStyle(
                  color: Colors.red,
                ),
              ),
            ),

          Padding(
            padding: const EdgeInsets.all(12),
            child: SizedBox(
              width: double.infinity,
              child: ElevatedButton(
                onPressed: loading ? null : locateMe,
                child: Text(
                  loading
                      ? 'Localizando...'
                      : 'Localizarme',
                ),
              ),
            ),
          ),
        ],
      ),
    );
  }

  @override
  void dispose() {
    mapController?.dispose();
    super.dispose();
  }
}
```

## 5.4. Explicación del código
**GoogleMapController**
Nos permite controlar el mapa mediante programación.

Lo utilizamos para mover la cámara cuando obtenemos una nueva posición.

**Position**
Almacena la información geográfica obtenida mediante geolocator.

**LatLng**
Convierte las coordenadas de Position al formato utilizado por Google Maps.
```dart
LatLng(
  position.latitude,
  position.longitude,
)
```

**Marker**
Representa la posición del usuario en el mapa.

**animateCamera()**
Permite mover la cámara hasta una coordenada.
```dart
await mapController?.animateCamera(
  CameraUpdate.newLatLngZoom(
    target,
    16,
  ),
);
```

**mounted**
La propiedad mounted permite comprobar si el widget sigue formando parte del árbol de widgets.

Es importante cuando realizamos operaciones asíncronas que pueden finalizar después de abandonar una pantalla.

**try, catch y finally**
Utilizamos estas estructuras para controlar errores y garantizar que el estado de carga se restablece.

## 5.5. El indicador de ubicación de Google Maps
Google Maps dispone de una opción para mostrar un indicador de ubicación:
```dart
myLocationEnabled: true,
```

Para utilizarla correctamente debemos asegurarnos de que los permisos están concedidos.

En el ejemplo anterior hemos utilizado un marcador propio para comprender cómo se representa una posición obtenida mediante geolocator.

## 5.6. Actividades
**Actividad 1. Mi ubicación**
Ejecuta el ejemplo en un dispositivo y comprueba que el mapa se centra en tu posición.

**Actividad 2. Cambiar el centro inicial**
Modifica la coordenada inicial para mostrar otra ciudad.

**Actividad 3. Mostrar coordenadas**
Añade un panel debajo del mapa que muestre latitud, longitud y precisión.

**Actividad 4. Volver a mi ubicación**
Añade un botón que permita volver a centrar el mapa en la última posición obtenida.

**Actividad 5. Gestión de errores**
Prueba la aplicación sin conceder permisos y comprueba que los mensajes son comprensibles.