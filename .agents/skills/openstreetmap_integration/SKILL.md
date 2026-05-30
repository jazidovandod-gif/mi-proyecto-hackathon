---
name: openstreetmap_integration
description: Instrucciones sobre cómo integrar y utilizar OpenStreetMap (OSM) tanto en el frontend web (React) como en el backend/agentes (MCP) para el proyecto de ruteo logístico de Industrias Venado.
---

# Integración de OpenStreetMap (OSM)

Esta habilidad proporciona directrices sobre cómo implementar funcionalidades geoespaciales gratuitas utilizando OpenStreetMap, reemplazando a alternativas de pago como Google Maps.

## 1. Integración en el Frontend (React / Interfaz Web)
Para mostrar mapas interactivos a los supervisores y reponedores, utilizamos la combinación de `react-leaflet` y `leaflet`.

### Dependencias requeridas:
```bash
npm install leaflet react-leaflet
```

### Reglas de implementación:
- **Siempre importar el CSS:** Asegúrate de importar `import 'leaflet/dist/leaflet.css'` en el componente que renderiza el mapa. Sin esto, el mapa se verá completamente roto.
- **Tiles de OSM:** Utiliza el TileLayer estándar y gratuito de OSM:
  ```jsx
  <TileLayer
    url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
    attribution='&copy; OpenStreetMap contributors'
  />
  ```
- **Marcadores y Base de Datos:** Los datos de ubicación (`location`) provenientes de tu base de datos en Supabase (campo PostGIS) deben ser mapeados a la propiedad `position={[latitud, longitud]}` del componente `<Marker>`.

## 2. Integración para Agentes (OpenStreetMap MCP)
Para operaciones internas de IA y backend sin interfaz, se debe utilizar el servidor MCP (`open-streetmap-mcp`).

### Casos de uso habilitados:
1. **Geocodificación:** Convertir nombres de barrios o mercados en La Paz a coordenadas de latitud/longitud exactas.
2. **Cálculo de Rutas (Routing):** Solicitar al MCP las direcciones, distancias reales en calles, o el tiempo estimado entre múltiples Puntos de Venta (PDVs) para mejorar el algoritmo de ruteo en Supabase.
3. **Validación Geoespacial:** Verificar si dos coordenadas ingresadas corresponden a zonas accesibles por los reponedores.

## 3. Mejores Prácticas del Proyecto
- **Evitar saturación:** No abusar de las peticiones al Tile Server público de OSM. Si hay cientos de PDVs en pantalla para la vista del supervisor, se debe implementar *clustering* (agrupamiento de marcadores).
- **Validación de datos:** Validar siempre que las coordenadas extraídas de la base de datos Supabase no sean nulas o inválidas antes de intentar pintarlas en `react-leaflet` para evitar crasheos de la app.
