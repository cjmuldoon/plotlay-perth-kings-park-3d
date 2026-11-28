# Kings Park and the city in 3D

How many buildings in central Perth rise higher than the ground at the State War Memorial in Kings Park? **56**, counted in [Plotlay](https://www.getplotlay.com)'s 3D view: every building in the suburb of Perth (ABS 2021 boundary) whose roof, the ground under its middle plus its OpenStreetMap height, is higher than the ground at the memorial, 60.4 m above sea level on Geoscience Australia's 5 m LiDAR. None of the 56 rests on an estimated height. **Live version, with the video:** [getplotlay.com/showcase/perth-kings-park-3d](https://www.getplotlay.com/showcase/perth-kings-park-3d/)

![The city from above Kings Park, the part of each building above the memorial's level in red](visuals/hero_16x9.jpg)

| The route drawn on the map | Higher than, from the memorial pin |
|---|---|
| ![A red line along the Kings Park escarpment and down St Georges Terrace, with Start, End and State War Memorial pins](visuals/route_drawn.jpg) | ![The Higher than dialog with the count and the five highest](visuals/skyline_dialog.jpg) |

[![Open in Plotlay](https://img.shields.io/badge/Open_in-Plotlay-1d4f91)](https://app.plotlay.io/?example=perth-kings-park-3d&as=client)

## The numbers

- 56 buildings in the suburb of Perth have roofs higher than the ground at the State War Memorial (60.4 m). With your eyes 1.6 m up: 52.
- From the Kaarta Gar-up Lookout (59.7 m): 57.
- Across the whole place, 2 km round: 163, 32 of them on estimated heights (West Perth stands on the same rise as Kings Park).
- Checked against Wikipedia's List of tallest buildings in Perth (completed, 100 m and over, read 28 November 2026): every one in the suburb is counted except NV Apartments, which OpenStreetMap has without a height. So at least 57 in fact.
- 4 buildings have roofs within 1.5 m of the memorial's level, so a metre either way changes the count by a few.

## What's here

| File | What |
|---|---|
| [`data/higher-than-memorial.geojson`](data/higher-than-memorial.geojson) | The 56 buildings: outline, roof and ground above sea level, height, metres above the memorial, the nearest OpenStreetMap name |
| [`data/check-published-100m.csv`](data/check-published-100m.csv) | The published 100 m list against the count |
| [`data/route.geojson`](data/route.geojson) | The drawn route (2.6 km) and its pins, the memorial and the lookout |
| [`data/perth-suburb-abs-2021.geojson`](data/perth-suburb-abs-2021.geojson) | The suburb of Perth, ABS ASGS 2021 Suburbs and Localities |
| [`data/numbers.json`](data/numbers.json) | Every number above, with its source |
| [`visuals/`](visuals) | The pictures and the video: the route drawn, flown, then counted (`kingspark_1x1.mp4`) |

## Method

1. Any place in 3D, 2 km round central Perth: buildings from OpenStreetMap (through Protomaps tiles), the ground from Geoscience Australia's 5 m LiDAR bare earth (via Mapterhorn).
2. A building's roof: the ground under its middle plus its height (OpenStreetMap's height tag, or about 3 m a floor where only floors are mapped). The memorial's level: the ground under the pin.
3. Footprints above the level that touch, or are parts of one outline, count as one building.
4. Counted inside the ABS boundary of the suburb of Perth, with Plotlay's Higher than (the connector's `higher_than` does the same on a coarser terrain model).

## Read it carefully

- OpenStreetMap heights are a few metres out in places, and some towers are mapped shorter than they are (see the CSV).
- A mast or spire counts only where OpenStreetMap draws it as part of the building.
- EQ West at Elizabeth Quay is still being built and is mapped at its finished height.
- Accuracy depends on the terrain model and OpenStreetMap; where a contract or the law needs a licensed surveyor, their survey and sign-off are what count.
