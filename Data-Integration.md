# Data Integration: Connecting JavaScript Logic with JSON Files

This page explains the relationship between the JavaScript code in `main.js` and the JSON data files used in our tornado visualization project.

## TopoJSON: Geographical Data

The `topojson.json` file contains geographical data for US counties, which is crucial for rendering the map.

### Structure
The TopoJSON file includes:
- Geometry data for each county
- County identifiers (FIPS codes)

### Usage in JavaScript
The TopoJSON data is loaded and processed using D3.js:

```javascript
d3.json('/data/topojson.json').then(topoData => {
    counties = topojson.feature(topoData, topoData.objects.counties).features;
    // Further processing...
});
```

This converts the TopoJSON data into GeoJSON features, which are then used to draw the county boundaries on the map[1].

## Tornado Data: Event Information

The `Tornados_short_FIPS.json` file contains historical tornado event data.

### Structure
Each entry in this JSON file represents a tornado event with properties such as:
- Year
- FIPS code (county identifier)
- Magnitude (F-scale rating)

### Integration with JavaScript
The tornado data is loaded and processed alongside the geographical data:

```javascript
Promise.all([
    d3.json('/data/topojson.json'),
    d3.json('/data/Tornados_short_FIPS.json')
]).then(([topoData, tornadoDataOutput]) => {
    tornadoData = tornadoDataOutput;
    // Process and visualize data...
});
```

## Data Processing and Visualization

### Combining Geographical and Event Data
The JavaScript code merges the geographical data with the tornado event data using FIPS codes as a common identifier[1].

```javascript
counties.forEach(county => {
    const fips = county.id;
    county.properties.tornadoCount = tornadoData[fips] ? tornadoData[fips].length : 0;
});
```

### Filtering and Mapping
The `updateMap()` function filters the tornado data based on user-selected criteria (year and magnitude) and updates the visualization accordingly[1]:

```javascript
function updateMap() {
    counties.forEach(county => {
        const fips = county.id;
        county.properties.tornadoCount = tornadoData[fips] ? 
            tornadoData[fips].filter(tornado => 
                tornado.year == yearValue && 
                (magnitudeLevelValue === 'all' || tornado.magnitude === magnitudeLevelValue)
            ).length : 0;
    });
    // Update map colors and interactivity...
}
```

## Data Flow

1. TopoJSON and tornado data are loaded asynchronously.
2. TopoJSON is converted to GeoJSON for mapping.
3. Tornado data is associated with counties using FIPS codes.
4. User interactions trigger data filtering and map updates.
5. The visualization reflects the filtered data on the map.

This integration allows for dynamic, interactive visualization of tornado data across US counties, combining geographical boundaries with historical event information.

