# 🌋 Terremotos App — Monitoreo de Sismos en Colombia

Aplicación web **estática y auto-contenida** para visualizar en tiempo real los sismos registrados por el **Servicio Geológico Colombiano (SGC)**, con mapa interactivo, lista filtrable y alertas de sismos fuertes.

**Live:** [`sismos-co.vercel.app`](https://sismos-co.vercel.app)

---

## ✨ Funcionalidades

- **Mapa interactivo** (Leaflet, tema oscuro) con marcadores por magnitud:
  - 🟦 < 3.0 · 🟨 3.0–3.9 · 🟧 4.0–4.9 · 🟥 ≥ 5.0
- **Lista cronológica** de sismos con magnitud, lugar, fecha, profundidad y si fue sentido.
- **Filtros**: rango de fechas, magnitud mínima y departamento + botón *Últimas 24h*.
- **🚨 Alertas**: sismo ≥ 4.0 M en las últimas 24 h → sonido, banner rojo y notificación del navegador.
- **PWA instalable**: se puede añadir a la pantalla de inicio del celular y funciona offline.
- **100 % sin backend**: consume el API público del SGC directamente desde el navegador (CORS habilitado).

---

## 🏗️ Arquitectura

```mermaid
graph TD
    A[Navegador / PWA] -->|GET biweekly/biweekly_earthquakes| B[API SGC api.sgc.gov.co]
    A -->|carga shell| C[Service Worker sw.js]
    C -->|cache offline| A

    subgraph "App (index.html)"
        D[Mapa Leaflet]
        E[Lista de sismos]
        F[Filtros]
        G[Alertas]
        D & E & F --> H[FeatureCollection GeoJSON]
        H --> D
        G -->|sismo >= 4.0 / 24h| I[Banner + Sonido + Notificación]
    end

    B -->|GeoJSON + CORS *| H
```

**Flujo de datos:**

```mermaid
sequenceDiagram
    participant U as Usuario
    participant A as App (Vercel)
    participant S as API SGC

    U->>A: Abre la app / aplica filtros
    A->>S: GET /biweekly/biweekly_earthquakes?startdate&enddate
    S-->>A: GeoJSON FeatureCollection
    A->>U: Renderiza mapa + lista
    A->>U: ¿Sismo ≥4.0 en 24h? → 🚨 alerta
```

---

## 📡 Fuente de datos

El API público del SGC devuelve un **GeoJSON FeatureCollection**:

| Campo | Descripción |
|-------|-------------|
| `properties.mag` | Magnitud |
| `properties.depth` | Profundidad (km) |
| `properties.place` | Municipio — Departamento |
| `properties.localTime` | Hora local Colombia |
| `properties.felt` | Si fue sentido (bool) |
| `properties.closerTowns` | Poblados cercanos |
| `geometry.coordinates` | [lng, lat, depth] |

```http
GET https://api.sgc.gov.co/biweekly/biweekly_earthquakes?startdate=YYYY-MM-DD&enddate=YYYY-MM-DD
```

---

## 📁 Estructura

```
terremotos-app/
├── index.html      # App completa (HTML + CSS + JS en un solo archivo)
├── manifest.json   # PWA manifest
├── sw.js           # Service Worker (offline + cache del shell)
├── icon-192.png    # Icono PWA
├── icon-512.png    # Icono PWA
└── .gitignore      # Excluye .vercel y capturas
```

---

## 🚀 Despliegue

App estática → despliegue directo en cualquier host estático (Vercel, Netlify, GitHub Pages):

```bash
# Vercel
vercel --prod
```

---

## 📝 Nota

Los datos son propiedad del **Servicio Geológico Colombiano (SGC)** y se usan con fines informativos. El API es público.
