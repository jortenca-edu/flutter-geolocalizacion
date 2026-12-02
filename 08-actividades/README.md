# 8. Actividades y proyecto final

## 8.1. Preguntas de repaso

Responde a las siguientes cuestiones:

1. ¿Qué es la geolocalización?
2. ¿Qué diferencia hay entre latitud y longitud?
3. ¿Qué información proporciona el acelerómetro?
4. ¿Para qué se utiliza el giroscopio?
5. ¿Qué paquete de Flutter permite acceder a los sensores?
6. ¿Qué paquete permite obtener la ubicación del dispositivo?
7. ¿Qué widget utilizamos para mostrar Google Maps?
8. ¿Qué es un objeto `LatLng`?
9. ¿Para qué sirve `GoogleMapController`?
10. ¿Qué es un objeto `Position`?
11. ¿Por qué debemos solicitar permisos para acceder a la ubicación?
12. ¿Qué diferencia existe entre ubicación aproximada y precisa?
13. ¿Para qué sirve `getPositionStream()`?
14. ¿Qué función tiene `StreamSubscription.cancel()`?
15. ¿Qué consecuencias puede tener mantener activo el GPS continuamente?
16. ¿Por qué debemos restringir las claves de Google Maps?

## 8.2. Práctica guiada: Mi punto en el mapa

### Objetivo

Desarrollar una aplicación Flutter que muestre la ubicación actual del dispositivo en un mapa.

### Requisitos

La aplicación debe:

1. Mostrar un mapa centrado inicialmente en una ciudad.
2. Incluir un botón denominado «Localizarme».
3. Solicitar los permisos necesarios.
4. Obtener la posición actual.
5. Añadir un marcador en el mapa.
6. Mostrar la latitud y longitud.
7. Mostrar la precisión estimada.
8. Informar al usuario si no puede obtenerse la ubicación.

### Entrega

Se debe entregar:

- Código fuente del proyecto.
- Capturas de pantalla.
- Explicación de los permisos configurados.
- Explicación de la configuración de Google Maps.

## 8.3. Proyecto final: Explorador de lugares

### Descripción

Desarrolla una aplicación móvil denominada **Explorador de lugares**.

La aplicación permitirá al usuario consultar su ubicación actual, explorar lugares en un mapa y realizar un seguimiento de su desplazamiento mientras utiliza la aplicación.

El proyecto debe integrar los conocimientos adquiridos durante las ocho unidades.

### Requisitos funcionales

#### 1. Pantalla principal

Debe mostrar:

- Un mapa de Google.
- Un botón para localizar al usuario.
- Un botón para iniciar el seguimiento.
- Un botón para detener el seguimiento.
- Información sobre el estado de la ubicación.

#### 2. Ubicación actual

La aplicación debe:

- Comprobar si el servicio está activo.
- Solicitar los permisos necesarios.
- Obtener las coordenadas.
- Mostrar latitud y longitud.
- Mostrar la precisión estimada.

#### 3. Marcadores

El mapa debe incluir:

- Un marcador para la ubicación actual.
- Al menos tres marcadores de lugares de ejemplo.
- Una ventana informativa para cada marcador.

#### 4. Seguimiento

El usuario debe poder:

- Iniciar el seguimiento.
- Recibir nuevas posiciones.
- Actualizar el marcador.
- Detener el seguimiento.

El seguimiento se realizará mientras la funcionalidad esté activa y la pantalla lo permita. No es necesario implementar seguimiento en segundo plano.

#### 5. Uso de sensores

La aplicación debe incorporar al menos un sensor mediante `sensors_plus`.

Por ejemplo:

- Mostrar los valores del acelerómetro.
- Crear una pantalla de diagnóstico.
- Detectar cambios de inclinación del dispositivo.

### Requisitos técnicos

El proyecto debe utilizar:

- `google_maps_flutter`.
- `geolocator`.
- `sensors_plus`.

Además:

- Debe gestionar los permisos.
- Debe controlar los errores.
- Debe cancelar las suscripciones.
- Debe gestionar correctamente el ciclo de vida de los widgets.
- Debe mantener una interfaz clara.
- No debe almacenar ni compartir ubicaciones reales sin necesidad.

## 8.4. Mejoras opcionales

Para mejorar la calificación puedes implementar:

### Dibujar el recorrido

Representa mediante una `Polyline` el recorrido realizado durante una sesión.

### Borrar recorrido

Añade un botón para eliminar los puntos almacenados en memoria.

### Activar y desactivar marcadores

Permite mostrar u ocultar los marcadores de lugares.

### Distancia recorrida

Calcula una distancia aproximada a partir de las posiciones recibidas.

Explica las limitaciones de esta estimación, especialmente cuando hay errores de precisión o saltos entre posiciones.

### Información de sensores

Añade una pantalla que muestre en tiempo real los valores del acelerómetro.

## 8.5. Organización recomendada del proyecto

Una posible estructura para el código Flutter sería:

```text
lib/
│
├── main.dart
│
├── screens/
│   ├── home_page.dart
│   ├── map_page.dart
│   └── sensors_page.dart
│
├── services/
│   ├── location_service.dart
│   └── sensor_service.dart
│
└── models/
    └── place.dart
```

Esta organización permite separar:
- La interfaz de usuario.
- La lógica de geolocalización.
- La lectura de sensores.
- Los modelos de datos.
No es obligatorio utilizar exactamente esta estructura, pero sí se valorará que el código esté organizado.

## 8.6. Rúbrica de evaluación
|Criterio	|Puntuación|
|---|---|
|Integración y configuración del mapa	|2 puntos|
|Obtención de ubicación y gestión de permisos	|2 puntos|
|Marcadores y actualización de cámara	|1,5 puntos|
|Seguimiento con inicio y parada	|1,5 puntos|
|Uso de sensores con sensors_plus	|1 punto|
|Gestión de errores y ciclo de vida	|1 punto|
|Interfaz y documentación	|1 punto|
|Total	|10 puntos|

## 8.7. Entrega del proyecto
La entrega debe incluir:
1. Proyecto Flutter completo.
2. Código fuente.
3. Capturas de pantalla de las funcionalidades.
4. Documento breve explicando la arquitectura.
5. Explicación de los permisos utilizados.
6. Pruebas realizadas.
7. Problemas encontrados y soluciones aplicadas.
No incluyas claves privadas ni credenciales sin protección en el repositorio.

## 8.8. Reflexión final
Responde a estas preguntas:
1. ¿Qué diferencias has observado entre la ubicación en interiores y exteriores?
2. ¿Qué dificultades has encontrado al configurar Google Maps?
3. ¿Qué decisiones has tomado para reducir el consumo de batería?
4. ¿Qué datos personales maneja tu aplicación?
5. ¿Cómo has limitado el acceso y uso de esos datos?
6. ¿Qué mejoras incorporarías si continuases desarrollando el proyecto?

