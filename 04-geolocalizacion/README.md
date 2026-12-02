
---

## 8. Unidad 4: Obtener la ubicación con `geolocator`

Ruta: `04-geolocalizacion/README.md`

```markdown
# 4. Obtener la ubicación con geolocator

## 4.1. Introducción

En esta unidad aprenderemos a obtener la ubicación geográfica del dispositivo móvil.

Utilizaremos el paquete `geolocator`.

Este paquete permite:

- Comprobar si el servicio de ubicación está activo.
- Consultar el estado de los permisos.
- Solicitar permisos al usuario.
- Obtener la posición actual.
- Recibir actualizaciones de posición.

Documentación:

https://pub.dev/packages/geolocator

## 4.2. Instalación

Ejecutamos:

```bash
flutter pub add geolocator
```

Importamos el paquete:
```dart
import 'package:geolocator/geolocator.dart';
```

## 4.3. Permisos en Android
Android necesita que declaremos los permisos de ubicación en el archivo:

`android/app/src/main/AndroidManifest.xml`

Para obtener la ubicación mientras se utiliza la aplicación podemos declarar:
```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

Estos permisos permiten solicitar ubicación aproximada y precisa.

La aplicación debe gestionar los casos en los que el usuario solo concede ubicación aproximada.

No debemos solicitar permisos de ubicación en segundo plano si nuestra aplicación no los necesita.

Consulta la documentación del paquete y de Android para conocer los requisitos adicionales de cada versión.

## 4.4. Permisos en iOS
En iOS debemos indicar por qué necesitamos acceder a la ubicación.

En el archivo:

`ios/Runner/Info.plist`

Añadimos una descripción como la siguiente:
```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>Usamos tu ubicación para mostrar tu posición en el mapa.</string>
```

El mensaje debe explicar el uso real que hace la aplicación de la ubicación.

## 4.5. Comprobar si el servicio de ubicación está activo
Antes de obtener una posición debemos comprobar que los servicios de ubicación están activados.
```dart
bool serviceEnabled =
    await Geolocator.isLocationServiceEnabled();

if (!serviceEnabled) {
  print('El servicio de ubicación está desactivado');
}
```

Es importante diferenciar entre tener permiso y tener activado el servicio de ubicación.

Son dos comprobaciones distintas.

## 4.6. Comprobar los permisos
Podemos consultar el estado del permiso:
```dart
LocationPermission permission =
    await Geolocator.checkPermission();
```

Los estados más importantes son:
| Estado	 | Significado |
| --- | --- |
| denied	 | El permiso está denegado |
| deniedForever	 | El permiso está denegado permanentemente |
| whileInUse	 | Permiso concedido mientras se utiliza la aplicación |
| always	 | Permiso concedido para uso permanente, cuando la plataforma lo permite |

Los estados disponibles pueden depender de la plataforma.

## 4.7. Solicitar permisos
Si el permiso está denegado, podemos solicitarlo:
```dart
LocationPermission permission =
    await Geolocator.checkPermission();

if (permission == LocationPermission.denied) {
  permission = await Geolocator.requestPermission();
}
```

Si el usuario deniega el permiso, debemos informar de que no podemos realizar la operación.

Si lo deniega permanentemente, puede ser necesario que lo active desde los ajustes del dispositivo.

## 4.8. Obtener la ubicación actual
Una vez comprobado el servicio y gestionados los permisos, podemos obtener la posición:
```dart
Position position =
    await Geolocator.getCurrentPosition();

print('Latitud: ${position.latitude}');
print('Longitud: ${position.longitude}');
print('Precisión: ${position.accuracy}');
```

El objeto Position contiene información sobre la posición obtenida.

Entre sus propiedades encontramos:
| Propiedad	 | Información |
| --- | --- |
| latitude	 | Latitud |
| longitude	 | Longitud |
| accuracy	 | Precisión estimada en metros |
| altitude	 | Altitud |
| speed	 | Velocidad |
| heading	 | Dirección del movimiento |
| timestamp	 | Fecha y hora de la posición |

## 4.9. Función completa para obtener la ubicación
Vamos a crear una función que comprueba el servicio y los permisos antes de obtener la posición.
import 'package:geolocator/geolocator.dart';
```dart
Future<Position> determinePosition() async {

  bool serviceEnabled =
      await Geolocator.isLocationServiceEnabled();

  if (!serviceEnabled) {
    throw Exception(
      'El servicio de ubicación está desactivado',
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
      'El permiso está denegado permanentemente',
    );
  }

  return await Geolocator.getCurrentPosition();
}
```

Podemos utilizarla desde cualquier función asíncrona:
```dart
Future<void> getLocation() async {
  try {
    Position position = await determinePosition();

    print('Latitud: ${position.latitude}');
    print('Longitud: ${position.longitude}');

  } catch (e) {
    print('Error: $e');
  }
}
```

## 4.10. Precisión y privacidad
Debemos tener en cuenta:
- La ubicación puede ser aproximada.
- La obtención de una posición puede tardar.
- El usuario puede denegar los permisos.
- El servicio de ubicación puede estar desactivado.
- No debemos registrar coordenadas personales en los logs de producción.
- Debemos explicar si la posición se almacena o se envía a un servidor.

## 4.11. Actividades
**Actividad 1. Obtener coordenadas**
Crea una aplicación con un botón que obtenga la ubicación actual.

Muestra la latitud y la longitud.

**Actividad 2. Mostrar precisión**
Añade la precisión estimada en metros.

**Actividad 3. Gestionar permisos**
Prueba los siguientes casos:
- Permiso concedido.
- Permiso denegado.
- Permiso denegado permanentemente.
- Servicio de ubicación desactivado.

**Actividad 4. Mensajes de error**
Diseña una interfaz que muestre mensajes diferentes según el problema detectado.

**Actividad 5. Investigación**
Explica la diferencia entre ubicación aproximada y ubicación precisa.