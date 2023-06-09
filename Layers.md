## Layers definition

Layers in Leaflet represent different types of geographic data that can be added to a map. They allow you to display various elements on the map, such as tiles, vector objects, markers, polygons, and others.

### Types of layers were applied:

- Tile Layers (layers of tiles): These layers display a grid of map tiles that make up the basemap. They are used to display basemaps from different providers such as

OpenStreetMap,Google Maps or custom tilesets.

- Vector Layers (vector layers): These layers display vector data such as points,lines, and polygons on a map. They are used to represent geographical features such as roads,

rivers,country borders,and others.

### Tile Layers (layers of tiles)

In turn, 2 types of layers of toys (grids) were used.

#### 1. tileLayer
    PRepresents a base tile layer that displays images as a grid (tiles) on a map. It is used to load and display static tiles such as Google Maps 
    tiles.or open street map.

Usage example:

    {
       title: 'Base Map',
       name: 'Base Map',
       layer: tileLayer(
        'https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png'
       ),
    } 


#### 2. tileLayer.wms
    PRepresents a WMS (Web Map Service) layer and is used to download and display dynamic map data from a WMS server. WMS provides the ability to 
    generate real-time cartographic images,usually in PNGor JPEGformat. Usage example tileLayer.wms:

        {
            title: 'Base',
            name: 'agromap_store',
            layer: tileLayer.wms('https://geoserver.24mycrm.com/agromap/wms', {
                layers: 'agromap:agromap_store',
                ...this.wmsLayersOptions,
            }),
            type: 'radio',
        }

In this case, we pull data fromGeoServer .

GeoServer -is an open source server platform for spatial data management. It allows the publication of geographic data through standard protocols and provides facilities for processing and analyzing this data. GeoServer supports various data formats and can be used to create web maps and geographic information systems.

#### 3. initializing layers
    In order to use these layers, a component was created in which the layers are initialized.

The method handles changing the selected layer with radio button data from geoserver (tileLayer).![](Aspose.Words.86ab8158-4e46-4b16-837c-4cbdfd730add.060.png)

        handleWmsCheckboxLayerChange(checked: boolean, layerName: string): void {

                this.wmsLayers.forEach((l) => {

                    const isCurrent = layerName === l.name; ![](Aspose.Words.86ab8158-4e46-4b16-837c-4cbdfd730add.061.png)if (isCurrent) {

                        if (checked) {

                        this.map.addLayer(l.layer);

                        } else {

                        this.map.removeLayer(l.layer);

                        }

                    }

            });

        }

Method for handling checkbox state change for a layer with checkboxes data from geoserver (tileLayer.wms).

        handleWmsCheckboxLayerChange(checked: boolean, layerName: string): void {

            ...

            this.map.addLayer(l.layer);

            ...

        }

Method for processing data from Google Maps or OpenStreetMap (tileLayer). 

        handleBaseLayerChange(layerName: string | number): void {

            const current = this.baseLayers.find((l) => l.name === layerName);

            if (current != null) {

                this.activeBaseLayer = current;

                this.initialBaseLayer = current; this.map.addLayer(this.activeBaseLayer.layer);
            }

        }