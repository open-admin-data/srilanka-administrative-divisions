# Methodology

## Data Sources

- **OCHA COD-AB Sri Lanka** (CC BY-IGO) — All 4 admin levels with P-codes, centroid coordinates, and bilingual names (English + Sinhala + Tamil)
- **GeoNames** (CC BY 4.0) — 1,837 postal codes matched by proximity

## Processing

1. Administrative records from OCHA COD-AB XLSX gazetteer (includes Sinhala in `name1` column)
2. Postal codes matched from GeoNames postal dump by lat/lon proximity (100% coverage)
3. Multi-format export: JSON, NDJSON, CSV

## Accuracy

- Coordinates: 100% at all levels (from OCHA COD-AB centroids)
- Sinhala names: 100% province/district/DSD, 99.5% GN divisions
- Postal codes: 100% at district, DSD, and GND levels
- Build script is idempotent: same input always produces same output