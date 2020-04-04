# Live demo

There is a Docker container with taskdb, key FOSS usability components and a few sample datasets in the database, for your amusement.

## Deploy

Spawn the container as prescribed by `launch-container` script: 

Warning: Nginx, Grafana and OmniDB services are listening to 0.0.0.0 and thus all host's networks, not just to localhost. This unresolved issue is related to this demo container and not a fundamental flaw of taskdb.

## Grafana dashboards

Open http://localhost:3000 in your browser to get into Grafana dashboards.

Enter `admin` as both login and password.

Visit the dashboards.

### "Fictional SDLC task" dashboard

### "Workout" dashboard

### "Sleep" dashboard

## Dependency graphs

Open http://localhost in your browser to get into the directory of graph diagrams rendered by taskdb.

Let's look at the task decomposition diagram for the aforementioned "Fictional SDLC task", `fictional-task_all.png` (http://localhost/fictional-task_all.png).

## OmniDB

Besides the traditional PostgreSQL command line shell, there are very modern, powerful and easy to use visual table editors. I had best results with OmniDB.

Open http://localhost:8000 in your browser to get into OmniDB, a web app for visual database management.

Enter `admin` as both login and password.

You should see a couple of tabs with various queries open. But the most useful tool here I think is visual editing, similar to spreadsheet editors. In the left sidebar, expand the items PostgreSQL 12 -> Databases -> root -> Schemas -> public -> Tables, right-click on `tasks` table, choose Data Actions -> Edit Data. Edit the query (only the part of SQL query starting with `WHERE` needs to be entered in this mode) to set conditions and ordering. Change values, mark rows for deletion, press "Save Changes" when done.