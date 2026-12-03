# AgroPulse Uzbekistan — System Overview & Data Transparency

AgroPulse Uzbekistan is a geospatial decision twin for national rangeland management, pastoral herd planning, and ministry degradation monitoring across 24 pasture zones. Nukus is an additional city location in the atlas, separate from the pasture dataset.

## Nukus City Profile
Nukus is the administrative center of the Republic of Karakalpakstan in north-western Uzbekistan. Encyclopaedia Britannica records that it became a city in 1932, replaced Turtkul as the republic's capital in 1939, and lies near the head of the Amu Darya delta. The city is home to the I.V. Savitsky State Museum of Art of the Republic of Karakalpakstan.

Nukus is represented in the app as the 25th location alongside 24 pasture zones. It is a city profile and panorama location, not a pasture dataset entry: do not infer NDVI, forage, grazing capacity, paddocks, or livestock metrics for Nukus. The nearby Aral Sea context is supported by NASA's public satellite time series documenting changes since 2000.

Sources:
- Britannica, Nukus: https://www.britannica.com/place/Nukus
- NASA Earth Observatory, Shrinking Aral Sea: https://science.nasa.gov/earth/earth-observatory/world-of-change/aral-sea/
- OpenStreetMap location and coordinates: https://www.openstreetmap.org/?mlat=42.4600229&mlon=59.6176603#map=12/42.4600229/59.6176603

## Real vs. Baseline Data Disclosure
- **Real 3D Terrain Elevation**: Live AWS Open Data Terrarium DEM raster-dem tiles (`256px` heightmaps) render mountain slopes and steppe relief directly in 3D.
- **Real Soil Moisture & Drought Telemetry**: Live Open-Meteo Forecast API returns 7-day past + 7-day forecast volumetric soil moisture (`0-7 cm` and `7-28 cm`, `m3/m3`), FAO reference evapotranspiration (`ET0 mm/day`), precipitation (`mm`), and maximum air temperature (`deg C`) per pasture coordinate without an API key.
- **Baseline Pasture Fixtures & Hackathon Override**: Monthly NDVI indices and forage dry-matter biomass baselines are ecologically calibrated reference curves until official GeoJSON or CSV organizer layers are uploaded via the **Import Dataset** modal.
