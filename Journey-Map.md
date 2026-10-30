# Journey Map

The map on sheet 02 is a hand-written SVG. No map service, library or tiles are used.

## Places

| # | Place | Latitude | Longitude |
|---|---|---|---|
| 1 | Birsinghpur Pali, Madhya Pradesh | 23.35° N | 81.05° E |
| 2 | Nowrozabad, Madhya Pradesh | 23.88° N | 81.02° E |
| 3 | Korba, Chhattisgarh | 22.35° N | 82.68° E |
| 4 | Dehradun, Uttarakhand | 30.32° N | 78.03° E |
| 5 | Kerala | 10.0° N | 76.3° E |
| 6 | Kaunas, Lithuania | 54.90° N | 23.90° E |

Coordinates are approximate town centres.

## Projection

A simple equirectangular projection, where longitude and latitude map straight to x and y.

**Full map** (`viewBox="0 0 760 500"`):

```
x = 40 + (longitude − 15) × 8.5
y = 480 − latitude × 7.097
```

**Phone map** (`viewBox="0 0 360 380"`):

```
x = 20 + (longitude − 15) × 4.267
y = 360 − (latitude − 5) × 6.18
```

Places 1–3 are less than 250 km apart, so on the full map they share a circle marked **A**, with a zoomed **Detail A** box. On the phone map they share one marker labelled **1–3**.

## Distances

Great-circle distances between consecutive places, rounded:

| Leg | km |
|---|---|
| Birsinghpur Pali → Nowrozabad | 59 |
| Nowrozabad → Korba | 240 |
| Korba → Dehradun | 1,000 |
| Dehradun → Kerala | 2,270 |
| Kerala → Kaunas | 6,760 |

The straight-line distance from Birsinghpur Pali to Kaunas is about 5,800 km, which the profile rounds to "nearly 6,000 km".

## Adding a place

1. Convert its coordinates with the formulas above.
2. Add a `<circle class="pt">`, a `<text class="num">` and a `<text class="lbl">` to both SVGs.
3. Add a dashed `<path class="route">` from the previous place.
4. Add the matching chapter to the list.