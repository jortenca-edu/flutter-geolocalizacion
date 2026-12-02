# Geolocalización y sensores en Flutter

Material didáctico para **2.º de Desarrollo de Aplicaciones Multiplataforma (DAM)**, del módulo **Programación Multimedia y Dispositivos Móviles**.

En este GitBook aprenderás a utilizar los sensores de un dispositivo móvil, obtener su ubicación geográfica e integrarla en un mapa mediante Google Maps.

## Objetivos de aprendizaje

Al finalizar estas unidades serás capaz de:

- Comprender los fundamentos de la geolocalización.
- Identificar los sensores más habituales de un dispositivo móvil.
- Obtener datos de sensores utilizando `sensors_plus`.
- Integrar mapas de Google en una aplicación Flutter.
- Solicitar y gestionar permisos de ubicación.
- Obtener la posición actual del dispositivo con `geolocator`.
- Mostrar la ubicación del usuario mediante marcadores.
- Realizar un seguimiento de la posición en tiempo real.
- Aplicar buenas prácticas de privacidad, rendimiento y gestión de errores.

## Tecnologías y paquetes utilizados

| Tecnología | Finalidad |
|---|---|
| Flutter | Desarrollo de la aplicación móvil |
| Dart | Lenguaje de programación |
| `sensors_plus` | Lectura de sensores |
| `geolocator` | Obtención y seguimiento de la ubicación |
| `google_maps_flutter` | Integración de Google Maps |

## Requisitos previos

Para seguir los ejemplos necesitas:

- Tener Flutter y Dart instalados.
- Conocer los fundamentos de programación en Dart.
- Conocer los widgets básicos de Flutter.
- Disponer de Android Studio o Xcode.
- Tener acceso a un dispositivo físico o emulador.
- Crear una clave de Google Maps Platform para las prácticas con mapas.

## Instalación de los paquetes

Desde el directorio del proyecto Flutter ejecuta:

```bash
flutter pub add sensors_plus
flutter pub add geolocator
flutter pub add google_maps_flutter
```

## Cómo utilizar este material

Se recomienda estudiar las unidades en orden y realizar las actividades propuestas al finalizar cada una.

Los ejemplos de código son didácticos y pueden necesitar pequeños ajustes según las versiones de Flutter, Dart y los paquetes instalados.

> **Importante:** la ubicación geográfica es un dato personal. Las aplicaciones deben solicitar únicamente los permisos necesarios, explicar su finalidad y evitar almacenar o compartir posiciones sin justificación.