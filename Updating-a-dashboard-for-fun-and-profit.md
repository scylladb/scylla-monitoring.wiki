## Adding a dashboard
** See the template section for templating your dashboards **
The easiest way to update a Grafana dashboard is using the GUI.
The project dashboard files are stored under [grafana dir](https://github.com/scylladb/scylla-grafana-monitoring/tree/master/grafana), and push to Grafana using REST. 
Take the following steps to export your new dashboard design to the project files:

1. Click the dashboard setting on top, and choose "View JSON"
2. Copy the JSON and Paste it into a new JSON file, e.g. `grafana/scylla-dash-per-server.new.json`
3. update your new JSON file as follow 
  * add a `dashboard` tag (make sure to close it at the end of the file) 
  * set the dashboard `"id"` to `null`. 

  example:

  ```
  {
      "dashboard": {
          "id": null,
          "title": "Scylla Per Server Metrics",
          "originalTitle": "Scylla Per Server Metrics",
          "tags": [
  ...
  ```

4. run the new file via `json_reformat` and save to the old dashboard name
  
  ```
  cat grafana/scylla-dash-per-server.new.json | json_reformat > grafana/scylla-dash-per-server.json
  ```

5. send a pull request with the new dashboard

### Using templated Dashboard
To reduce the redundancy on the json format, starting from version 2.1, we added templated dashboards. 
