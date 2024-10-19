# Main.js Documentation

## Table of Contents

1. [Global Variables](#global-variables)
2. [SVG Setup](#svg-setup)
3. [Projection and Path Generator](#projection-and-path-generator)
4. [Event Listeners](#event-listeners)
5. [Update Map Function](#update-map-function)
6. [Data Loading and Processing](#data-loading-and-processing)

## Global Variables

The script begins by declaring several global variables that control the visualization:

```javascript
let mode = 'singleYear';
let magnitudeLevelValue = 'all';
let yearValue = 1950;
```

These variables determine the current visualization mode, selected magnitude level, and the year being displayed.

## SVG Setup

The SVG container for the map is set up using D3.js:

```javascript
const width = window.innerWidth;
const height = window.innerHeight * 0.9;
const svg = d3.select("#map-container").append("svg")
    .attr("width", width)
    .attr("height", height);
```

This creates an SVG element that fills most of the window, leaving some space for the slider.

## Projection and Path Generator

A projection and path generator are defined for mapping geographic coordinates to the SVG:

```javascript
let projection = d3.geoAlbersUsa().scale(width * 0.9).translate([width / 2.5, height / 2]);
const path = d3.geoPath().projection(projection);
```

The Albers USA projection is used, which is suitable for displaying the contiguous United States.

## Event Listeners

Event listeners are set up for various UI elements:

```javascript
slider.addEventListener("input", function () {
    yearValue = this.value;
    yearLabel.textContent = yearValue;
    updateMap();
});
```

This listener updates the map when the year slider is adjusted.

## Update Map Function

The `updateMap()` function is the core of the visualization. It filters the tornado data based on the selected year and magnitude, then updates the map accordingly:

```javascript
function updateMap() {
    // ... (filtering logic)
    
    svg.selectAll("path")
        .data(counties)
        .join("path")
        .attr("d", path)
        .attr("fill", d => {
            const count = d.properties.tornadoCount;
            return colorScale(count);
        })
        // ... (more attributes and event handlers)
}
```

This function handles both single-year and whole-period modes, applying appropriate color scales and interactivity.

## Data Loading and Processing

The script loads TopoJSON and tornado data using D3's `Promise.all`:

```javascript
Promise.all([
    d3.json('/data/topojson.json'),
    d3.json('/data/Tornados_short_FIPS.json')
]).then(([topoData, tornadoDataOutput]) => {
    tornadoData = tornadoDataOutput;
    counties = topojson.feature(topoData, topoData.objects.counties).features;
    updateMap();
}).catch(error => {
    console.error('Error loading the data:', error);
});
```

This asynchronous loading ensures all necessary data is available before rendering the map.

---

