# api_v2_0.py Breakdown

This file is the entire backend API — every URL the frontend can call lives here.
It lives at `routes/api_v2_0.py`.

---

## FastAPI Vocabulary You Need

| Term | What it means |
|---|---|
| `APIRouter` | Groups related endpoints together, like a mini-app plugged into the main app |
| `@router.get("/path")` | Defines a URL. When frontend calls that URL with GET, this function runs |
| `Path(...)` | A variable pulled from the URL itself e.g. `/dataset/{this_part}` |
| `Query(...)` | A variable pulled from after the `?` e.g. `/variables?this_part=true` |
| `Depends(...)` | Automatically runs another function first and injects its result (used for DB sessions) |
| `HTTPException` | How you throw errors back to the frontend (e.g. 404 not found) |
| `JSONResponse` | Returns a JSON object |
| `FileResponse` | Returns a file download |
| `StreamingResponse` | Streams data chunk by chunk (used for images) |
| `async def` | Function can handle multiple requests at the same time without blocking |

---

## Router Setup (lines 72-75)

```python
router = APIRouter(
    prefix="/api/v2.0",
    responses={404: {"message": "Not found"}},
)
```

Every endpoint in this file automatically starts with `/api/v2.0`.
So `/datasets` becomes `/api/v2.0/datasets`.

---

## Database Session (lines 78-83)

```python
def get_db():
    try:
        db = SessionLocal()
        yield db
    finally:
        db.close()
```

`yield` makes this a generator. FastAPI opens a DB connection before the endpoint runs,
then closes it after. Endpoints that need the DB declare `db: Session = Depends(get_db)`.

---

## The Pattern Every Endpoint Follows

```
1. Define a URL with @router.get(...)
2. Declare what parameters come in (Path, Query, Depends)
3. Do some work (load data, compute, query DB)
4. Return something (JSON, image, file)
```

Everything else is just domain-specific logic in step 3.

---

## Endpoint Groups

### 1. App Info

| Endpoint | What it does |
|---|---|
| `GET /git_info` | Returns the current git version of the app. Used for debugging. |
| `GET /generate_script` | Generates a Python or R script that reproduces the current plot. |

---

### 2. Dataset Metadata (lines 126-333)

These endpoints answer "what data is available?"

| Endpoint | What it does | Your project equivalent |
|---|---|---|
| `GET /datasets` | List all datasets | List all noise scenarios |
| `GET /dataset/{dataset}` | Metadata for one dataset | Metadata for one scenario |
| `GET /dataset/{dataset}/variables` | What variables exist in a dataset | What noise metrics are available (SPL, SEL etc.) |
| `GET /dataset/{dataset}/{variable}/timestamps` | Available time steps | Available time steps for a noise run |
| `GET /dataset/{dataset}/{variable}/depths` | Available depth levels | Depth levels for noise propagation |

Example call: `GET /api/v2.0/dataset/giops_day/variables?has_depth_only=true`

The `has_depth_only` is a **query parameter** — optional filter, defaults to False.

---

### 3. Scale / Range (lines 336-411)

| Endpoint | What it does | Your project equivalent |
|---|---|---|
| `GET /scale/{dataset}/{variable}/{scale}` | Returns a colorbar image (the map legend) | Decibel scale — red=180dB, blue=80dB |
| `GET /range/...` | Returns min/max values for the current map view | Min/max dB in current view |

---

### 4. Plotting — THE MOST IMPORTANT (lines 674-783)

```python
@router.get("/plot/{plot_type}")
async def plot(plot_type: str, query: str = Query(...), format: str = "json"):
```

The engine of the whole app. Frontend sends a **JSON string** describing what it wants.
Backend deserializes it, picks the right plotter, runs it, returns an image.

```python
query = json.loads(query)          # deserialize JSON string into Python dict

if plot_type == "map":
    plotter = MapPlotter(...)
elif plot_type == "timeseries":
    plotter = TimeseriesPlotter(...)
# etc...

img, mime, filename = plotter.run()  # actually generate the image
```

Response format can be: `json`, `png`, `pdf`, `csv`, or `nc` (NetCDF file).

**Your project equivalent:** `POST /run-model` — frontend sends parameters, backend runs
the acoustic model, returns results.

---

### 5. KML / GeoJSON Overlays (lines 786-890)

Converts KML files (geographic format) into GeoJSON for the map.

| Term | What it means |
|---|---|
| **GeoJSON** | Standard JSON format for geographic features (points, lines, polygons). You'll use this a lot. |
| **KML** | Older Google Maps format. Being converted to GeoJSON here. |

**Your project equivalent:** Wind farm boundaries, protected marine areas, species habitats
would all be GeoJSON overlays.

---

### 6. Map Tiles — SECOND MOST IMPORTANT (lines 893-1119)

```python
@router.get("/tiles/{dataset}/{variable}/{time}/{depth}/{zoom}/{x}/{y}")
async def data_tile(...):
```

How the colored map works. The map is broken into a grid of 256x256 pixel PNG images
called **tiles**. When you pan/zoom, the frontend requests whichever tiles are now visible.

```python
# Check if tile is already cached on disk
if os.path.isfile(f):
    return FileResponse(f)    # serve from cache, fast

# Otherwise generate it fresh
img = await plotting.tile.plot(...)
```

| Term | What it means |
|---|---|
| **Tile** | A 256x256 PNG image representing one piece of the map at a specific zoom level |
| **zoom/x/y** | Tile coordinate system. zoom=0 = whole world in one tile, zoom=10 = street level |
| **Cache** | Saves generated tiles to disk so they don't need to be regenerated on repeat requests |

Sub-endpoints:
- `/tiles/topo` — topography (land elevation) tiles
- `/tiles/bath` — bathymetry (ocean depth) tiles. **Relevant to your project** since sound propagation depends on water depth.

**Your project equivalent:** Noise heatmap tiles — each tile shows noise level in that
geographic area, colored by intensity.

---

### 7. Observations (lines 1196-1637)

Real-world sensor data from buoys, drifters, research vessels overlaid on the map as dots.

| Term | What it means |
|---|---|
| **Platform** | A physical sensor device (buoy, ship, glider) |
| **Station** | A specific location where a measurement was taken |
| **Sample** | The actual data value recorded |

Less relevant to your project unless you overlay real hydrophone measurements on the
predicted noise map.

---

## Helper Function: `_cache_and_send_img` (lines 1639-1658)

Not an endpoint — used internally by tile endpoints.
Saves a generated image to disk and streams it to the browser.

| Term | What it means |
|---|---|
| **BytesIO** | An in-memory file. Treat raw bytes like a file without writing to disk first. |
| **StreamingResponse** | Sends image in chunks rather than loading the whole thing into memory. |

---

## How This Maps to Your Project

| Ocean Navigator | Your Noise App |
|---|---|
| Datasets (ocean model outputs) | Noise model runs / scenarios |
| Variables (temperature, salinity) | Noise metrics (SPL, SEL, frequency) |
| Depths | Water depth layers |
| Timestamps | Time steps in a noise prediction |
| Map tiles (colored by temperature) | Map tiles (colored by decibel level) |
| KML overlays (research stations) | Wind farm locations, species habitats |
| `/plot` endpoint | `/run-model` endpoint |
| Bathymetry tiles | Same — ocean depth affects sound propagation |
