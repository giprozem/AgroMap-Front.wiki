**Filtering is carried out in accordance with the selected data from the form.**

 code exemple:

    form: FormGroup = new FormGroup({
        region: new FormControl<number | null>(null),
        district: new FormControl<string | null>({ value: null, disabled: true      }),
        example: new FormControl<string | null>({ value: null, disabled: true }),
        type: new FormControl<string | number | null>(null),
        culture: new FormControl<string | number | null>(null),
        productivity: new FormControl<number | null>(null),
        year: new FormControl<number | null>(null, Validators.required),
        code_soato: new FormControl<string | null>(null, Validators.required),
        ink: new FormControl<string | null>(null, Validators.required),
    });

## Filtering extends to the following code sections:

### 1. GeoJSON filtering:

 code exemple:

        let polygons: GeoJSON;
        There is a request to the server depending on the valueland_type which
        changes in the form of filtering.
        polygons = await this.api.map.getPolygonsInScreen({
        latLngBounds: mapBounds,
        land_type: landType.id,
        });


        this.mapData.geoJson.options.snapIgnore = true;
        this.mapData.geoJson.options.pmIgnore = true;
        this.mapData.geoJson.options.style = {
        fillOpacity: 0,
        weight: 0.4,
        };


        this.mapData.geoJson.addData(polygons);

