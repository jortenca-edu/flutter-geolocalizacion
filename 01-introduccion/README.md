# 1. Introducción a la geolocalización

## 1.1. ¿Qué es la geolocalización?

La geolocalización es el proceso mediante el cual se determina la posición geográfica de un dispositivo.

Los teléfonos móviles pueden utilizar diferentes tecnologías para calcular su ubicación:

- **GPS/GNSS:** utiliza señales procedentes de satélites.
- **Wi-Fi:** permite estimar la posición mediante redes inalámbricas cercanas.
- **Red móvil:** utiliza información de las antenas de telefonía.
- **Sensores internos:** aportan información sobre el movimiento y la orientación del dispositivo.

En muchos casos, el sistema operativo combina varias fuentes para proporcionar una ubicación más precisa.

La precisión depende de las condiciones del entorno. Por ejemplo, en interiores la señal GPS puede ser débil.

## 1.2. Coordenadas geográficas

La posición de un punto sobre la superficie terrestre suele representarse mediante dos valores:

### Latitud

Indica la posición de un punto al norte o al sur del ecuador.

Sus valores están comprendidos entre -90 y 90 grados.

### Longitud

Indica la posición de un punto al este o al oeste del meridiano de Greenwich.

Sus valores están comprendidos entre -180 y 180 grados.

Una coordenada puede representarse así:

```dart
const latitude = 40.4168;
const longitude = -3.7038;
```
Estos valores corresponden aproximadamente a Madrid.

En Google Maps para Flutter utilizaremos el tipo LatLng:
`const position = LatLng(40.4168, -3.7038);`

Es importante recordar que el orden es siempre:
1. Latitud.
2. Longitud.

## 1.3. Sensores y geolocalización
No debemos confundir los sensores de movimiento con los sistemas de geolocalización.

Los sensores proporcionan información sobre el comportamiento físico del dispositivo.

Los más habituales son:
| Sensor | Información proporcionada |
|---|---|
| Acelerómetro | Aceleración en los ejes X, Y y Z |
| Giroscopio | Velocidad angular |
| Magnetómetro | Campo magnético |
| GPS | Posición geográfica |

El acelerómetro, el giroscopio y el magnetómetro pueden ayudar a interpretar el movimiento y la orientación, pero no sustituyen al sistema de localización.

## 1.4. Paquetes de Flutter que utilizaremos
Para trabajar con sensores y geolocalización utilizaremos tres paquetes.

**sensors_plus**
Permite acceder a los sensores disponibles en el dispositivo.

Documentación:

[https://pub.dev/packages/sensors_plus](https://pub.dev/packages/sensors_plus)

**geolocator**
Permite obtener la ubicación actual, comprobar permisos y recibir actualizaciones de posición.

Documentación:

[https://pub.dev/packages/geolocator](https://pub.dev/packages/geolocator)

**google_maps_flutter**
Permite integrar mapas de Google en una aplicación Flutter.

Documentación:

[https://pub.dev/packages/google_maps_flutter](https://pub.dev/packages/google_maps_flutter)

## 1.5. Crear el proyecto Flutter
Creamos un proyecto nuevo:
```bash
flutter create explorador_lugares
```

Accedemos al directorio:
```bash
cd explorador_lugares
```

Instalamos las dependencias:
```bash
flutter pub add sensors_plus
flutter pub add geolocator
flutter pub add google_maps_flutter
```

Flutter actualizará automáticamente el archivo pubspec.yaml.

## 1.6. Flujo de trabajo de una aplicación de geolocalización
Una aplicación que muestra la ubicación del usuario suele realizar los siguientes pasos:
1. Explicar al usuario por qué necesita conocer su ubicación.
2. Comprobar si el servicio de ubicación está activado.
3. Comprobar los permisos concedidos.
4. Solicitar el permiso si es necesario.
5. Obtener la posición actual.
6. Mostrar las coordenadas o representarlas en un mapa.
7. Si se necesita seguimiento, escuchar las actualizaciones de posición.
8. Detener el seguimiento cuando deje de ser necesario.

## 1.7. Ejemplo: representar unas coordenadas
El siguiente ejemplo muestra cómo crear una coordenada utilizando LatLng.

```dart
import 'package:google_maps_flutter/google_maps_flutter.dart';

void main() {
  const madrid = LatLng(40.4168, -3.7038);

  print('Latitud: ${madrid.latitude}');
  print('Longitud: ${madrid.longitude}');
}
```

## 1.8. Comprueba lo aprendido
1. ¿Qué es la geolocalización?
2. ¿Qué diferencia existe entre latitud y longitud?
3. ¿Qué tecnologías puede utilizar un móvil para calcular su ubicación?
4. ¿Qué información proporciona un acelerómetro?
5. ¿Qué paquete utilizaremos para obtener la ubicación?
6. ¿Qué paquete utilizaremos para mostrar mapas?

## 1.9. Actividad
Busca las coordenadas geográficas de cinco lugares de tu localidad.

Para cada uno, indica:
- Nombre del lugar.
- Latitud.
- Longitud.
- Dirección aproximada.
Después, crea un pequeño programa Dart que almacene esas coordenadas en una colección.

