# Mapas y Localización

SpotPark integra **Google Maps SDK para Android** como su componente principal de visualización geográfica. La actividad central de la aplicación, `MapaActivity`, presenta al usuario un mapa interactivo donde puede ver su ubicación en tiempo real, los parqueaderos disponibles y trazar rutas hacia ellos.

## Tecnologías utilizadas

| Componente | Uso |
|---|---|
| **Google Maps SDK** | Renderizado del mapa, marcadores y polylines |
| **FusedLocationProviderClient** | Obtención eficiente de la ubicación del usuario |
| **LocationRequest / LocationCallback** | Actualizaciones de ubicación en tiempo real |
| **Geocoder** | Conversión de direcciones de texto a coordenadas |
| **Google Directions API** | Cálculo de rutas entre dos puntos |

## Configuración del proyecto

### API Key

El proyecto utiliza una API Key de Google Cloud Platform habilitada para los siguientes servicios:

- Maps SDK for Android
- Directions API
- Geocoding API

La clave se declara en el archivo `AndroidManifest.xml` mediante `<meta-data>`.

### Dependencias relevantes

- `com.google.android.gms:play-services-maps`
- `com.google.android.gms:play-services-location`
- `com.google.android.material:material` (BottomSheet)

### Permisos declarados

En `AndroidManifest.xml`:

- `android.permission.ACCESS_FINE_LOCATION`
- `android.permission.INTERNET`

## Inicialización del mapa

`MapaActivity` implementa la interfaz `OnMapReadyCallback`, lo que permite que el mapa se inicialice de forma asíncrona mediante un `SupportMapFragment`. El método `onMapReady` se ejecuta cuando el mapa está listo para recibir interacciones:

