---
name: google-maps-api-manager
description: "Manejo y uso de la API de Google Maps Platform (Maps, Routes, Places) basándose en las mejores prácticas de la documentación oficial."
---

# Google Maps Platform API Skill

Esta habilidad proporciona instrucciones, directrices y mejores prácticas para interactuar con las APIs de Google Maps Platform basándose en la documentación oficial (https://developers.google.com/maps/documentation).

## 1. Autenticación y Seguridad
- Todas las peticiones a cualquier API de Google Maps deben incluir una clave de API (API Key) válida.
- **Seguridad de la API Key**: Nunca debes exponer la clave de API sin aplicar restricciones. 
  - Para aplicaciones web: Aplica restricciones de dominio (HTTP referrers).
  - Para aplicaciones móviles: Aplica restricciones de aplicación (Android/iOS) usando el hash del certificado.
  - Para servicios backend: Aplica restricciones de direcciones IP.
- Las claves de API deben ser inyectadas a través de variables de entorno (por ejemplo, `VITE_GOOGLE_MAPS_API_KEY`, `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` o `GOOGLE_MAPS_API_KEY`) y no deben ser subidas al repositorio de código.

## 2. Productos y APIs Principales

### Maps (Mapas)
- **Maps JavaScript API**: Úsala para incrustar mapas interactivos en aplicaciones web. Requiere carga del script de Google Maps.
- **Maps Static API**: Úsala para incrustar imágenes de mapas estáticos con poco código (ideal para emails o vistas previas rápidas sin interactividad).
- **SDK de Maps para Android/iOS**: Para aplicaciones móviles nativas. Ofrecen mejor rendimiento y capacidades específicas de la plataforma.
- **Maps Embed API**: Para añadir un mapa interactivo simple con un `iframe`. Útil para mostrar una única ubicación sin escribir código JavaScript complejo.

### Routes (Rutas)
- **Directions API**: Para obtener indicaciones de navegación paso a paso entre múltiples ubicaciones (conducir, caminar, andar en bicicleta, transporte público).
- **Distance Matrix API**: Para calcular el tiempo de viaje y la distancia para múltiples orígenes y destinos (ideal para calcular estimaciones de entrega o tiempo de viaje en bloque).
- **Routes API**: La versión más moderna y recomendada para cálculos de rutas y matrices, que ofrece mayor control y características más actualizadas.

### Places (Lugares)
- **Places API**: Para buscar lugares, implementar autocompletado de direcciones y obtener detalles detallados de lugares (fotos, reseñas, horarios de apertura).
  - *Nota*: Al usar la Places API, es **crítico** especificar solo los campos (`fields`) que necesitas para evitar sobrecargos en la facturación.
- **Geocoding API**: Para convertir direcciones físicas a coordenadas geográficas (latitud/longitud) y viceversa (Geocoding Inverso). Útil para ubicar en un mapa direcciones escritas por el usuario.

## 3. Mejores Prácticas de Implementación

- **Carga Asíncrona (Maps JavaScript API)**: 
  Carga el script de Google Maps de forma asíncrona usando `async defer` y estableciendo un parámetro `callback` para inicializar el mapa. Esto mejora el rendimiento de carga inicial de la página.
- **Manejo de Errores**: 
  Siempre maneja las respuestas de estado de la API. Verifica los códigos de estado como `OK`, `ZERO_RESULTS`, `OVER_QUERY_LIMIT`, `REQUEST_DENIED`, etc.
- **Optimización de Costos**:
  - Restringe el uso de la API Key.
  - Almacena en caché temporalmente los resultados de peticiones frecuentes según lo permitido por los Términos de Servicio (TOS) de Google Maps (por ejemplo, las coordenadas de latitud/longitud del Geocoding pueden almacenarse temporalmente para mejorar el rendimiento).
  - Limita el autocompletado a regiones o componentes específicos si es posible.
- **Límites de Cuota y Reintentos (Rate Limiting)**: 
  Implementa reintentos con retraso exponencial (exponential backoff) para manejar errores transitorios o errores de `OVER_QUERY_LIMIT`.
- **Identificadores de Lugares (Place IDs)**:
  Utiliza los `place_id` para referenciar de forma única ubicaciones en lugar de usar cadenas de texto con la dirección. Los `place_id` pueden guardarse en tu base de datos y utilizarse posteriormente para obtener los datos actualizados del lugar.

## 4. Ejemplos de Flujos Comunes

### Inicialización de Mapa Interactivo (JavaScript)
```javascript
// Asegúrate de incluir el script:
// <script async defer src="https://maps.googleapis.com/maps/api/js?key=TU_API_KEY&callback=initMap"></script>

let map;
function initMap() {
  map = new google.maps.Map(document.getElementById("map"), {
    center: { lat: -34.397, lng: 150.644 },
    zoom: 8,
  });
}
```

### Consumo desde Backend (Node.js/Python)
Para llamadas REST desde un servidor, usa el cliente oficial de Google Maps Services o haz llamadas seguras de servidor a servidor. Ejemplo de Geocoding (usando `fetch` o `axios` en JS):
```javascript
const response = await fetch(`https://maps.googleapis.com/maps/api/geocode/json?address=${encodeURIComponent('1600 Amphitheatre Parkway, Mountain View, CA')}&key=${process.env.GOOGLE_MAPS_API_KEY}`);
const data = await response.json();
if (data.status === 'OK') {
  const location = data.results[0].geometry.location;
  // { lat: ..., lng: ... }
}
```
