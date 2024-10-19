## Documentation for Data Visualization Repository

### **main.js**

- **updateMap()**
  - **Purpose:** Updates the map visualization based on the selected year and magnitude level.
  - **Functionality:**
    - Filters tornado data based on the selected mode (whole period or single year) and magnitude level.
    - Aggregates tornado data by FIPS code and updates county properties with tornado counts.
    - Applies color scales to counties based on tornado counts, adjusting fill colors accordingly.
    - Handles mouse events for interactive features such as hover labels.
  ```javascript
  function updateMap() {
      let filteredTornadoData;
      if (mode === "wholePeriod") {
          collapseSlider(true);
          filteredTornadoData = tornadoData.tornadoData.filter(d => {
              return magnitudeLevelValue == 'all' || d.mag == magnitudeLevelValue;
          });
      } else if (mode === "singleYear") {
          collapseSlider(false);
          filteredTornadoData = tornadoData.tornadoData.filter(d => {
              return d.yr == yearValue && (magnitudeLevelValue === 'all' || d.mag == magnitudeLevelValue);
          });
          
          const cumulatedData = gmynd.cumulateData(filteredTornadoData, ['FIPS'], [{ value: 'FIPS', method: 'count' }]);
          counties.forEach(county => {
              const fips = county.id;
              const tornadoData = cumulatedData.find(d => d.FIPS == fips);
              county.properties.tornadoCount = tornadoData ? tornadoData.count : 0;
          });
          
          const maxTornadoCount = d3.max(counties, d => d.properties.tornadoCount);
          const colorScales = {
              all: d3.scaleLinear().domain([0, maxTornadoCount / 3, (2 * maxTornadoCount) / 3, maxTornadoCount]).range(["#363232", "#349ACC", "#8ECAE6", "#F2FBFF"]),
              wholePeriod: d3.scaleLinear().domain([0, maxTornadoCount / 5, (2 * maxTornadoCount) / 5, (3 * maxTornadoCount) / 5, (4 * maxTornadoCount) / 5, maxTornadoCount]).range(["#363232", "#F759CB", "#CA2CA7", "#AA1088", "#720159", "#FFBAEC"])
          };
          const colorScale = colorScales[mode !== 'singleYear' ? 'wholePeriod' : magnitudeLevelValue] || colorScales.all;
          
          svg.selectAll("path")
              .data(counties)
              .join("path")
              .attr("d", path)
              .attr("fill", d => {
                  const count = d.properties.tornadoCount;
                  return isNaN(count) || count === undefined || count === null || count === 0 ? "#363232" : colorScale(count);
              })
              .attr("stroke", "#000000")
              .attr("stroke-width", 0.07)
              .attr("name", d => d.properties.name)
              .attr("ID", d => d.id)
              .attr("amount", d => d.properties.tornadoCount)
              .on("mouseover", function (event, d) {
                  d3.select(this).attr("fill", "white");
                  const hoverLabel = d3.select("#hoverLabel");
                  hoverLabel.style("display", "block").text(d.properties.name);
              })
              .on("mousemove", function (event) {
                  const hoverLabel = d3.select("#hoverLabel");
                  hoverLabel.style("left", (event.pageX + 15) + "px").style("top", (event.pageY - 30) + "px");
              })
              .on("mouseout", function (event, d) {
                  d3.select(this).attr("fill", d.properties.tornadoCount > 0 ? colorScale(d.properties.tornadoCount) : "#363232");
                  const hoverLabel = d3.select("#hoverLabel");
                  hoverLabel.style("display", "none");
              });
      }
      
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

      slider.addEventListener("input", function () {
          yearValue = this.value;
          yearLabel.textContent = yearValue;
          updateMap();
      });

      const infoIcon = document.getElementById("infoIcon");
      const hoverText = document.getElementById("hoverText");
      infoIcon.addEventListener("mouseover", function () {
          hoverText.style.display = "block";
      });
      infoIcon.addEventListener("mouseout", function () {
          hoverText.style.display = "none";
      });
  }
  ```

### **selectionBoxes.js**

- **handleModeSelection(e)**
  - **Purpose:** Changes the visualization mode based on user selection.
  - **Functionality:** Updates the `mode` variable and calls `updateMap()` to refresh the visualization.
  ```javascript
  function handleModeSelection(e) {
      mode = e.value;
      updateMap();
  }
  ```

- **handleMagnitudeSelection(e)**
  - **Purpose:** Adjusts the magnitude level filter based on user input.
  - **Functionality:** Updates the `magnitudeLevelValue` variable and calls `updateMap()` to apply changes.
  ```javascript
  function handleMagnitudeSelection(e) {
      magnitudeLevelValue = e.value;
      updateMap();
  }
  ```

### **slider.js**

- **playPauseButton Event Listener**
  - **Purpose:** Toggles between play and pause states for animating through years on the slider.
  - **Functionality:**
    - Switches display between play arrow and pause icon.
    - Calls `play()` function to start or stop animation.
  ```javascript
  playPauseButton.addEventListener('click', () => {
      playing = !playing;
      if (playing) {
          pauseIcon.style.display = 'block';
          playArrow.style.display = 'none';
          play();
      } else {
          pauseIcon.style.display = 'none';
          playArrow.style.display = 'block';
      }
  });
  ```

- **play()**
  - **Purpose:** Automatically advances the slider through years at a set interval.
  - **Functionality:**
    - Increments the slider value until it reaches its maximum.
    - Updates `yearValue` and calls `updateMap()` with each increment.
    - Resets to the beginning once the end is reached.
  ```javascript
  function play() {
      if (playing) {
          if (sliderCollapsible.value < sliderCollapsible.max) {
              sliderCollapsible.value++;
              setTimeout(play, 500); // Adjust speed as needed
              yearValue = sliderCollapsible.value;
              yearLabel.textContent = yearValue;
              updateMap();
          } else {
              playing = false; // Stop at the end
              sliderCollapsible.value = 1950; // Reset to the beginning
              playPauseButton.textContent = '>';
          }
      }
  }
  ```

- **collapseSlider(isCollapsed)**
  - **Purpose:** Manages the display of slider elements.
  - **Functionality:**
    - Hides or shows elements such as the slider, play/pause button, year label, and timeline labels based on whether they are collapsed.
  ```javascript
  function collapseSlider(isCollapsed) {
      const collapsedLine = document.getElementById('collapsed-line');
      const playPauseButton = document.getElementById('playPauseButton');
      const yearLabel = document.getElementById('year-label');
      const timelineLabels = document.querySelectorAll('.timeline-label');

      if (isCollapsed) {
          sliderCollapsible.style.display = 'none';
          collapsedLine.style.display = 'block';
          playPauseButton.style.display = 'none';
          yearLabel.style.display = 'none';
          timelineLabels.forEach(label => { label.style.color = '#ffffff'; });
      } else {
          sliderCollapsible.style.display = 'block';
          collapsedLine.style.display = 'none';
          playPauseButton.style.display = 'block';
          yearLabel.style.display = 'block';
          timelineLabels.forEach(label => { label.style.color = '#999999'; });
      }
  }
  ```

Citations:
[1] https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/28970681/b2a9375a-cd35-4f80-b823-bddc2562047e/index.html
[2] https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/28970681/427287b2-04e0-4e09-935a-be68b3abe6ca/main.js
[3] https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/28970681/93b6aba6-c90c-4041-9b99-174e5a9721d3/selectionBoxes.js
[4] https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/28970681/070d90c0-8744-4a1e-bb27-7c325fd3e289/slider.js