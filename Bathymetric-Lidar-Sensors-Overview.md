# Bathymetric Lidar Sensors Overview

## Categories of Sensors

<!-- HTML and JavaScript for a filterable table -->
<input type="text" id="sensorFilter" onkeyup="filterTable()" placeholder="Search for sensors..">

<table id="sensorTable">
  <thead>
    <tr>
      <th>Sensor Name</th>
      <th>Category</th>
      <th>Description</th>
      <th>Specifications</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Sensor A</td>
      <td>Commercial Use</td>
      <td>High-resolution lidar sensor used for ...</td>
      <td>Resolution: X, Range: Y, ...</td>
      <td>Available</td>
    </tr>
    <tr>
      <td>Sensor B</td>
      <td>Commercial Use</td>
      <td>Robust sensor suitable for coastal surveys</td>
      <td>Resolution: X, Range: Y, ...</td>
      <td>Available</td>
    </tr>
    <tr>
      <td>Sensor C</td>
      <td>Research Only</td>
      <td>Experimental sensor for academic studies</td>
      <td>Resolution: X, Range: Y, ...</td>
      <td>Limited Use</td>
    </tr>
    <tr>
      <td>Sensor D</td>
      <td>Research Only</td>
      <td>Used in advanced environmental research</td>
      <td>Resolution: X, Range: Y, ...</td>
      <td>Limited Use</td>
    </tr>
    <tr>
      <td>Sensor E</td>
      <td>In Development</td>
      <td>Prototype sensor with new capabilities</td>
      <td>Resolution: X, Range: Y, ...</td>
      <td>Testing Phase</td>
    </tr>
    <tr>
      <td>Sensor F</td>
      <td>In Development</td>
      <td>Next-gen sensor for deep-sea mapping</td>
      <td>Resolution: X, Range: Y, ...</td>
      <td>Testing Phase</td>
    </tr>
  </tbody>
</table>

<script>
function filterTable() {
  var input, filter, table, tr, td, i, j, txtValue;
  input = document.getElementById("sensorFilter");
  filter = input.value.toUpperCase();
  table = document.getElementById("sensorTable");
  tr = table.getElementsByTagName("tr");
  
  for (i = 1; i < tr.length; i++) {
    tr[i].style.display = "none";
    td = tr[i].getElementsByTagName("td");
    for (j = 0; j < td.length; j++) {
      if (td[j]) {
        if (td[j].innerHTML.toUpperCase().indexOf(filter) > -1) {
          tr[i].style.display = "";
          break;
        }
      }
    }
  }
}
</script>