\```kotlin
override fun onMapReady(googleMap: GoogleMap) {
    mapa = googleMap
    mapa.uiSettings.isZoomControlsEnabled = true
    mapa.uiSettings.isMyLocationButtonEnabled = true

    val javeriana = LatLng(4.6280, -74.0641)
    mapa.moveCamera(CameraUpdateFactory.newLatLngZoom(javeriana, 15f))

    val parqueaderoJaveriana = LatLng(4.6275, -74.0650)
    val parqueaderoMarly = LatLng(4.6310, -74.0665)
    mapa.addMarker(MarkerOptions().position(parqueaderoJaveriana).title("Parqueadero Javeriana"))
    mapa.addMarker(MarkerOptions().position(parqueaderoMarly).title("Parqueadero Marly"))
    
    // ...
}
\```

Al iniciar la actividad, el mapa se centra en la zona de la **Pontificia Universidad Javeriana** y muestra dos marcadores precargados con parqueaderos cercanos: **Parqueadero Javeriana** y **Parqueadero Marly**.

## Localización del usuario

### Permisos en tiempo de ejecución

Antes de acceder al GPS, la aplicación solicita el permiso `ACCESS_FINE_LOCATION` siguiendo el modelo de permisos de Android 6+:

\```kotlin
private fun pedirPermisoYUbicar() {
    if (ContextCompat.checkSelfPermission(
            this, Manifest.permission.ACCESS_FINE_LOCATION
        ) == PackageManager.PERMISSION_GRANTED
    ) {
        activarUbicacion()
    } else {
        ActivityCompat.requestPermissions(
            this,
            arrayOf(Manifest.permission.ACCESS_FINE_LOCATION),
            CODIGO_PERMISO
        )
    }
}
\```

Si el usuario rechaza el permiso, se le notifica con un Toast y la funcionalidad de ubicación queda deshabilitada hasta que lo conceda.

### Obtención de ubicación en tiempo real

Una vez concedido el permiso, se utiliza `FusedLocationProviderClient` con un `LocationRequest` configurado en alta precisión y actualizaciones cada 3 segundos:

\```kotlin
val solicitud = LocationRequest.Builder(Priority.PRIORITY_HIGH_ACCURACY, 3000).build()
val callback = object : LocationCallback() {
    override fun onLocationResult(resultado: LocationResult) {
        resultado.lastLocation?.let { ubicacion ->
            val punto = LatLng(ubicacion.latitude, ubicacion.longitude)
            ubicacionActual = punto
            listaPuntos.add(punto)
            // ...
        }
    }
}
clienteUbicacion.requestLocationUpdates(solicitud, callback, mainLooper)
\```

Cada actualización se almacena en `listaPuntos`, lo que permite construir una **polyline verde** que rastrea visualmente el desplazamiento del usuario sobre el mapa, similar a apps como Strava.

### Visualización del rastro de movimiento

Cada vez que el usuario se mueve, se dibuja una línea verde sobre el mapa conectando los puntos por los que ha pasado:

\```kotlin
if (listaPuntos.size > 1 && !mostrandoRuta) {
    mapa.addPolyline(
        PolylineOptions()
            .addAll(listaPuntos)
            .color(android.graphics.Color.GREEN)
            .width(8f)
    )
}
\```

Esta polyline solo se actualiza cuando el usuario **no está visualizando una ruta**, para evitar que el rastro de movimiento se confunda con la ruta calculada por la API de Directions.

## Búsqueda de direcciones (Geocoder)

La pantalla del mapa incluye un **BottomSheet estilo Waze** con un campo de búsqueda donde el usuario puede ingresar una dirección en texto plano (ej: "Universidad Javeriana", "Parque de la 93"). La búsqueda se ejecuta al presionar la tecla de acción del teclado:

\```kotlin
etBuscarDireccion.setOnEditorActionListener { _, actionId, event ->
    if (actionId == EditorInfo.IME_ACTION_SEARCH ||
        event?.keyCode == KeyEvent.KEYCODE_ENTER) {
        manejarNuevaRuta(etBuscarDireccion.text.toString(), null)
        true
    } else false
}
\```

El método `buscarDireccionYTrazar` utiliza `Geocoder` para convertir el texto a coordenadas:

\```kotlin
val geocoder = Geocoder(this, Locale.getDefault())
val resultados = geocoder.getFromLocationName(direccion, 1)
if (!resultados.isNullOrEmpty()) {
    val lugar = resultados[0]
    val destino = LatLng(lugar.latitude, lugar.longitude)
    // ...
}
\```

La operación corre en un hilo aparte (`Thread`) para no bloquear la UI, y se manejan tres casos posibles:

| Caso | Manejo |
|---|---|
| Geocoder no disponible | Toast de error |
| Sin conexión (`IOException`) | "Sin conexión para buscar dirección" |
| Sin resultados | "Dirección no encontrada" |

## Marcadores interactivos

### Marcadores de parqueaderos

Los dos parqueaderos predefinidos (**Parqueadero Javeriana** y **Parqueadero Marly**) se cargan al inicializar el mapa. El usuario puede tocar sus tarjetas en el BottomSheet para iniciar una ruta hacia ellos.

### LongClick para crear marcadores

El usuario puede mantener presionado cualquier punto del mapa para crear un marcador y trazar una ruta hasta ese punto:

\```kotlin
mapa.setOnMapLongClickListener { punto ->
    manejarNuevaRuta("Punto seleccionado", punto)
}
\```

Esto resulta útil cuando el usuario quiere ir a un sitio que no tiene una dirección clara o que prefiere seleccionar visualmente sobre el mapa.

## BottomSheet estilo Waze

La interfaz de `MapaActivity` incluye un panel deslizable inspirado en **Waze**, implementado con `BottomSheetBehavior` de Material Design. El panel puede arrastrarse hacia arriba para revelar más opciones y hacia abajo para colapsarse:

\```kotlin
bottomSheetBehavior = BottomSheetBehavior.from(bottomSheet)
bottomSheetBehavior.peekHeight = 120
bottomSheetBehavior.state = BottomSheetBehavior.STATE_COLLAPSED
\```

Dentro del BottomSheet se encuentran:

- Buscador de direcciones
- Tarjetas de parqueaderos cercanos
- Botón para recentrar en la ubicación actual
- Botón de notificaciones
- Acceso a búsqueda por voz

## Archivos relacionados

- `MapaActivity.kt` — Lógica del mapa, ubicación y marcadores
- `res/layout/activity_mapa.xml` — Layout del mapa y BottomSheet
- `AndroidManifest.xml` — API Key y permisos
- `build.gradle.kts` — Dependencias de Maps y Location