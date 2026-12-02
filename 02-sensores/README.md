# 2. Lectura de sensores con sensors_plus

## 2.1. Introducción

Los dispositivos móviles incorporan sensores que permiten detectar movimientos, cambios de orientación y otras magnitudes físicas.

Flutter permite acceder a estos sensores mediante paquetes especializados.

En esta unidad utilizaremos `sensors_plus`.

Documentación:

[https://pub.dev/packages/sensors_plus](https://pub.dev/packages/sensors_plus)

## 2.2. Principales sensores

### Acelerómetro

Mide la aceleración que experimenta el dispositivo en tres ejes:

- X: movimiento horizontal.
- Y: movimiento vertical.
- Z: movimiento perpendicular a la pantalla.

Sus valores pueden cambiar cuando movemos o inclinamos el teléfono.

### Giroscopio

Mide la velocidad angular del dispositivo alrededor de los tres ejes.

Se utiliza para detectar giros y cambios de orientación.

### Magnetómetro

Mide el campo magnético que rodea al dispositivo.

Puede utilizarse para estimar la orientación respecto al campo magnético terrestre.

## 2.3. Instalación

Ejecutamos:

```bash
flutter pub add sensors_plus
```

Importamos el paquete:
```dart
import 'package:sensors_plus/sensors_plus.dart';
```

## 2.4. ¿Qué es un Stream?
Los sensores generan datos continuamente.

Por ejemplo, el acelerómetro puede producir nuevas lecturas muchas veces por segundo.

En Dart podemos recibir estos datos mediante un `Stream`.

Un `Stream` representa una secuencia de eventos que llegan a lo largo del tiempo.

Para recibir los datos utilizamos el método `listen()`.

## 2.5. Ejemplo: leer el acelerómetro
Creamos una pantalla que muestra los valores del acelerómetro.

```dart
import 'dart:async';

import 'package:flutter/material.dart';
import 'package:sensors_plus/sensors_plus.dart';

class SensorPage extends StatefulWidget {
  const SensorPage({super.key});

  @override
  State<SensorPage> createState() => _SensorPageState();
}

class _SensorPageState extends State<SensorPage> {
  StreamSubscription<AccelerometerEvent>? subscription;

  String reading = 'Esperando datos...';

  @override
  void initState() {
    super.initState();

    subscription = accelerometerEventStream().listen(
      (event) {
        if (!mounted) return;

        setState(() {
          reading = '''
X: ${event.x.toStringAsFixed(2)}
Y: ${event.y.toStringAsFixed(2)}
Z: ${event.z.toStringAsFixed(2)}
''';
        });
      },
      onError: (error) {
        if (!mounted) return;

        setState(() {
          reading = 'Error: $error';
        });
      },
    );
  }

  @override
  void dispose() {
    subscription?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Acelerómetro'),
      ),
      body: Center(
        child: Text(
          reading,
          style: const TextStyle(fontSize: 24),
        ),
      ),
    );
  }
}
```

## 2.6. Explicación del código
**StreamSubscription**
La variable:
```dart
StreamSubscription<AccelerometerEvent>? subscription;
```

almacena la suscripción al flujo de datos del sensor.

Nos permite controlar la escucha y detenerla cuando sea necesario.

**initState()**
El método `initState()` se ejecuta cuando se crea el estado del widget.

En este método iniciamos la escucha del acelerómetro.

**listen()**
El método `listen()` recibe una función que se ejecuta cada vez que llega una nueva lectura.

**setState()**
Utilizamos `setState()` para actualizar los valores que aparecen en pantalla.

**dispose()**
Cuando abandonamos la pantalla debemos cancelar la suscripción:

```dart
@override
void dispose() {
  subscription?.cancel();
  super.dispose();
}
```

Esto evita mantener una escucha innecesaria y consumir recursos.

## 2.7. Leer el giroscopio
Podemos obtener los datos del giroscopio de una forma similar:
```dart
gyroscopeEventStream().listen((event) {
  print('X: ${event.x}');
  print('Y: ${event.y}');
  print('Z: ${event.z}');
});
```

En una aplicación real también debemos almacenar y cancelar esta suscripción.

## 2.8. Leer el magnetómetro
Para recibir datos del magnetómetro:
```dart
magnetometerEventStream().listen((event) {
  print('X: ${event.x}');
  print('Y: ${event.y}');
  print('Z: ${event.z}');
});
```

Los valores permiten conocer el campo magnético detectado en cada eje.

## 2.9. Consumo de batería
Los sensores pueden generar muchos eventos por segundo.

Una aplicación debe evitar realizar operaciones costosas en cada lectura.

Algunas recomendaciones:
- No actualizar la interfaz más veces de las necesarias.
- Cancelar las suscripciones cuando no se utilicen.
- Utilizar una frecuencia adecuada para la funcionalidad.
- Evitar mantener sensores activos en pantallas que ya no están visibles.

## 2.10. Actividades

**Actividad 1. Mostrar el acelerómetro**
Crea una aplicación que muestre los valores X, Y y Z del acelerómetro.

Los valores deben actualizarse automáticamente.

**Actividad 2. Leer el giroscopio**
Añade una segunda pantalla que muestre los valores del giroscopio.

**Actividad 3. Iniciar y detener sensores**
Añade dos botones:
- Iniciar lectura.
- Detener lectura.
Comprueba que al detener la lectura los valores dejan de actualizarse.

**Actividad 4. Comparar sensores**
Mueve e inclina el dispositivo y observa los cambios en el acelerómetro y el giroscopio.

Explica qué diferencias encuentras.

**Actividad 5. Investigación**
Investiga qué otros sensores pueden incorporar los teléfonos móviles y explica para qué se utilizan.
