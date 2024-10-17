# Tornado Data Visualization - Wiki

## Visualization Methods

The project uses D3.js to create an interactive map of the United States, with the following key features:

1. **County-level visualization**: Tornado data is mapped to individual counties using FIPS codes.
2. **Dynamic color scaling**: Counties are colored based on tornado frequency, with color scales adjusting to the selected data range.
3. **Time-based filtering**: A slider allows users to select specific years for visualization.
4. **Magnitude filtering**: Users can filter tornadoes by their magnitude (F-scale rating).
5. **Heatmap mode**: Cumulative data across all years can be visualized as a heatmap.

## Data Processing

1. **Data loading**: TopoJSON for US counties and tornado data are loaded asynchronously.
2. **Filtering**: Tornado data is filtered based on user-selected year and magnitude.
3. **Aggregation**: For the selected criteria, tornado occurrences are grouped and counted by FIPS code.
4. **Data joining**: Aggregated tornado data is joined with county geographical data.
5. **Color mapping**: A color scale is applied based on tornado frequency, with different scales for various magnitude levels and heatmap mode.

## Interactivity

The visualization includes several interactive elements:

- A year slider for temporal exploration
- A dropdown menu for selecting tornado magnitude
- A heatmap mode for viewing cumulative data

## Project Aims

1. **Temporal analysis**: Visualize tornado patterns over time to identify trends or cyclical behavior.
2. **Geographical insights**: Highlight areas with high tornado frequency or vulnerability.
3. **Magnitude impact**: Allow exploration of how tornado intensity relates to geographical distribution.
4. **Cumulative assessment**: Provide a long-term view of tornado activity through the heatmap feature.

## Interconnection of Methods

The filtering, aggregation, and visualization methods work together to provide a comprehensive and flexible exploration tool:

1. User inputs (year, magnitude, heatmap mode) drive the initial data filtering.
2. Filtered data is then aggregated to county level, matching the geographical resolution of the map.
3. The aggregated data informs the color scaling, ensuring appropriate visual representation of the selected data subset.
4. The map updates dynamically, reflecting changes in user inputs and maintaining a consistent visual language across different views.

This interconnected approach allows users to seamlessly transition between different temporal, magnitude, and cumulative views of the tornado data, facilitating both broad pattern recognition and detailed, specific queries.
