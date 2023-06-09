**GeoJSON (Geographic JSON)** is a format for encoding geographical data structures. It is widely used to represent geographical features and their attributes,such as points,lines,polygons,and multiple geometries. The provided code snippet uses the GeoJSON class from the Leaflet library to create and manage GeoJSON layers on the map.

### Init GeoJSON
1. Two instances are createdGeoJSON:geoJson andgeoJsonStatic. These variables represent the dynamic and static GeoJSON layers,respectively.
1. Function onEachFeature defined and passed as an option to the constructorgeoJSON. This function is responsible for handling events and interactions for each element of the GeoJSON layer.
1. Inside a function onEachFeature event listeners are set for click, hover,and hover on each element. These listeners call the appropriate methods when these events occur,such as handleFeatureClick,handleFeatureHover and featureUnhover.
1. Method handleFeatureClick is responsible for handling the click event on the GeoJSON element. He sets the flag featureOpen to open the element.

code exemple:

    geoJson: GeoJSON = geoJSON(undefined, {
        onEachFeature: (feature: Feature, layer: Layer) => {
        layer.on({
            click: (It is) => {
            DomEvent.stopPropagation(It is);
            this.handleFeatureClick(layer, feature);
            },
            ...(!Browser.mobile && {
            mouseover: () => this.handleFeatureHover(layer, feature),
            }),
            mouseout: () => this.featureUnhover.emit({ layer, feature }),
        });
        },
    });


    geoJsonStatic: GeoJSON = geoJSON(undefined);

### Get polygons
5. In order to get GeoJson data is used POST request to address - [URL/gip/polygons-in-screen/?land\_type=2](https://adminagro.24mycrm.com/gip/polygons-in-screen/). Each time a request is sent, another one is sent:

code exemple:

    export interface IPolygonsInScreenQuery {
        latLngBounds: LatLngBounds;
        land_type: string | number;
    }


This has to do with updating only those parts of the map (getting GeoJson data) that are within the viewable area. When there is a change in the position of the map (for example, moving or changing the scale), the event is handled moveend,which fires when the map move is complete. After that, the data on the map is updated, and only the GeoJSON data that is within the visible area is sent. Thus, the process of displaying data is optimized.

### Render GeoJSON
6. We add polygons to the map within the visible area of the screen.

code exemple:

    private async renderPolygonsInScreen(mapBounds: LatLngBounds) {
        this.loading = true;
        try {
        const landType = this.landTypes.find((l) => l.id === 2);


        if (this.mapData?.map != null && landType?.id) {
            let polygons: GeoJSON;


        We receive data from the server. 
            polygons = await this.api.map.getPolygonsInScreen({
            latLngBounds: mapBounds,
            land_type: landType.id,
            });


            Set the necessary options, styles and parameters. 
            this.mapData.geoJson.options.snapIgnore = true;
            this.mapData.geoJson.options.pmIgnore = true;
            this.mapData.geoJson.options.style = {
            fillOpacity: 0,
            weight: 0.4,
            };


            this.mapData.geoJson.setZIndex(400);
            this.mapData.geoJson.options.interactive = true;
            this.mapData.geoJson.addData(polygons);
        }
        } catch (It is: any) {
        this.messages.error(It is.error?.message ?? It is.message);
        } finally {
        this.loading = false;
        }
    }

### Reinitialize each time the moovend event changes
7. Every time we clear and add new data.

code exemple:

    async handleMapMove(mapMove: MapMove): Promise<void> {
        this.store.setItem<Record<string, LatLngBounds |     number>>('HomeComponent', {
        mapBounds: mapMove.bounds,
        mapZoom: mapMove.zoom,
        });
        if (this.mapData?.map != null) {


        Get the length of the GeoJson data.
        const layersLength = this.mapData.geoJson.getLayers().length;
        
        We check if the map has polygons or contours, then we clear them.
        if (layersLength > 0) this.mapData.geoJson.clearLayers();
        
        We only add geojson at a certain zoom level.
        if (mapMove.zoom >= 12) this.renderPolygonsInScreen(mapMove.bounds);
        if (mapMove.zoom < 12) this.activeContourSmall = null;


        }
    }

