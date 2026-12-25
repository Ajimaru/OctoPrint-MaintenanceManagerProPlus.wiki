# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`e9a0c13`](https://github.com/Ajimaru/OctoPrint-MaintenanceManagerProPlus/commit/e9a0c1360fee5fe8514b70f85872f51ad6f31bb4)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_MaintenanceManagerProPlus.DatabaseManager`](#octoprint_maintenancemanagerproplusdatabasemanager) · [`octoprint_MaintenanceManagerProPlus`](#octoprint_maintenancemanagerproplus) · [`octoprint_MaintenanceManagerProPlus.api.MaintenanceManagerProPlusAPI`](#octoprint_maintenancemanagerproplusapimaintenancemanagerproplusapi) · [`octoprint_MaintenanceManagerProPlus.api`](#octoprint_maintenancemanagerproplusapi) · [`octoprint_MaintenanceManagerProPlus.models.AirFilterModel`](#octoprint_maintenancemanagerproplusmodelsairfiltermodel) · [`octoprint_MaintenanceManagerProPlus.models.BaseModel`](#octoprint_maintenancemanagerproplusmodelsbasemodel) · [`octoprint_MaintenanceManagerProPlus.models.CountersModel`](#octoprint_maintenancemanagerproplusmodelscountersmodel) · [`octoprint_MaintenanceManagerProPlus.models.FanTimeModel`](#octoprint_maintenancemanagerproplusmodelsfantimemodel) · [`octoprint_MaintenanceManagerProPlus.models.GuideModel`](#octoprint_maintenancemanagerproplusmodelsguidemodel) · [`octoprint_MaintenanceManagerProPlus.models.HeaterTimeModel`](#octoprint_maintenancemanagerproplusmodelsheatertimemodel) · [`octoprint_MaintenanceManagerProPlus.models.InstanceModel`](#octoprint_maintenancemanagerproplusmodelsinstancemodel) · [`octoprint_MaintenanceManagerProPlus.models.MaintenanceLogModel`](#octoprint_maintenancemanagerproplusmodelsmaintenancelogmodel) · [`octoprint_MaintenanceManagerProPlus.models.MaintenanceModeModel`](#octoprint_maintenancemanagerproplusmodelsmaintenancemodemodel) · [`octoprint_MaintenanceManagerProPlus.models.MaintenanceTaskModel`](#octoprint_maintenancemanagerproplusmodelsmaintenancetaskmodel) · [`octoprint_MaintenanceManagerProPlus.models.MotorTravelModel`](#octoprint_maintenancemanagerproplusmodelsmotortravelmodel) · [`octoprint_MaintenanceManagerProPlus.models.PartModel`](#octoprint_maintenancemanagerproplusmodelspartmodel) · [`octoprint_MaintenanceManagerProPlus.models.PluginMetaDataModel`](#octoprint_maintenancemanagerproplusmodelspluginmetadatamodel) · [`octoprint_MaintenanceManagerProPlus.models.PrinterSetupModel`](#octoprint_maintenancemanagerproplusmodelsprintersetupmodel) · [`octoprint_MaintenanceManagerProPlus.models.ToolCountersModel`](#octoprint_maintenancemanagerproplusmodelstoolcountersmodel) · [`octoprint_MaintenanceManagerProPlus.models.TripModel`](#octoprint_maintenancemanagerproplusmodelstripmodel) · [`octoprint_MaintenanceManagerProPlus.models.UsageDayModel`](#octoprint_maintenancemanagerproplusmodelsusagedaymodel) · [`octoprint_MaintenanceManagerProPlus.models`](#octoprint_maintenancemanagerproplusmodels) · [`octoprint_MaintenanceManagerProPlus.services.AirFilterService`](#octoprint_maintenancemanagerproplusservicesairfilterservice) · [`octoprint_MaintenanceManagerProPlus.services.BuildPlateService`](#octoprint_maintenancemanagerproplusservicesbuildplateservice) · [`octoprint_MaintenanceManagerProPlus.services.ChamberHeaterService`](#octoprint_maintenancemanagerproplusserviceschamberheaterservice) · [`octoprint_MaintenanceManagerProPlus.services.FanService`](#octoprint_maintenancemanagerproplusservicesfanservice) · [`octoprint_MaintenanceManagerProPlus.services.FilamentService`](#octoprint_maintenancemanagerproplusservicesfilamentservice) · [`octoprint_MaintenanceManagerProPlus.services.GuideService`](#octoprint_maintenancemanagerproplusservicesguideservice) · [`octoprint_MaintenanceManagerProPlus.services.JobTravelService`](#octoprint_maintenancemanagerproplusservicesjobtravelservice) · [`octoprint_MaintenanceManagerProPlus.services.MaintenanceModeService`](#octoprint_maintenancemanagerproplusservicesmaintenancemodeservice) · [`octoprint_MaintenanceManagerProPlus.services.MqttService`](#octoprint_maintenancemanagerproplusservicesmqttservice) · [`octoprint_MaintenanceManagerProPlus.services.PartService`](#octoprint_maintenancemanagerproplusservicespartservice) · [`octoprint_MaintenanceManagerProPlus.services.PrinterSetupService`](#octoprint_maintenancemanagerproplusservicesprintersetupservice) · [`octoprint_MaintenanceManagerProPlus.services.SdUploadService`](#octoprint_maintenancemanagerproplusservicessduploadservice) · [`octoprint_MaintenanceManagerProPlus.services.TaskService`](#octoprint_maintenancemanagerproplusservicestaskservice) · [`octoprint_MaintenanceManagerProPlus.services.TemperatureListener`](#octoprint_maintenancemanagerproplusservicestemperaturelistener) · [`octoprint_MaintenanceManagerProPlus.services.TrackingService`](#octoprint_maintenancemanagerproplusservicestrackingservice) · [`octoprint_MaintenanceManagerProPlus.services`](#octoprint_maintenancemanagerproplusservices) · [`octoprint_MaintenanceManagerProPlus.utils`](#octoprint_maintenancemanagerproplusutils) · [`octoprint_MaintenanceManagerProPlus.utils.buildplate`](#octoprint_maintenancemanagerproplusutilsbuildplate) · [`octoprint_MaintenanceManagerProPlus.utils.dbbackend`](#octoprint_maintenancemanagerproplusutilsdbbackend) · [`octoprint_MaintenanceManagerProPlus.utils.dbcopy`](#octoprint_maintenancemanagerproplusutilsdbcopy) · [`octoprint_MaintenanceManagerProPlus.utils.fantime`](#octoprint_maintenancemanagerproplusutilsfantime) · [`octoprint_MaintenanceManagerProPlus.utils.filtertime`](#octoprint_maintenancemanagerproplusutilsfiltertime) · [`octoprint_MaintenanceManagerProPlus.utils.forecast`](#octoprint_maintenancemanagerproplusutilsforecast) · [`octoprint_MaintenanceManagerProPlus.utils.gcodefile`](#octoprint_maintenancemanagerproplusutilsgcodefile) · [`octoprint_MaintenanceManagerProPlus.utils.guides`](#octoprint_maintenancemanagerproplusutilsguides) · [`octoprint_MaintenanceManagerProPlus.utils.hadiscovery`](#octoprint_maintenancemanagerproplusutilshadiscovery) · [`octoprint_MaintenanceManagerProPlus.utils.headusage`](#octoprint_maintenancemanagerproplusutilsheadusage) · [`octoprint_MaintenanceManagerProPlus.utils.heatertime`](#octoprint_maintenancemanagerproplusutilsheatertime) · [`octoprint_MaintenanceManagerProPlus.utils.jobreport`](#octoprint_maintenancemanagerproplusutilsjobreport) · [`octoprint_MaintenanceManagerProPlus.utils.kinematics`](#octoprint_maintenancemanagerproplusutilskinematics) · [`octoprint_MaintenanceManagerProPlus.utils.logexport`](#octoprint_maintenancemanagerproplusutilslogexport) · [`octoprint_MaintenanceManagerProPlus.utils.moonraker`](#octoprint_maintenancemanagerproplusutilsmoonraker) · [`octoprint_MaintenanceManagerProPlus.utils.mqttcore`](#octoprint_maintenancemanagerproplusutilsmqttcore) · [`octoprint_MaintenanceManagerProPlus.utils.mqttpayloads`](#octoprint_maintenancemanagerproplusutilsmqttpayloads) · [`octoprint_MaintenanceManagerProPlus.utils.notes`](#octoprint_maintenancemanagerproplusutilsnotes) · [`octoprint_MaintenanceManagerProPlus.utils.odometer`](#octoprint_maintenancemanagerproplusutilsodometer) · [`octoprint_MaintenanceManagerProPlus.utils.parts`](#octoprint_maintenancemanagerproplusutilsparts) · [`octoprint_MaintenanceManagerProPlus.utils.printerfiles`](#octoprint_maintenancemanagerproplusutilsprinterfiles) · [`octoprint_MaintenanceManagerProPlus.utils.printersetup`](#octoprint_maintenancemanagerproplusutilsprintersetup) · [`octoprint_MaintenanceManagerProPlus.utils.printstart`](#octoprint_maintenancemanagerproplusutilsprintstart) · [`octoprint_MaintenanceManagerProPlus.utils.sdprint`](#octoprint_maintenancemanagerproplusutilssdprint) · [`octoprint_MaintenanceManagerProPlus.utils.slicerplate`](#octoprint_maintenancemanagerproplusutilsslicerplate) · [`octoprint_MaintenanceManagerProPlus.utils.tasks`](#octoprint_maintenancemanagerproplusutilstasks) · [`octoprint_MaintenanceManagerProPlus.utils.trips`](#octoprint_maintenancemanagerproplusutilstrips)

**JavaScript:** [`octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-APIClient.js`](#octoprint_maintenancemanagerproplusstaticjsmaintenancemanagerproplus-apiclientjs) · [`octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-database.js`](#octoprint_maintenancemanagerproplusstaticjsmaintenancemanagerproplus-databasejs) · [`octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-format.js`](#octoprint_maintenancemanagerproplusstaticjsmaintenancemanagerproplus-formatjs) · [`octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-guides.js`](#octoprint_maintenancemanagerproplusstaticjsmaintenancemanagerproplus-guidesjs) · [`octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-mqtt.js`](#octoprint_maintenancemanagerproplusstaticjsmaintenancemanagerproplus-mqttjs) · [`octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-notes.js`](#octoprint_maintenancemanagerproplusstaticjsmaintenancemanagerproplus-notesjs) · [`octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-parts.js`](#octoprint_maintenancemanagerproplusstaticjsmaintenancemanagerproplus-partsjs) · [`octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-rows.js`](#octoprint_maintenancemanagerproplusstaticjsmaintenancemanagerproplus-rowsjs) · [`octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-setup.js`](#octoprint_maintenancemanagerproplusstaticjsmaintenancemanagerproplus-setupjs) · [`octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus.js`](#octoprint_maintenancemanagerproplusstaticjsmaintenancemanagerproplusjs)

## Python

### `octoprint_MaintenanceManagerProPlus.DatabaseManager`

Storage of the counters and maintenance tasks, kept apart per OctoPrint instance.

The local SQLite file by default; optionally an external MySQL/MariaDB database that
several OctoPrint instances share, each with its own rows.

#### class `DatabaseUnavailable`

Bases: `Exception`

The database cannot be read, or not be written, in its current state.

#### class `SchemeLocked`

Bases: `Exception`

Another instance is creating or upgrading the shared scheme right now.

#### class `DatabaseRefused`

Bases: `ValueError`

The database cannot do what was asked; the message is meant for the user.

#### class `DatabaseManager`

Own the database connection (SQLite or external MySQL/MariaDB) and all queries.

Rows of every model carry the instance name, so several OctoPrint instances can
share one external database.

<details>
<summary>Methods (54)</summary>

_property_ **`external()`**

Whether an external database is configured instead of the local SQLite file.

_property_ **`status()`**

Current database status.

_property_ **`readable()`**

Whether the database can be read in the current status.

_property_ **`writable()`**

Whether the database can be written (status OK).

_property_ **`lastError()`**

The last database error, or None.

_property_ **`schemeVersion()`**

Schema version of the open database.

**`initialize()`**

Opens the database in use; an external one that fails is tried again later.

**`start()`**

Starts the timer that retries an external database and keeps the heartbeat.

**`tick()`**

Tries an unusable external database again, else keeps the heartbeat.

**`close()`**

Stop the timer, free the instance name in a shared database and close it.

**`loadCounters()`**

Returns the counters stored for this instance, or None if there are none
yet.

**`saveCounters(values)`**

Stores the counters of this instance in one transaction.

**`loadCountersUpdated()`**

When the counters of this instance were last saved, or None.

**`loadUsageBaseline(windowStart)`**

The stored counters as they were at windowStart (a datetime).

That is the newest day row saved before it; without one, the oldest row.
Counters are only saved when they change, so no row in between means no
use. added holds the counters that row lacks, as first stored after it.
Returns {"updated": datetime, "counters": dict, "added": {key: {"updated":
datetime, "value": number}}} or None.

**`loadUsageBefore(moment)`**

The stored counters of the newest day row saved before moment (a datetime).

None when there is none: nothing was counted before it.

**`loadTrips()`**

The stored job and trips of this instance, by key (utils/trips.py KEYS).

**`saveTrip(key, entry)`**

Stores the job or a trip: startedAt, endedAt, baseline and final counters.

**`loadPrinterSetup()`**

The facts last detected for this instance and when, or None.

**`savePrinterSetup(facts, detectedAt)`**

Store the detected printer setup of this instance.

**`loadMaintenanceMode()`**

Whether this instance is in maintenance mode, since when and by whom.

**`saveMaintenanceMode(active, since, user)`**

Store the maintenance mode state of this instance.

**`loadFilters()`**

The air filters of this instance, oldest first.

**`createFilter(fields)`**

Stores a new air filter; its run time starts at zero. Returns it with its
id.

**`updateFilter(filterId, fields, forgetBase=False)`**

Changes an air filter; returns it, or None if this instance has no such filter.

forgetBase drops the last reading of a printer counter.

**`deleteFilter(filterId)`**

Deletes an air filter; returns False if there was none.

**`loadParts()`**

The tracked parts of this instance, oldest first.

**`createPart(fields)`**

Stores a new part and returns it with its id.

**`updatePart(partId, fields)`**

Changes a part; returns it, or None if this instance has no such part.

**`deletePart(partId, fields=None)`**

Deletes a part, after writing fields (its closed period); False if none.

**`changeParts(plan)`**

Writes several parts in one transaction (_applyPartPlan).

**`loadGuides()`**

The guides of this instance, oldest first.

**`createGuide(fields)`**

Stores a new guide and returns it with its id.

**`updateGuide(guideId, fields)`**

Changes a guide; returns it, or None if this instance has no such guide.

**`deleteGuide(guideId)`**

Deletes a guide and takes it off every task and part in one transaction.

Returns the changed tasks and parts, or None if this instance has no such guide.

**`loadTasks()`**

All tasks of this instance, oldest first.

**`createTask(fields)`**

Stores a new task and returns it with its id.

**`updateTask(taskId, fields)`**

Changes a task; returns it, or None if this instance has no such task.

**`deleteTask(taskId)`**

Deletes a task, its log entries stay; returns False if there was none.

**`markTaskDone(taskId, fields, entry, counters)`**

Changes the task (new reference, or completed) and logs it in one transaction.

entry holds the LOG_FIELDS; counters are all counters at that moment.
Returns the changed task, or None if this instance has no such task.

**`markTaskDoneWithParts(taskId, fields, entry, counters, plan)`**

markTaskDone and a part swap (_applyPartPlan) in one transaction.

A part created by the swap fills in the id of the entry's partSwap "in".
Returns (task, part result), or (None, None) and writes nothing if this
instance has no such task.

**`loadLog(limit=100, start=None, end=None)`**

The latest log entries of this instance, newest first.

start and end (datetimes) limit them to entries done in [start, end).

**`searchLog(limit=100, offset=0, start=None, end=None, query=None, taskKey=None)`**

One page of this instance's log entries, newest first, and how many match.

start and end (datetimes) limit them to entries done in [start, end);
taskKey ("id:&lt;n&gt;" or "name:&lt;name&gt;") to one task; query to entries whose
task, note, user or parts contain it, case ignored. limit None means all.
Returns (entries, total).

**`logTaskOptions()`**

One option per task in this instance's log, the newest name of each.

Returns [{"key", "name"}] like the task filter of searchLog takes, by name.

**`logCounterKeys()`**

The trigger counters of this instance's log entries, sorted.

**`newestLogIds(taskIds)`**

The id of the newest log entry of each task in taskIds, by task id.

_staticmethod_ **`logTaskKey(taskId, taskName)`**

Key of a task in the log; entries without a task id go by name.

**`info()`**

The database in use, its state and scheme, for the settings dialog.

**`knownInstances()`**

The instances that used the external database, newest heartbeat first.

**`localSummary()`**

What the local SQLite file holds of this instance, for the copy offer.

**`testConnection(settings)`**

Tries the settings with a connection of its own; the database in use stays.

Returns server version and character set, the scheme version and the
instances found, or the reason it failed.

**`dump()`**

SQL text of all the plugin's tables in the external database (MySQL only).

**`copyCommitted(token)`**

Return whether the database copy with this token was committed.

**`copyFromLocal(sourceName=None, checkpoint=None)`**

Copies this instance's rows from the local SQLite file into the external
database.

Runs at start, before anything is loaded. Returns (maps, counts), see
utils/dbcopy.py; raises when there is nothing to copy or the target already
holds this instance's data.

**`upgradeExternalScheme()`**

Upgrades the shared database to this plugin's scheme; returns (from, to).

MySQL commits each table change at once, so every step can run again and the
version is written after each one. Another instance upgrading meanwhile raises
SchemeLocked.

</details>

### `octoprint_MaintenanceManagerProPlus`

OctoPrint-MaintenanceManagerProPlus: track printer wear and plan maintenance.

Counts print time, travel, heater and fan time, filament and more, keeps
maintenance tasks, parts, guides and a log in a database and reports via MQTT.

#### class `MaintenanceManagerProPlusPlugin`

Bases: `MaintenanceManagerProPlusAPI`, `octoprint.plugin.StartupPlugin`, `octoprint.plugin.ShutdownPlugin`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.EventHandlerPlugin`

OctoPrint plugin that tracks printer usage and manages maintenance.

<details>
<summary>Methods (49)</summary>

**`is_template_autoescaped()`**

Enable autoescaping for the plugin's templates.

**`initialize()`**

Open the database and create the services once OctoPrint has injected
everything.

**`databaseRestartRequired()`**

True when the saved database settings differ from the ones in use.

**`databaseStatusPayload()`**

The database in use and its state, for the banner and the settings.

**`push_database_status()`**

Send the database status to the browser clients, if there is one.

**`activeCounters()`**

The counted keys of the printer setup; None counts and shows everything.

**`hasFilamentChanger()`**

Whether the printer has a filament changer; taken as yes before its setup is
known.

**`fanInfo()`**

Every fan of the printer setup (id, role, tool, assumed), for the labels.

**`filterInfo()`**

Every air filter (id, name, place, source, ref, manual, running), for the
UI.

**`partInfo(counters=None)`**

Every tracked part with its totals, for the UI.

**`partMetrics(counters)`**

The totals of every tracked part by id, for the live push.

**`partMqttInfo(counters)`**

(id, name, place, totals) of every installed part, for MQTT.

**`partsLoaded()`**

Return whether the tracked parts are loaded (True while there is no part
service).

**`push_parts()`**

Sends the tracked parts to the browser clients.

**`guideInfo()`**

Every guide, for the UI.

**`push_guides()`**

Sends the guides to the browser clients.

**`buildPlateInfo()`**

The build plate check for the UI, None before the plugin is set up.

**`printer_connected()`**

Whether the printer is connected and answers; this is taken as switched on.

**`filter_tick()`**

Runs on the counter timer: works out which air filters run, counts the filament
changes the printer reports and hands steady temperatures and the chamber heater
read by the plugin itself on.

**`set_filter_manual(filterId, on)`**

Switches an air filter run by hand, as asked via MQTT; False if it cannot
be.

**`maintenanceModeInfo()`**

The maintenance mode for the UI: active, since and user.

**`maintenanceModeActive()`**

Return whether the maintenance mode is on.

**`set_maintenance_mode(on, user=None, source=SOURCE_MQTT)`**

Switches the maintenance mode, as asked via MQTT; False if it cannot be.

Nobody can be asked here, so a loaded file that is not printing is unloaded.

**`get_before_request_handlers(*args, **kwargs)`**

Refuses file loads and print starts via the API in maintenance mode.

**`get_custom_events(*args, **kwargs)`**

Register the plugin's custom events (maintenance mode, job report).

**`on_counters_changed(active)`**

The printer setup counts other counters now.

**`instanceName()`**

The name of this OctoPrint instance, as kept in the database.

**`on_after_startup()`**

Register the temperature listener and start the services after startup.

**`on_shutdown()`**

Stop the listeners and services and save the counters before shutdown.

**`get_sorting_key(context=None)`**

Shut down before OctoPrint-MQTT, so the offline status still goes out.

**`mqtt_tick()`**

Runs on the counter timer; True when the counters must be republished.

**`update_maintenance_stats(values, trips=None)`**

Publishes the counters; False when the broker should get them later.

**`push_counters(values, trips=None)`**

Sends the counters, the job and the trips to the browser clients.

**`push_tasks(states, immediate=False)`**

Sends the task states to the browser clients and, via MQTT, on.

immediate marks a change by the user, published without waiting.

**`push_changed_tasks(values)`**

Sends new alerts and pushes the task states if they changed.

Runs on every timer tick: the day intervals move on with the time, not
only with the counters. Alerts come first, so the push has their time.

**`send_alerts(alerts)`**

Tells the browsers and MQTT that tasks became due soon or due.

**`warn_at_print_start()`**

Tells the browsers that a print started while tasks are due.

Covers starts from the printer's display, another UI or the API; a start
from OctoPrint's UI has asked already (onBeforePrintStart).

**`on_event(event, payload)`**

Forward OctoPrint events to the services that track or react to them.

**`filePreprocessorHook(path, file_object, *args, **kwargs)`**

Copies G-code uploads while the printer's storage cannot hand files back.

**`capabilityReportHook(comm_instance, capabilities, *args, **kwargs)`**

Firmware capability hook: pass the M115 capabilities to the printer setup.

**`sentGCodeHook(comm_instance, phase, cmd, cmd_type, gcode, *args, **kwargs)`**

G-code sent hook: count travel from the command and track fan commands.

**`get_additional_permissions(*args, **kwargs)`**

Register the plugin's manage permission.

**`get_settings_defaults()`**

Return the default plugin settings.

**`get_settings_restricted_paths()`**

Restrict the database password to admins.

**`on_settings_save(data)`**

Save the settings and apply them; database changes take effect after a
restart.

**`get_template_configs()`**

Register the navbar, tab and settings templates.

**`get_template_vars()`**

Expose MQTT defaults and limits to the templates.

**`get_assets()`**

Return the plugin's JavaScript and CSS assets.

**`get_update_information()`**

Provide the softwareupdate check configuration for this plugin.

</details>

### `octoprint_MaintenanceManagerProPlus.api.MaintenanceManagerProPlusAPI`

Blueprint API mixin: counters, tasks, schedule, log, parts, guides and settings.

Each route returns JSON; changes require the plugin's manage permission, settings
routes the settings or admin permission.

#### class `MaintenanceManagerProPlusAPI`

Bases: `octoprint.plugin.BlueprintPlugin`

Blueprint routes of the plugin, mixed into the plugin class.

<details>
<summary>Methods (47)</summary>

_staticmethod_ **`countersPayload(values)`**

Raw counters for the UI: seconds, millimetres and a Unix timestamp.

The browser formats them, so units and date follow the viewer's settings.

_staticmethod_ **`counterFields(values)`**

The raw counters of a snapshot, a job or a trip.

_classmethod_ **`tripsPayload(trips)`**

The job (None before the first print) and the trips, by key.

_staticmethod_ **`taskPayload(task)`**

A task for the UI, with its due state when it has one; dates as Unix
timestamps.

_staticmethod_ **`alertPayload(alert)`**

A task that became due soon or due, for the browsers.

_staticmethod_ **`logPayload(entry)`**

Return a maintenance log entry as JSON-ready dict for the UI.

_staticmethod_ **`maintenanceModePayload(state)`**

The maintenance mode for the UI; since is the last switch, user who made it.

_staticmethod_ **`jobPayload(error)`**

The job that keeps the maintenance mode off (a JobLoaded).

**`tasksPayload(states)`**

Return the given task states as JSON-ready list for the UI.

_classmethod_ **`scheduleTaskPayload(task)`**

An open task with when it falls due and the average use of its counter.

**`getMqttStatus()`**

Route: `GET /mqtt/status`

Return the MQTT connection status; requires the settings permission.

**`getCounters()`**

Route: `GET /counters`

Return counters, trips, active counters, fans, filters and part metrics.

**`handleDatabaseUnavailable(error)`**

Answer 503 with the error and database status when the database is
unavailable.

**`getDatabase()`**

Route: `GET /database`

Return the database settings and status; requires the settings permission.

**`testDatabase()`**

Route: `POST /database/test`

Test the given database connection settings; requires the settings
permission.

**`upgradeDatabase()`**

Route: `POST /database/upgrade`

Upgrade the shared external database schema; requires the admin permission.

**`dumpDatabase()`**

Route: `GET /database/dump`

Download a dump of the shared database; requires the admin permission.

**`getMaintenanceMode()`**

Route: `GET /maintenancemode`

Return the maintenance mode state and whether the user may change it.

**`switchMaintenanceMode()`**

Route: `POST /maintenancemode`

Switch the maintenance mode on or off.

**`getPrinterSetup()`**

Route: `GET /printersetup`

Return the stored printer setup; requires the settings permission.

**`detectPrinterSetup()`**

Route: `POST /printersetup/detect`

Detect the printer setup from the connected printer; requires settings
permission.

**`createFilter()`**

Route: `POST /filters`

Create an air filter from the request body.

**`updateFilter(filterId)`**

Route: `PUT /filters/<int:filterId>`

Update an air filter from the request body.

**`deleteFilter(filterId)`**

Route: `DELETE /filters/<int:filterId>`

Delete an air filter.

**`switchFilter(filterId)`**

Route: `POST /filters/<int:filterId>/manual`

Switch an air filter's fan on or off.

**`resetTrip(key)`**

Route: `POST /trips/<key>/reset`

Reset a trip counter.

**`getTasks()`**

Route: `GET /tasks`

Return all tasks with their state and the counters available for tasks.

**`createTask()`**

Route: `POST /tasks`

Create a maintenance task from the request body.

**`updateTask(taskId)`**

Route: `PUT /tasks/<int:taskId>`

Update a maintenance task from the request body.

**`deleteTask(taskId)`**

Route: `DELETE /tasks/<int:taskId>`

Delete a maintenance task.

**`markTaskDone(taskId)`**

Route: `POST /tasks/<int:taskId>/done`

Mark a task as done, optionally swapping a tracked part at the same time.

**`repeatTask(taskId)`**

Route: `POST /tasks/<int:taskId>/repeat`

Bring a completed one-time task back; it counts from now.

**`getSchedule()`**

Route: `GET /schedule`

Return the tasks falling due between the ``start`` and ``end`` timestamps.

**`getLog()`**

Route: `GET /log`

Return a page of the maintenance log, filtered by the query parameters.

**`exportLog()`**

Route: `POST /log/export`

The filtered history as a file; the browser names columns and counters.

**`getBuildPlate()`**

Route: `GET /buildplate`

Return the build plate state, including a pending mismatch warning.

**`dismissBuildPlate()`**

Route: `POST /buildplate/dismiss`

Dismiss the build plate mismatch warning.

**`getGuides()`**

Route: `GET /guides`

Return all maintenance guides.

**`createGuide()`**

Route: `POST /guides`

Create a maintenance guide from the request body.

**`updateGuide(guideId)`**

Route: `PUT /guides/<int:guideId>`

Update a maintenance guide from the request body.

**`deleteGuide(guideId)`**

Route: `DELETE /guides/<int:guideId>`

Delete a maintenance guide.

**`getParts()`**

Route: `GET /parts`

Return all tracked parts.

**`createPart()`**

Route: `POST /parts`

Create a tracked part from the request body.

**`updatePart(partId)`**

Route: `PUT /parts/<int:partId>`

Update a tracked part from the request body.

**`deletePart(partId)`**

Route: `DELETE /parts/<int:partId>`

Delete a tracked part.

**`installPart(partId)`**

Route: `POST /parts/<int:partId>/install`

Install a tracked part in the printer.

**`removePart(partId)`**

Route: `POST /parts/<int:partId>/remove`

Remove a tracked part from the printer.

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`timestamp(value)`**

Return a datetime as Unix timestamp, or None for no value.

</details>

### `octoprint_MaintenanceManagerProPlus.api`

Blueprint API of the plugin.

### `octoprint_MaintenanceManagerProPlus.models.AirFilterModel`

Database model of the air filters.

#### class `AirFilterModel`

Bases: `BaseModel`

An air filter of one instance: what it runs on and the seconds it ran.

A deleted filter keeps its row (deleted set), so its id is never given again and
tasks left on its counter never move to another filter.

### `octoprint_MaintenanceManagerProPlus.models.BaseModel`

Base class of the plugin's database models.

#### class `BaseModel`

Bases: `Model`

Base model with an auto id and a creation time; table names get the ``mmpp_``
prefix.

#### Functions

<details>
<summary>Functions (1)</summary>

**`make_table_name(model_class)`**

Return the table name of a model: ``mmpp_`` plus the lower-case class name.

</details>

### `octoprint_MaintenanceManagerProPlus.models.CountersModel`

Database model of the counters of each instance.

#### class `CountersModel`

Bases: `BaseModel`

One row per OctoPrint instance; a new counter is a new column (scheme upgrade).

### `octoprint_MaintenanceManagerProPlus.models.FanTimeModel`

Database model of the fan run times.

#### class `FanTimeModel`

Bases: `BaseModel`

Run time of one fan of one instance; a new fan is a new row, not a column.

### `octoprint_MaintenanceManagerProPlus.models.GuideModel`

Database model of the maintenance guides.

#### class `GuideModel`

Bases: `BaseModel`

A link to a maintenance or support document of one instance.

### `octoprint_MaintenanceManagerProPlus.models.HeaterTimeModel`

Database model of the heater on-times.

#### class `HeaterTimeModel`

Bases: `BaseModel`

On-time of one heater of one instance; a new heater is a new row, not a column.

### `octoprint_MaintenanceManagerProPlus.models.InstanceModel`

Database model of the OctoPrint instances using the database.

#### class `InstanceModel`

Bases: `BaseModel`

One row per OctoPrint instance using the database; tells a shared name apart.

### `octoprint_MaintenanceManagerProPlus.models.MaintenanceLogModel`

Database model of the maintenance log.

#### class `MaintenanceLogModel`

Bases: `BaseModel`

One done maintenance task; kept when the task is deleted.

### `octoprint_MaintenanceManagerProPlus.models.MaintenanceModeModel`

Database model of the maintenance mode state.

#### class `MaintenanceModeModel`

Bases: `BaseModel`

Whether the printer of one instance is being serviced, since when and by whom.

### `octoprint_MaintenanceManagerProPlus.models.MaintenanceTaskModel`

Database model of the maintenance tasks.

#### class `MaintenanceTaskModel`

Bases: `BaseModel`

A maintenance task of one instance, due on a counter interval, a day interval or
both.

### `octoprint_MaintenanceManagerProPlus.models.MotorTravelModel`

Database model of the travel of motors that drive several axes.

#### class `MotorTravelModel`

Bases: `BaseModel`

Travel of one motor of one instance that drives several axes; a motor is a row.

### `octoprint_MaintenanceManagerProPlus.models.PartModel`

Database model of the tracked parts.

#### class `PartModel`

Bases: `BaseModel`

A tracked part of one instance: stocked, installed at a place or retired.

A deleted part keeps its row (deleted set), so its number is never given again
and tasks left on its counters never move to another part.

### `octoprint_MaintenanceManagerProPlus.models.PluginMetaDataModel`

Database model of the plugin's metadata, such as the schema version.

#### class `PluginMetaDataModel`

Bases: `BaseModel`

A key/value pair of plugin metadata, such as the database schema version.

### `octoprint_MaintenanceManagerProPlus.models.PrinterSetupModel`

Database model of the detected printer setup.

#### class `PrinterSetupModel`

Bases: `BaseModel`

What the last connection told about the printer of one instance.

### `octoprint_MaintenanceManagerProPlus.models.ToolCountersModel`

Database model of the per tool head counters.

#### class `ToolCountersModel`

Bases: `BaseModel`

The counters of one tool head of one instance; a head is a row.

### `octoprint_MaintenanceManagerProPlus.models.TripModel`

Database model of the job and trip counters.

#### class `TripModel`

Bases: `BaseModel`

The job and the trip counters of one instance: the counters they start from.

### `octoprint_MaintenanceManagerProPlus.models.UsageDayModel`

Database model of the daily counter snapshots used by the schedule.

#### class `UsageDayModel`

Bases: `BaseModel`

The trigger counters at the last save of a day; the schedule projects from them.

### `octoprint_MaintenanceManagerProPlus.models`

Peewee database models of the plugin, one table per model.

### `octoprint_MaintenanceManagerProPlus.services.AirFilterService`

Air filters: their definitions, what their sources report and when they run.

#### class `FilterNotFound`

Bases: `KeyError`

This instance has no air filter with that id.

#### class `FilterNotManual`

Bases: `ValueError`

The air filter is not switched by hand.

#### class `FiltersReadOnly`

Bases: `RuntimeError`

The stored counters could not be read, so no filter can be stored.

#### class `AirFilterService`

Track air filters: their run time from fan, temperature or Panda Breath inputs.

<details>
<summary>Methods (20)</summary>

**`initialize()`**

Load the stored air filters from the database.

**`start()`**

Listens to the Panda Breath plugin's status messages.

**`shutdown()`**

Unregister the Panda Breath message receiver and stop tracking.

**`definitions()`**

Every air filter, oldest first.

**`get(filterId)`**

Return a copy of an air filter, or None if it does not exist.

**`info()`**

The filters for the UI and MQTT: id, name, place, source, ref, manual,
running.

**`sourceFanIds()`**

The fans counted filters run on; they are read even when not counted.

**`klipperObjects()`**

The Klipper objects the counted filters need, with their fields.

**`noteFanSpeeds(speeds)`**

Store the latest fan speeds with their time.

**`noteTemperatures(data)`**

Takes a temperature update: heaters with a target and the bed temperature.

**`noteKlipperStatus(status, names=None)`**

Takes what Klipper reported for klipperObjects(); None when nothing came.

**`onPluginMessage(plugin, data, permissions=None)`**

Takes the Panda Breath plugin's status; called for every plugin's messages.

**`connected()`**

A new connection: what the printer reported before no longer counts.

**`disconnected()`**

The printer went away: forget what it reported, as on a new connection.

**`setActive(active)`**

Takes the counted keys of the printer setup; None counts every filter.

A switched-off filter forgets its printer counter reading, so the time it was
off is not counted when it comes back.

**`tick()`**

Works out which filters run and hands that on; runs every second.

**`create(fields)`**

Adds a filter from validated fields (utils/filtertime.validateFilter).

**`update(filterId, fields)`**

Changes a filter's name, place and source; its run time stays.

**`delete(filterId)`**

Deletes a filter and its run time.

**`setManual(filterId, on)`**

Switches a filter run by hand; returns whether it changed.

</details>

### `octoprint_MaintenanceManagerProPlus.services.BuildPlateService`

Build plates: reads which plate a print asks for and checks it against the bed.

The plate comes from the print file (utils/slicerplate.py). Files that OctoPrint
streams itself are read here; the files of Bambu, Moonraker and SD card prints
reach this service through JobTravelService, which fetches them anyway. When the
file asks for another plate than the installed one, the browsers get a lasting
warning, or the plate is swapped for the print (setting buildPlateMode).

#### class `BuildPlateService`

Track the installed build plate and warn when a print expects another one.

<details>
<summary>Methods (10)</summary>

**`initialize()`**

Load the stored build plate state from its JSON file.

**`mode()`**

Return the configured build plate mode.

**`usesSlicerType()`**

Whether the slicer's plate type counts; else only the user's mark.

**`jobStarted(connection)`**

A print started; its file is read here when OctoPrint has it on disk.

**`noteFile(path)`**

The G-code of the running print, fetched elsewhere (JobTravelService).

**`plateInfo(info, startedAt=None)`**

What the print file asks for (slicerplate.readPlateInfo); startedAt names
the print it belongs to, None the running one.

**`partsChanged()`**

Drops the warning once the plate it asks for is installed.

**`dismiss()`**

Closes the warning; False when there is none.

**`payload()`**

For the browsers: mode, plates at the bed, last detection, open warning.

**`reportFor(job)`**

The plate a finished print asked for, for its maintenance report.

</details>

### `octoprint_MaintenanceManagerProPlus.services.ChamberHeaterService`

Chamber heater on-time from a source OctoPrint's temperatures do not carry.

A Klipper heater picked by name is read with the fan query (FanService); a Panda
Breath run by the OctoPrint-PandaBreath plugin is followed by its status messages.
A chamber heater OctoPrint reports itself counts from its temperature updates.

#### class `ChamberHeaterService`

Track the chamber heater's run time from Klipper or Panda Breath inputs.

<details>
<summary>Methods (11)</summary>

**`__init__(plugin, trackingService, chamberHeater, logger=None, clock=None)`**

chamberHeater returns the counted chamber heater (PrinterSetupService).

**`start()`**

Listens to the Panda Breath plugin's status messages.

**`shutdown()`**

Unregister the Panda Breath message receiver and stop tracking.

**`klipperObjects()`**

The Klipper heater to read with the fans, with its fields.

**`noteKlipperStatus(status, names=None)`**

Takes what Klipper reported for klipperObjects(); None when nothing came.

**`noteTemperatures(data)`**

Takes a temperature update; the Panda Breath's auto mode follows the bed.

**`onPluginMessage(plugin, data, permissions=None)`**

Takes the Panda Breath plugin's status; called for every plugin's messages.

**`connected()`**

A new connection: what the printer reported before no longer counts.

**`disconnected()`**

The printer went away: forget what it reported, as on a new connection.

**`state()`**

Whether the chamber heater read here is on; None when unknown or not read
here.

**`tick()`**

Hands the chamber heater's state on; runs every second.

</details>

### `octoprint_MaintenanceManagerProPlus.services.FanService`

Reads the fan speeds and hands them to the tracking service and the air filters.

The fans the air filters run on are read as well; only the counted fans reach the
fan run time. Klipper objects the air filters and the chamber heater need come with
the same query.

#### class `FanService`

Track fan run times from G-code, Klipper or the printer's reported fan speeds.

<details>
<summary>Methods (9)</summary>

**`start()`**

Start polling the fan speeds.

**`shutdown()`**

Stop polling and report all fans as stopped.

**`connected()`**

A new connection: fans start stopped, Klipper names are read again.

**`disconnected()`**

The printer went away: all fans count as stopped, as on a new connection.

**`noteGCode(line)`**

Takes a G-code line sent to a serial printer; M106/M107 change a fan at
once.

**`noteFans(speeds)`**

Takes speeds of M106 fans by id, sent or read in the file the printer
prints.

**`noteTemperatures(data)`**

Takes a temperature update; an assumed hotend fan follows its hotend.

**`poll()`**

Reads every counted fan once; runs on the timer.

**`readSpeeds()`**

The speeds of the fans to read of a Bambu or Moonraker printer.

</details>

### `octoprint_MaintenanceManagerProPlus.services.FilamentService`

Counts filament changes a Bambu printer without a filament changer reports.

#### class `FilamentService`

Counts every filament unloading as a filament change.

Without a filament changer the print file names no slots, so the changes made on the
printer are the only ones. With one the print file tells them.

<details>
<summary>Methods (1)</summary>

**`tick()`**

Counts an unloading once, when it starts; runs on the counter timer.

</details>

### `octoprint_MaintenanceManagerProPlus.services.GuideService`

Guides: links to maintenance and support documents, tied to tasks and parts.

#### class `GuideNotFound`

Bases: `KeyError`

This instance has no guide with that id.

#### class `GuideService`

Keep the maintenance guides and their links to tasks and parts.

<details>
<summary>Methods (8)</summary>

**`initialize()`**

Load the stored guides from the database.

**`records()`**

Every guide, oldest first.

**`ids()`**

Return the ids of all guides.

**`get(guideId)`**

Return a guide by id, or None if it does not exist.

**`info()`**

Every guide for the UI and the API.

**`create(data)`**

Validate and store a new guide.

**Returns:** The created guide.

**`update(guideId, data)`**

Validate and store changes to a guide.

**Raises**

- `GuideNotFound`: No guide has this id.

**`delete(guideId)`**

Deletes a guide; the tasks and parts that linked to it lose the link.

</details>

### `octoprint_MaintenanceManagerProPlus.services.JobTravelService`

Counts axis and extruder travel of prints whose G-code OctoPrint does not send.

Bambu and Moonraker pass on no G-code, so the job's file is fetched and followed up
to the point the printer has reached: Klipper's byte position, Bambu's layer. A
serial printer printing from its SD card reports its byte position too; its file
cannot be fetched, so the support points kept from the upload stand in for it. The
fan commands of such a file go to FanService, as OctoPrint does not send them.
Moves sent by hand (jog, terminal) are not counted on Bambu and Moonraker.

#### class `JobTravelService`

Count the travel of prints on Bambu and Moonraker printers from their files.

<details>
<summary>Methods (8)</summary>

**`start()`**

Clear the working folder and start polling the print progress.

**`shutdown()`**

Stop polling and book the travel the running print reached so far.

**`connected()`**

Note the time of a new printer connection.

**`jobStarted(path=None)`**

A print of the file at path started; on Bambu and Moonraker it is fetched and
followed, from a serial printer's SD card its upload's support points.

**`isFollowing()`**

Whether a print is followed, or its file still fetched for that.

**`jobDone()`**

A print finished; book its full travel.

**`jobStopped()`**

A print failed, was cancelled or the printer went away.

**`poll()`**

Follows the file to the printer's progress; runs on the timer.

</details>

### `octoprint_MaintenanceManagerProPlus.services.MaintenanceModeService`

Maintenance mode: while it is on, OctoPrint loads no file and starts no print.

#### class `JobLoaded`

Bases: `Exception`

The mode stays off: a print runs (printing) or a file is still loaded.

#### class `MaintenanceModeService`

Switch the maintenance mode, store it and log every switch.

<details>
<summary>Methods (4)</summary>

**`initialize()`**

Loads the stored state; None means the state has not been verified.

_property_ **`active()`**

Read on every API request, so it takes no lock.

**`state()`**

active, since (the last switch) and user (who switched last).

**`set(on, user=None, source=SOURCE_API, unload=False)`**

Switches the mode; returns whether it changed.

unload takes a loaded file out first. Raises JobLoaded while a job is in the
way, and if the state cannot be stored.

</details>

### `octoprint_MaintenanceManagerProPlus.services.MqttService`

MQTT for MaintenanceManagerProPlus: counters, task states, alerts, discovery.

#### class `MqttService`

Publish the plugin's counters and state via OctoPrint-MQTT.

<details>
<summary>Methods (9)</summary>

**`identity()`**

Return the MQTT identity (topics, instance name) built from the settings.

**`start(pluginManager, legacyTopics=())`**

Start publishing with the current settings.

**Parameters**

- `pluginManager`: OctoPrint's plugin manager, to find OctoPrint-MQTT.
- `legacyTopics`: Topics of older versions to clear.

**`reconfigure()`**

Apply changed MQTT settings.

**`statusInfo()`**

Return the MQTT connection status for the settings dialog.

**`shutdown()`**

Stop publishing and send the offline status.

**`publishCounters(values, trips=None)`**

True when sent or nothing is to be sent; False to try again later.

**`noteTasks(states, immediate=False)`**

Takes the latest task states; the next tick publishes them.

**`publishAlert(alert)`**

Sends an alert; one the broker can't take now waits for the next tick.

**`tick()`**

Runs on the counter timer; True when the counters must be republished.

</details>

### `octoprint_MaintenanceManagerProPlus.services.PartService`

Tracked parts: stock, installs and removals, and what each part counted.

#### class `PartNotFound`

Bases: `KeyError`

This instance has no part with that id.

#### class `PartsReadOnly`

Bases: `RuntimeError`

The stored counters could not be read, so no part can be stored.

#### class `PartStateError`

Bases: `ValueError`

The part cannot do that in its state; messages says why.

#### class `PartService`

Keep the tracked parts (nozzles, belts, plates, ...) and their usage.

<details>
<summary>Methods (22)</summary>

**`initialize()`**

Load the stored parts from the database.

**`records()`**

Every part, oldest first.

**`get(partId)`**

Return a part by id, or None if it does not exist.

**`counts(partId)`**

Whether tasks can count on the part: it exists and is not retired.

**`withMetrics(counters)`**

counters with the totals of every part ("partMetrics").

**`metrics(counters)`**

The totals of every part, by id (a string).

**`taskKeys(counters=None)`**

Return the part counters a task may use: those of stocked and installed
parts.

**`rateKeys()`**

Map each installed part counter to the counter key of its place.

**`places(counters=None)`**

Where a part can go: what the printer setup counts (else every counter),
plus where parts are installed now.

**`info(counters=None)`**

Every part for the UI and the API, with its totals; dates as Unix time.

**`mqttInfo(counters)`**

(id, name, place, totals) of every installed part, for MQTT and HA.

**`installedAt(place)`**

The parts installed at a place, oldest first.

**`writing()`**

Holds the write lock, for a done task that swaps a part.

**`create(data)`**

Adds a part, in stock or installed at a place, maybe since a past date.

morePlaces installs further pieces, each a part of its own. spares sets the
unused pieces in stock next to an installed one, like update; a new entry takes
the purchase date too, the pieces came together.

**`update(partId, data)`**

Changes a part's name, part number, notes, quantity and purchase data.

morePlaces installs further pieces of an installed part, each a part of its
own, since moreInstalledAt. installedAt corrects since when an installed part is
in place. spares sets the unused pieces in stock of an installed or used part:
their entry is added, changed or, at 0, deleted.

**`delete(partId)`**

Deletes a part; its number is never given again.

**`install(partId, data)`**

Installs a stocked part (or moves an installed one) at a place.

It may replace a part installed there, which goes to stock or is retired;
moveTasks hands the tasks on that part's counters to this one. From an entry
with several pieces one is split off as a new part.

**`remove(partId, data)`**

Takes a part out to stock or retires it; a retired part may return to stock.

**`planSwap(data, counters, now)`**

The part plan of a done task that swaps a part; writes nothing.

Returns (plan for the database, partSwap for the log entry). The new part
takes the place of the old one; the tasks on the old part follow it.

**`swapPlate(inId, baseline, at)`**

Installs the build plate a print asked for in place of the installed
plates, which go to stock; both sides of the swap are taken at the print's
start (baseline: its counters, at: its Unix time), so the print counts for
the new plate. Tasks stay with their plates. Returns the plates taken out.

**`applyResult(result)`**

Takes the parts a done task with a part swap wrote.

**`storeParts(parts)`**

Takes parts changed elsewhere (a deleted guide taken off them).

</details>

### `octoprint_MaintenanceManagerProPlus.services.PrinterSetupService`

Printer setup: detects the parts of the connected printer and which counters count.

#### class `PrinterSetupService`

Work out which counters apply to the printer from its profile and capabilities.

<details>
<summary>Methods (24)</summary>

**`initialize()`**

Load the stored printer setup from the database.

**`profile()`**

Return the current printer profile, or an empty dict if it cannot be read.

**`disabled()`**

Return the counters the user disabled.

**`enabled()`**

Return the counters the user enabled.

**`overrides()`**

Return the user's overrides of the detected setup.

**`facts()`**

Return a copy of the detected printer facts.

**`activeCounters()`**

The counted keys in display order; None before the first apply.

**`toolConfig()`**

(tool heads, filament changer) as last applied; one head before that.

**`countedHeads()`**

How many tool heads count print time and prints apart, as last applied.

**`hasFilamentChanger()`**

Whether the printer has a filament changer, as detected or set by the user.

**`countsUnloading()`**

Whether a filament unloading the printer reports is a filament change.

**`motorModel()`**

The motor model as last applied; None counts the axes only.

**`countedHeaters()`**

The OctoPrint heater names whose on-time is counted from its temperatures.

A chamber heater read by the plugin itself is left out here.

**`chamberHeater()`**

The counted chamber heater as last applied: kind, name, value, ...

Its kind is None when no chamber heater is counted.

**`fans()`**

Every fan of the printer, in display order.

**`countedFans()`**

The fans whose run time is counted.

**`airFilters()`**

Return the configured air filters, or an empty list if they cannot be read.

**`filterChoices()`**

The sources an air filter can run on with this printer.

**`apply()`**

Works the counted counters out anew; hands them on when they changed.

**`noteCapabilities(capabilities)`**

Takes the serial firmware's capability report and reads the setup again.

**`noteSerialFan(index)`**

A serial printer used a further M106 fan; it is listed from now on.

**`detectSoon()`**

Reads the connector's data a few times after a connect, until complete.

**`detect()`**

Reads what the connected printer tells; None while none is connected.

**`payload(taskUsage=None)`**

What the settings tab shows: connection, profile, properties and parts.

</details>

### `octoprint_MaintenanceManagerProPlus.services.SdUploadService`

Keeps the support points of G-code files uploaded to a serial printer's SD card.

The serial connector cannot read a file on the card back, so the upload is copied on
its way through OctoPrint (wrapUpload). FILE_ADDED tells where it went: a copy for the
card is analysed in the background (utils/sdprint.py), any other copy is dropped. The
result is kept per file on the card, across restarts.

OctoPrint fires FILE_ADDED when the transfer to the card starts, so the analysis may
still run when the print starts; isPending() tells that apart from an unknown file.

#### class `TeeStream`

Bases: `io.RawIOBase`

Passes a stream on and writes a copy of everything read to copyFile.

onEnd(complete) is called once: True when the source ran dry, False when the
stream was closed before.

<details>
<summary>Methods (3)</summary>

**`readable()`**

Return True: the stream can be read.

**`readinto(buffer)`**

Read into ``buffer`` and write a copy of the data to the copy file.

**Returns:** The number of bytes read; 0 at the end of the source.

**`close()`**

Close the source and end the copy as incomplete, if not ended yet.

</details>

#### class `SdUploadService`

Analyse G-code files copied to the printer's SD card for travel counting.

<details>
<summary>Methods (7)</summary>

**`start()`**

Removes copies left by uploads OctoPrint did not see end.

**`wrapUpload(path, fileObject)`**

Takes a copy of an upload; returns the file object to hand on.

**`onFileAdded(storage, path)`**

Analyses the copy of a file that went to the card, drops any other.

**`onTransferFailed(path)`**

The file never got onto the card complete; its analysis is dropped.

**`onFileRemoved(storage, path)`**

Delete the stored analysis of a file removed from the printer.

**`lookup(path)`**

The analysis of a file on the card, or None.

**`isPending(path)`**

Whether the upload of this file is still copied or analysed.

</details>

### `octoprint_MaintenanceManagerProPlus.services.TaskService`

Maintenance tasks: storage, references and due state.

#### class `TaskNotFound`

Bases: `KeyError`

This instance has no task with that id.

#### class `TaskCompleted`

Bases: `ValueError`

The one-time task is already completed.

#### class `TaskService`

Keep the maintenance tasks, their due state and the maintenance log.

<details>
<summary>Methods (20)</summary>

**`initialize()`**

Loads the tasks; on failure the list stays empty until loaded again.

**`availableCounters(counters=None)`**

Return the counters a task can use, including those of tracked parts.

**`counterUsage()`**

How many open tasks each counter triggers, by counter key.

**`states(counters=None)`**

Every task with its due state, oldest first; completed tasks have none.

**`openStateInputs()`**

The open tasks as taskState takes them, oldest first.

**`changedStates(counters=None, force=False)`**

The states if they differ from the last call (or force is set), else None.

**`dueTasks(counters=None)`**

Open tasks with alerts on that are due now, for the print start warning.

**`checkAlerts(counters=None)`**

Stores every task that climbed to soon or due and returns the alerts.

Runs on every timer tick. The states are worked out under the lock, so a
task done at the same moment is never alerted with its old state. Tasks
with alerts off are stored as well, but not returned.

**`log(limit=100)`**

Return the latest maintenance log entries.

**`history(limit=100, offset=0, start=None, end=None, query=None, task=None)`**

One page of the task history and what its filter offers.

start and end are Unix timestamps; task is a log task key; limit None
means all. Returns entries (newest first), total (how many match), tasks
(one filter option per logged task), repeatable (by task id: the newest
entry of each completed one-time task, which can add it again) and
counterKeys (the trigger counters of the whole log).

**`schedule(start, end)`**

What the schedule shows between start and end (Unix timestamps).

done: the log entries of that span; tasks: every open task with its due
state, when it falls due (forecast) and the average use of its counter (rate).

**`forecasts(states, counters=None, rates=None, now=None)`**

When each open task of states falls due, by task id.

**`usageRates(counters, now)`**

Return the average daily use of each counter over the rate window.

**`create(data, used=0.0)`**

Adds a task; it counts from now, a given lastDone moves the day interval back.

used is what the counter part has used already (an air filter that ran before).
A part counter counts from the part's installation.

**`update(taskId, data)`**

Changes a task; a new counter starts counting from now, the rest keeps its
reference.

**`delete(taskId)`**

Delete a task.

**Raises**

- `TaskNotFound`: No task has this id.

**`markDone(taskId, data, countersPayload, user=None)`**

Logs the task as done with what it used since it was last done.

The log entry keeps the parts used: those of the request, else the task's.
A recurring task starts again: its counter from the current value, its
days from the done date. A one-time task is completed instead.
countersPayload is the JSON form of the counters kept in the log entry;
user is who marked it done.

**`markDoneWithSwap(taskId, data, countersPayload, partService, swap, user=None)`**

markDone that also swaps a tracked part (PartService.planSwap), in one
transaction. Returns (task, part result); the tasks on the old part follow
the new one and count again from zero. Call it holding partService.writing().

**`storeTasks(tasks)`**

Takes tasks changed elsewhere (moved to another part's counters).

**`repeat(taskId)`**

Brings a completed one-time task back; it counts from now.

</details>

### `octoprint_MaintenanceManagerProPlus.services.TemperatureListener`

Hands OctoPrint's temperature updates to the tracking service.

#### class `TemperatureListener`

Bases: `PrinterCallback`

Printer callback that counts heater time and passes temperatures on.

<details>
<summary>Methods (3)</summary>

**`__init__(trackingService, heaters=lambda: None, listeners=(), logger=None, clock=None)`**

heaters returns the names to count, or None for every reported heater;
listeners get every update as reported (hotend fans, air filters).

**`on_printer_add_temperature(data)`**

Pass a temperature update to the listeners and count the heater time.

**`repeat(currentTemperatures)`**

Hands the current temperatures on again when no update came for a while.

Runs on the timer while the printer is connected; currentTemperatures returns
them as OctoPrint holds them.

</details>

### `octoprint_MaintenanceManagerProPlus.services.TrackingService`

Track the printer's counters: print time, travel, heater, fan and filter time.

#### class `CountersReadOnly`

Bases: `RuntimeError`

The stored counters could not be read, so nothing is written until the next
start.

#### class `TrackingService`

Count printer usage and store the counters in the database.

<details>
<summary>Methods (43)</summary>

**`initialize(database, logger=None)`**

Load the counters from the database and start the storage timer.

**`shutdown()`**

Stop the storage timer and save the counters.

**`reloadFromDatabase()`**

Loads the stored counters again once the database has become usable.

Counted while it was not: dropped where stored counters exist, kept on an
empty database. Returns False when the counters still cannot be read.

_property_ **`file()`**

The print's file as it was started; a connector may drop its folder later.

_property_ **`printed()`**

Whether the print got as far as printing; before that it moved nothing.

**`startTracking(file=None)`**

Starts a print; returns False when the running one only goes on.

Some connectors report a resumed print as started again, and everything twice
while a lost connection lingers.

**`notePrinterState(stateId)`**

Follows the printer's state; returns True when the print ended unreported.

A connector may leave out the events of a pause, and the end of a print cancelled
during one. The state tells both on every connector. An end that is reported
arrives before the printer turns idle.

**`pauseTracking()`**

Pause the print time tracking (print paused).

**`resumeTracking()`**

Resume the print time tracking after a pause.

**`stopTracking()`**

Ends the print; returns the ended job, or None if it was already stopped.

**`counts(key)`**

Return whether the counter is active (all count while none are set).

**`setActiveCounters(keys)`**

Counts only these keys from now on; None counts everything.

A switched off counter keeps its value and goes on from it when it is
switched on again.

**`setTools(tools, filamentChanger=False)`**

The printer's tool heads and whether its one nozzle has a filament changer.

**`toolConfig()`**

(tool heads, filament changer) as set by setTools().

**`setCountedHeads(count)`**

How many tool heads count print time and prints apart; 0 when the printer has
one or does not tell which one prints.

**`setMotorModel(model)`**

The printer's motor model (utils/kinematics.py); None counts the axes only.

**`motorModel()`**

The motor model as set by setMotorModel().

**`setG90Extruder(flag)`**

Whether the firmware of a serial printer switches the extruder between absolute
and relative with G90/G91 as well.

**`g90Extruder()`**

The flag as set by setG90Extruder().

**`processGCodeLine(gcodeLine: str)`**

Count the travel and extrusion of a G-code line sent to the printer.

**`addTravel(x, y, z, extrusion=(), toolChanges=(), filamentChanges=0, motors=None)`**

Adds what was worked out elsewhere, such as from the print file: axis
travel and extrusion per tool head (mm), tool changes per head, filament
changes and travel per motor id (mm); switched off counters keep their value.

**`addFilamentChange()`**

Counts a filament change the printer reported itself; returns whether the
counter is active.

**`processTemperatures(data)`**

Takes one temperature update from OctoPrint; heaters count printing or not.

**`processChamber(on)`**

Takes the chamber heater read by the plugin itself; None when unknown.

Counted apart from OctoPrint's temperature updates, which then leave the
chamber out (see PrinterSetupService.countedHeaters).

**`processFanSpeeds(speeds)`**

Takes the speeds of the counted fans (id -&gt; 0..1); fans count printing or
not.

**`processFilterStates(on, readings=None)`**

Takes the ids of the running air filters and the printer counter readings.

readings maps filter ids to the seconds the printer counted itself.

**`processConnection(connected)`**

Takes whether the printer is connected; the time between two ticks counts
when it was at both.

**`addFilter(filterId)`**

Starts counting a new air filter from zero.

**`removeFilter(filterId)`**

Remove an air filter's counter.

**`forgetFilterBase(filterId)`**

The printer counter of this filter starts again with its next reading.

**`requestPush()`**

Sends the counters to the browsers with the next tick, changed or not.

**`getTrackingSince()`**

Return when the tracking started.

**`getTotalDuration()`**

Return the total print time of the closed segments.

**`getCurrentTotalDuration()`**

Return the total print time including the running segment.

**`getCounters()`**

The current counters, as stored, published and shown.

**`jobStart()`**

(startedAt, baseline counters) of the last print, or None before the first.

**`getTrips()`**

The job and the trips: when each started and what it counted since.

**`getCountersAndTrips()`**

The counters and the job and trips worked out from the same snapshot.

**`resetTrip(key)`**

Starts a trip again from the current counters; returns the new trip states.

Raises KeyError for an unknown trip, CountersReadOnly while the stored counters
are unreadable, and whatever the database raises when the write fails.

**`getAxisTraveling()`**

Return the total axis travel.

**`getExtrusionTraveling()`**

Return the total extrusion length.

_property_ **`readOnly()`**

True while the stored counters could not be read.

**`republish()`**

Sends the counters again with the next publish, changed or not.

</details>

### `octoprint_MaintenanceManagerProPlus.services`

Services that hold the plugin's state and logic, one per feature.

### `octoprint_MaintenanceManagerProPlus.utils`

Pure helpers of the plugin: parsing, validation, calculations and MQTT.

### `octoprint_MaintenanceManagerProPlus.utils.buildplate`

Build plates: which tracked part a print file asks for, and the plate types of a part.

A build plate is a tracked part with the slicer plate types it stands for
(bedTypes), installed at the bed or, on a printer without a heated bed, at the
whole printer. The plate type the slicer wrote wins; the user's mark
(utils/slicerplate.py) picks among the plates of that type, and stands alone when
the slicer wrote none.

#### Functions

<details>
<summary>Functions (5)</summary>

**`cleanMode(value)`**

Return the build plate mode if it is known, else the default mode.

**`isPlate(part)`**

Return whether a part is a build plate (it has bed types).

**`installedPlates(parts)`**

The plates installed, wherever they are.

**`platePlace(installed, places)`**

Where a plate swapped in goes: where the plate it replaces is, else the bed,
else the whole printer (a printer without a heated bed).

**`match(info, parts)`**

Which plate the print file (utils/slicerplate.readPlateInfo) asks for.

Returns status, partId (the plate that fits, else None), installedIds (the
plates at the bed) and conflict (the mark named another plate than the
slicer's type; the slicer won).

</details>

### `octoprint_MaintenanceManagerProPlus.utils.dbbackend`

Connection settings, the MySQL/MariaDB connection and its error texts.

The MySQL driver is imported only when an external database is used, so a missing
driver never stops the plugin on the local SQLite database.

#### class `DatabaseSettings`

Where the data is kept: the local SQLite file or an external MySQL/MariaDB.

<details>
<summary>Methods (3)</summary>

_classmethod_ **`fromDict(data)`**

From the plugin settings or a request: the database* keys.

**`signature()`**

What a switch of database is told apart by.

**`errors()`**

What is missing for an external database; empty when complete.

</details>

#### Functions

<details>
<summary>Functions (9)</summary>

**`validateInstanceName(name)`**

Check that an instance name fits the external database.

**Raises**

- `ValueError`: The name is longer than the column allows.

**`mysqlConnectParams(settings)`**

The driver arguments; FOUND_ROWS makes an UPDATE count matched rows like SQLite.

**`buildMySQL(settings, pooled=True)`**

A peewee database for the settings; pooled for the live one.

**`isMySQL(database)`**

Return whether the database is a MySQL/MariaDB database.

**`errorCode(exception)`**

Return the numeric database error code of an exception or its cause, or None.

**`isConnectionError(exception)`**

True for a lost or refused connection, which a later try may get past.

**`classifyConnectionError(exception)`**

A fixed sentence for a connection error; driver details stay in the log.

**`assertSafeIdentifier(identifier)`**

Guards a table or column name before it goes into raw SQL.

**`dumpLines(database, models, schemeVersion, pluginVersion, now=None)`**

SQL text that recreates the plugin's tables with every instance's rows.

The database must be connected; values are escaped by the MySQL driver.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.dbcopy`

Copies one instance's rows from the local database into a shared one.

Rows get new ids there, so every stored reference to a guide, air filter, part or
task is rewritten: counter keys, id lists, JSON counters, the part swap of a done
task, and outside the database the counter switches and the build plate state.

#### class `CopyRefused`

Bases: `Exception`

The target already holds data of this instance.

#### Functions

<details>
<summary>Functions (11)</summary>

**`emptyMaps()`**

Return empty old-to-new id maps for guides, filters, parts and tasks.

**`remapKey(key, maps)`**

A counter key with its part or air filter id rewritten; other keys stay.

**`remapCounters(value, maps)`**

Counter keys and id-keyed counters (filterTime, partMetrics), at any depth.

**`remapIdList(ids, maps, kind)`**

The new ids of a list of ids; ids without a new one are left out.

**`remapPartSwap(swap, maps)`**

The parts of a done task's swap; a part that is gone keeps its name only.

**`remapBuildPlate(state, maps)`**

The build plate state file: the parts of the last print and of the warning.

**`remapKeyList(keys, maps)`**

A settings list of counter keys (counter switches).

**`remapRow(model, row, maps)`**

One row (field name -&gt; value) ready for the target; the id is left out.

**`ownRows(model, database, instanceName)`**

Return the rows of a model that belong to an instance, as dicts by id.

**`existingUserTables(database, instanceName)`**

The tables of the target that already hold rows this instance made.

**`copyInstance(source, target, instanceName, sourceName=None)`**

Copies the rows of instanceName; returns (maps, row counts by table).

Both databases must be connected. Everything is written in one transaction of
the target; CopyRefused when it already holds rows the user made.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.fantime`

Fan run time: the fans a printer has and the seconds each one ran.

Each fan has an id that stays the same for the printer: the Klipper name, a fixed
name on Bambu printers, and "fan&lt;P&gt;" for M106/M107 on serial printers.

#### class `FanTime`

Seconds each fan ran, by fan id.

The time between two updates counts for every fan that ran at the earlier one.
An update without fans, as sent when the printer is gone, closes all intervals.

<details>
<summary>Methods (2)</summary>

**`update(speeds, timestamp)`**

Adds the time since the last update; timestamp must come from a monotonic
clock.

speeds maps fan ids to their speed (0 to 1); a fan left out counts as stopped.

**`totals()`**

Seconds per fan, including fans that were reported but never ran.

</details>

#### Functions

<details>
<summary>Functions (13)</summary>

**`fanEntry(fanId, role, tool=None, source=None, assumed=False)`**

One fan of the printer setup; source is what the connection reads it from.

**`fanLabel(fan, toolCount=1)`**

Fan names as in the Maintenance tab; tool fans numbered when there are several.

**`fanToolCount(fans)`**

The number of tools the fans belong to.

**`isFanList(value)`**

Return whether the value is a list of fan dicts with string ids.

**`isOn(speed)`**

Return whether a fan speed is a finite number above zero.

**`parseFanCommand(line)`**

(fan id, speed 0..1) of an M106/M107 line, else None.

M106 without S runs the fan at full speed; S is 0 to 255 as in Marlin.

**`serialFanIndex(fanId)`**

Return the fan index of a serial fan id, or None for other ids.

**`serialFans(tools, seen=())`**

The fans of a serial printer.

The part cooling fan (M106 P0) and, per hotend, a fan the firmware runs by itself
from the hotend temperature (assumed); further M106 fans once they were seen.

**`hotendFanSpeeds(temperatures, fans)`**

Speeds of the assumed hotend fans from one temperature update (1 or 0).

**`bambuFans(modelKey)`**

The fans of a Bambu model (bpm PrinterModel value); none for an unknown model.

**`bambuFanSpeeds(climate, fans)`**

Speeds of the Bambu fans from the connector's bpm climate state; the assumed
hotend fan is not among them.

**`klipperFans(settings)`**

The fans in Klipper's configuration (configfile.settings).

[fan] is the part cooling fan of the first tool. A [heater_fan] for exactly one
extruder is that tool's hotend fan (heater_fan defaults to "extruder"). A
[fan_generic] on the same tool board as exactly one hotend fan is that tool's
part cooling fan, as on multi-tool printers. Every other fan is "other".

**`klipperFanSpeeds(status, fans, objectNames=None)`**

Speeds of the Klipper fans from a printer.objects.query status.

objectNames maps the lower-case section names of the configuration to the
object names Klipper reports, which keep the case of the config file.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.filtertime`

Air filter run time: what each filter runs on and the seconds it ran.

A filter is added by the user and runs on one source: a fan, a heater, a running
print, a Panda Breath, a counter the printer keeps itself, or a switch. Its counter
is "filter:&lt;id&gt;" (utils/tasks.py).

#### class `FilterValidationError`

Bases: `ValueError`

The submitted filter is not valid; messages lists every problem.

#### class `FilterTime`

Seconds each filter ran, by filter id (a string).

A filter on a running source gets the time between two updates when it ran at
the earlier one. A printer counter adds what the printer counted between two
readings; base holds its last reading as (raw seconds, wall-clock time).

<details>
<summary>Methods (7)</summary>

**`update(on, timestamp)`**

Adds the time since the last update; timestamp must come from a monotonic
clock.

**`addReading(name, raw, wallTime)`**

Adds what a printer counter counted since its last reading; returns what
happened.

The first reading only sets the base. A counter that went back was reset on
the printer, and one that ran ahead of the clock belongs elsewhere; both only
move the base.

**`add(name, seconds=0.0)`**

Starts counting a filter; one it knows keeps its time.

**`remove(name)`**

Forget the run time of a filter.

**`forgetBase(name)`**

The next reading of this filter's printer counter starts again.

**`totals()`**

Return a copy of the run time totals by filter.

**`bases()`**

Return a copy of the stored base values by filter.

</details>

#### Functions

<details>
<summary>Functions (8)</summary>

**`isNumber(value)`**

Return whether the value is a finite real number (booleans excluded).

**`pandaFromKlipper(values)`**

The Panda Breath state from Klipper's panda_breath object, or None.

Klipper answers a query for an object it does not have with empty fields.

**`pandaFromPlugin(snapshot)`**

The Panda Breath state from a status snapshot of its OctoPrint plugin, or None.

**`pandaRunning(state, bedActual)`**

Whether the Panda Breath runs its filter fan.

Switched on, it runs in manual and dry mode; in auto mode once the bed is as warm
as the filter threshold. The device reports no fan of its own.

**`purifierSeconds(values)`**

The seconds the printer's purifier counted itself, or None.

**`isRunning(airFilter, inputs)`**

Whether a filter runs now; a printer counter counts by its readings instead.

inputs: connected, speeds (fan id -&gt; 0..1), heatersOn (names), printing,
panda (state of pandaFromKlipper/pandaFromPlugin) and bedActual.

**`runningIds(filters, inputs, counted=None)`**

The ids of the running filters; counted limits them to the counted ids.

**`validateFilter(data, choices, current=None, isNew=False)`**

Checks a submitted filter and returns its cleaned fields.

choices is what this printer offers (utils/printersetup.filterChoices); the
source of the filter being edited (current) stays allowed. Only a new filter
takes a replacement task: replaceAfterHours, alreadyRanHours and taskName.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.forecast`

When maintenance tasks fall due: average use per day and the projected dates.

#### Functions

<details>
<summary>Functions (3)</summary>

**`windowStart(now)`**

Start of the averaging window: local midnight WINDOW_DAYS days before today.

Starting at midnight keeps every save of that day after the start.

**`usageRates(current, baseline, trackingStarted, now, start)`**

Average use per day of each trigger counter.

current maps trigger keys to their values now. baseline is the stored state
at the window start ({"updated": Unix timestamp, "counters": {...}, "added":
{key: {"updated", "value"}} for counters first stored after it}) or None;
start is the window start, trackingStarted a Unix timestamp or None.
Returns key -&gt; {"perDay", "days", "basis"}; a counter without enough data is left out.

**`taskForecast(task, state, rates, now)`**

When an open task falls due.

task holds counter, interval, intervalDays and since (Unix timestamp); state is
its due state (utils/tasks.py taskState), rates come from usageRates. The day
interval gives an exact date, the counter interval one projected from its
average use; the earlier one counts. dueSince is the day date of a task that
is due on its days.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.gcodefile`

Works out axis and extruder travel from a print file, for printers without G-code
hooks.

The odometer follows the file up to the point the printer has reached, given as a
byte offset (Klipper's file position) or as the start of a layer (Bambu).

#### class `GCodeCursor`

Feeds a G-code file into its own odometer up to a byte offset.

The travel is handed out with take(): what was added since the last take.

<details>
<summary>Methods (5)</summary>

**`close()`**

Close the G-code file.

**`advanceTo(target)`**

Runs every whole line that ends at or before target.

**`advanceToEnd()`**

Follow the file up to its end.

**`skipTo(target)`**

Follows the file up to target without handing out what it covered.

**`take()`**

What was counted since the last take: (x, y, z, extrusion, toolChanges,
filamentChanges, motors); axes in mm, extrusion (mm) and tool changes per tool
head, travel (mm) per motor id.

</details>

#### Functions

<details>
<summary>Functions (5)</summary>

**`extractGcode(source, plate, target)`**

Writes the G-code of a print file to target and returns target.

A 3mf project holds one G-code file per plate; a plain G-code file is copied.
Raises ValueError when a project has no G-code for the plate.

**`layerOffsets(path)`**

The byte offset at which each layer starts ({layer: offset}).

Bambu Studio marks a layer with M73 L&lt;n&gt;; without those marks the CHANGE_LAYER
comments are counted from 1.

**`layerOffset(layers, layer)`**

Where the given layer starts: everything before it is printed.

**`gcodeOf(line)`**

The command of a file line without its comment, or an empty string.

**`travelDelta(totals, before)`**

What was added from before to totals, both shaped like take()'s result.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.guides`

Guides: links to maintenance and support documents, tied to tasks and parts.

#### class `GuideValidationError`

Bases: `ValueError`

The submitted guide is not valid; messages lists every problem.

#### Functions

<details>
<summary>Functions (3)</summary>

**`validateGuide(data)`**

Checks a submitted guide; returns title, url, kind and the note fields.

**`validateGuideIds(value, errors, known=None)`**

The guide ids of a task or part: whole numbers, each once, in the given order.

known (a set of ids) rejects guides that do not exist.

**`loadGuideIds(text)`**

Guide ids stored as JSON; a damaged list reads as none.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.hadiscovery`

Home Assistant discovery configs of MaintenanceManagerProPlus.

#### Functions

<details>
<summary>Functions (14)</summary>

**`stateTopics(identity)`**

The retained topics besides the status topic; cleared when they move.

**`tasksTopic(identity)`**

Return the MQTT topic of the task states.

**`alertTopic(identity)`**

Return the MQTT topic of the due task alert.

**`filterCommandTopic(identity, filterId)`**

Where Home Assistant switches an air filter run by hand.

**`maintenanceCommandTopic(identity)`**

Where Home Assistant switches the maintenance mode.

**`filterCommandWildcard(identity)`**

Return the MQTT pattern matching the command topics of all filters.

**`filterCommandId(identity, topic)`**

The filter id (a string) a command topic of this identity names, or None.

**`toolIndex(name)`**

0 for tool0 and so on; None for the bed, the chamber and other names.

**`heaterLabel(name, toolCount)`**

Heater names as in the Maintenance tab.

**`numberedLabel(label, index, toolCount)`**

A per-head label numbered from 1, as in the Maintenance tab.

**`objectIdPart(value)`**

A fan id as part of an object id: lower case letters, digits and underscores.

**`partEntity(partId, name, place)`**

The sensor of an installed part: the metric that wears it most, the others as
attributes.

**`entities(heaters, tasks, alerts, active=None, fans=None, filters=None, parts=None)`**

(component, objectId, topic kind, config) of every entity.

heaters are OctoPrint heater names, fans (id, name) pairs, filters (id, name,
manual) of the counted air filters, parts (id, name, place) of the installed
parts and tasks (id, name) pairs; the alert event
exists only while alerts are on. active holds the counted keys of the
printer setup; None has every counter. Topic kind state, tasks or alert
names the topic the entity reads.

**`buildConfigs(identity, heaters, tasks, alerts, version, active=None, fans=None, filters=None, parts=None)`**

Config topic to JSON payload for every entity; empty while discovery is off.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.headusage`

Print time and prints of each tool head on a printer with several heads.

#### class `HeadUsage`

Shares the printer's print time out among its tool heads.

The extrusion tells which head prints: the time up to it, with heating and picking up
the head, goes to the head that extrudes next, the time after the last extrusion to
the head that extruded last. A print counts for every head that extrudes in it.

<details>
<summary>Methods (8)</summary>

**`__init__(printTime=None, prints=None)`**

printTime (seconds) and prints are the stored lists by head; None while the
heads are not counted apart.

_property_ **`counting()`**

Whether the heads are counted apart.

**`setHeads(count, printTime, prints)`**

Counts at least count heads apart.

A new head goes on from the counters of the whole printer, which stood for every
head until then (see utils/tasks.py HEAD_COUNTERS). They hold a running print
already, with its time so far.

**`start(printTime)`**

A print starts at this print time of the printer.

**`extruded(printTime, extrusion, countPrints=True)`**

Shares out the time up to printTime by what each head extruded meanwhile (mm
by head).

**`finish(printTime)`**

The print ended at this print time.

Without an extrusion so far the time stays open until the next print starts, as
the print file may still be on its way.

**`printTimes()`**

The print time by head in whole seconds.

**`prints()`**

The prints by head.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.heatertime`

On-time of the heaters, added up from OctoPrint's temperature updates.

#### class `HeaterTime`

Seconds each heater had a target above zero, by OctoPrint heater name.

The time between two updates of a source counts for every heater that was on
at its earlier one. An update without heaters, as OctoPrint sends on disconnect,
closes all intervals of that source.

<details>
<summary>Methods (2)</summary>

**`update(data, timestamp, source=SOURCE_PRINTER)`**

Adds the time since the last update; timestamp must come from a monotonic
clock.

**`totals()`**

Seconds per heater, including heaters that were reported but never on.

</details>

#### Functions

<details>
<summary>Functions (2)</summary>

**`profileHeaters(profile)`**

The heaters a printer profile declares, as OctoPrint's temperature tab shows them.

Connectors also report heaters a printer lacks, so only these are counted.
Returns None without a profile, which counts every reported heater.

**`isHeaterOn(values)`**

A heater is on while its target temperature is above zero.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.jobreport`

Maintenance report of one print: what it wore and which tasks it moved.

#### Functions

<details>
<summary>Functions (2)</summary>

**`taskChanges(tasks, baseline, final, startedAt, endedAt)`**

The tasks whose due state the print moved, with their state before and after.

tasks are open tasks as taskState takes them; startedAt and endedAt are Unix
timestamps. A task counts as moved when its counter progressed or its status
changed; a task that only follows days is listed only on a status change.

**`jobReport(job, tasks, path=None, origin=None, status=None, parts=None, buildPlate=None, currency=None)`**

The report of an ended job (startedAt, endedAt, baseline, final), else None.

parts are the tracked parts (PartService.records); the report lists what the
print added to each part installed at its end and, for parts with a price and an
expected life, what that cost (partsCost sums it, in currency). buildPlate is the
plate the print file asked for (BuildPlateService.reportFor), None when unknown.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.kinematics`

Motor travel of printers whose motors do not each drive one axis.

Klipper drives every kinematics except the delta family by linear combinations of
the axes: a motor turns by c·Δp for a move Δp. Motors that drive one axis alone are
left out, since the axis counters count them already.

#### Functions

<details>
<summary>Functions (7)</summary>

**`modelOf(kinematics, detail=None)`**

The motor model of a kinematics property value, or None.

detail is Klipper's own kinematics name; without it CoreXY is plain CoreXY.

**`motors(model)`**

(motor id, (x, y, z) coefficients) of each counted motor of a model.

**`motorIds(model)`**

Return the motor ids of a kinematics model.

**`formula(coefficients)`**

The axes a motor follows, such as "X+Y" or "X-Z".

**`lineTravel(coefficients, delta)`**

How far a motor turns on a straight move by delta (dx, dy, dz).

**`arcAxisTravel(radius, startAngle, sweep)`**

Distance covered on each of the two plane axes by a circular arc.

Between multiples of 90 degrees both coordinates change monotonically, so the arc
is split there and the coordinate changes of the pieces are summed up.

**`arcTravel(coefficients, plane, center, radius, startAngle, sweep, start, target)`**

How far a motor turns on an arc of the odometer, see Odometer._processArc().

plane names the first, second and linear axis. Exact when the linear axis does
not move or does not drive the motor; otherwise the arc is split into chords,
as the firmware does. The straight piece to a target off the circle is added.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.logexport`

The task history as a CSV, XLSX or PDF file.

The browser names the columns and the counters (translated, in its display
units); this module only lays out the entries it is given.

#### class `ExportValidationError`

Bases: `ValueError`

Invalid log export request; ``messages`` lists the problems.

#### Functions

<details>
<summary>Functions (9)</summary>

**`validateExport(data)`**

The format, texts and counter columns of an export request.

data holds format ("csv", "xlsx" or "pdf"), texts (column names and the
like, by DEFAULT_TEXTS key) and counters ({key: {label, unit, factor}}, the
factor dividing the stored seconds or mm into the unit).
Raises ExportValidationError.

**`exportRows(entries, counters, texts)`**

The header row and one row per log entry (newest first, as given).

Dates stay datetimes and amounts numbers; the file formats render them.

**`partsText(parts)`**

The parts used, like "2 × Nozzle 0.4 (E3D-V6); Wiper".

**`swapText(swap)`**

The swapped part, like "#1 Nozzle → #2 Nozzle".

**`safeText(value)`**

Text a spreadsheet will not take for a formula.

**`buildCsv(headers, rows)`**

CSV text with a byte order mark, so spreadsheets read it as UTF-8.

**`buildXlsx(headers, rows, title, subtitle)`**

An XLSX workbook (bytes): title rows, then the table with a filter.

**`buildPdf(headers, rows, title, subtitle)`**

A PDF (bytes) of the table on A4 landscape pages, the header row on each.

**`build(fmt, entries, counters, texts, subtitle)`**

The file of one export: (bytes, media type, extension).

</details>

### `octoprint_MaintenanceManagerProPlus.utils.moonraker`

Reads Klipper printer objects through Moonraker, for the Moonraker connector.

Only queries: a subscription on the connector's connection would replace the
connector's own.

#### Functions

<details>
<summary>Functions (4)</summary>

**`queryObjects(connection, objects, timeout=TIMEOUT, logger=None)`**

The status of the printer objects ({name: fields or None}), or None.

Asks through the connector's websocket when it has one, else over HTTP with
the connection's host, port and API key.

**`listObjects(connection, timeout=TIMEOUT, logger=None)`**

The names of all printer objects, or None.

**`queryObjectsHttp(connection, objects, timeout=TIMEOUT, logger=None)`**

Query Klipper objects over Moonraker's HTTP API.

**Returns:** The status of the queried objects, or None on failure.

**`downloadFile(connection, path, target, timeout=DOWNLOAD_TIMEOUT, logger=None)`**

Saves a file of Moonraker's gcodes root to target; True when it worked.

Over HTTP with a timeout when the connection names its host, else through the
connector's own download.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.mqttcore`

Shared MQTT plumbing on top of the OctoPrint-MQTT plugin.

Per-instance topics, a retained online/offline status topic, Home Assistant
discovery configs kept in step with the broker, and a full republish after Home
Assistant or the broker restarts. Keep this file identical in
SpoolManagerExtended, TempETA and MaintenanceManagerProPlus.

#### class `Identity`

Where an instance publishes; equal identities use the same topics.

<details>
<summary>Methods (8)</summary>

_property_ **`topic()`**

The state topic; the other topics of the instance sit below it.

_property_ **`statusTopic()`**

Availability topic of this instance (``&lt;topic&gt;/status``).

_property_ **`deviceId()`**

Home Assistant device id built from node and slug.

_property_ **`birthTopic()`**

Home Assistant birth/status topic (``&lt;prefix&gt;/status``).

_property_ **`configWildcard()`**

Subscription pattern matching all discovery configs of this device.

**`configTopic(component, objectId)`**

Return the discovery config topic for a component and object id.

**`isConfigTopic(topic)`**

Return whether ``topic`` is a discovery config topic of this device.

**`device(product, model, version)`**

The Home Assistant device block of this instance.

</details>

#### class `MqttCore`

Publishing, status and discovery for one plugin instance.

The OctoPrint-MQTT callbacks only queue what arrived; tick() does the work on
the caller's timer thread. Every publish goes out without OctoPrint-MQTT's
queue, whose flush ignores the retained flag of each message.

<details>
<summary>Methods (9)</summary>

**`start(pluginManager, identity, enabled, qos=0, retain=True, lwt=None, legacyTopics=())`**

Takes the helpers and subscribes; call from the plugin's initialize().

**`reconfigure(identity, enabled, qos=0, retain=True)`**

Takes changed settings; the next tick moves the topics.

_property_ **`identity()`**

The identity in use; a reconfigure takes effect with the next tick.

_property_ **`enabled()`**

Whether publishing is currently enabled.

_property_ **`available()`**

Whether the OctoPrint-MQTT publish helper is available.

**`publish(topic, payload, retained=None)`**

Sends one message; False when MQTT is off or the broker is unreachable.

**`tick(desired=None, reliable=True)`**

Keeps the broker in step; True when the plugin should republish states.

desired maps config topics to payloads (JSON strings); reliable tells
whether the plugin knows all its entities, so stale configs may go.

**`statusInfo()`**

What the settings dialog shows about the connection.

**`shutdown()`**

Marks the instance offline; nothing is published afterwards.

</details>

#### Functions

<details>
<summary>Functions (6)</summary>

**`slugify(value)`**

Lower-case letters, digits and underscores, as used in topics and ids.

**`cleanTopic(value, default)`**

A topic without wildcards and without surrounding blanks or slashes.

**`defaultInstanceName(appearanceName)`**

The title from Settings &gt; Appearance, else the host name.

**`coerceInt(value, default, low, high)`**

A setting as an int within [low, high]; hand-edited values never raise.

**`coerceFloat(value, default, low, high)`**

A setting as a float within [low, high]; hand-edited values never raise.

**`lwtTopic(globalGet)`**

OctoPrint-MQTT's last-will topic, or None when it publishes none.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.mqttpayloads`

MQTT payloads: counters, job and trips, task states and alerts.

#### Functions

<details>
<summary>Functions (10)</summary>

**`isoDate(value)`**

ISO 8601 with the local offset; naive datetimes count as local time.

**`mqttCounters(values, active=None)`**

The counter fields of an MQTT message: seconds, millimetres and counts.

active holds the counted keys (printer setup); the others are left out.

**`filterSwitches(filters, active=None)`**

ON or OFF of every counted air filter run by hand, by filter id.

**`mqttTrips(trips, active=None)`**

The job (None before the first print) and the trips for an MQTT message.

**`mqttParts(parts)`**

The installed parts by id: name, place and what each counted at its place
over every time it was installed.

**`countersMessage(values, trips=None, active=None, filters=None, maintenance=None, parts=None)`**

The message on the state topic; filters (plugin filterInfo) give the switches,
maintenance (True or False) the maintenance mode, parts (id, name, place, totals)
the installed parts.

**`taskStatus(task)`**

ok, soon or due for an open task; completed for a finished one-time task.

**`tasksMessage(states, forecasts=None)`**

The message on the tasks topic: counts and every task by id.

**`tasksSignature(states)`**

What sends the tasks message at once: names, states, completions and parts.

**`alertMessage(alert)`**

One alert; event_type makes it a Home Assistant event.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.notes`

Formatted notes: plain text, the editor document (Quill delta) and sanitized HTML.

#### Functions

<details>
<summary>Functions (4)</summary>

**`normalizeLinkUrl(url)`**

A link without a scheme points to another site, never to the OctoPrint page.

**`safeLinkUrl(url)`**

The link as a web or mail address, or None if it points anywhere else.

**`sanitizeHtml(html)`**

The note HTML with only the formatting the editor offers; scripts and handlers
go.

**`validateNote(data, textKey, deltaKey, htmlKey, label, errors)`**

Checks a note of a request; returns (text, delta as JSON text, sanitized HTML).

</details>

### `octoprint_MaintenanceManagerProPlus.utils.odometer`

Count axis travel, extrusion, motor travel and tool changes from G-code.

#### class `Vector3D`

3D vector value

Supports addition, subtraction and multiplication with a scalar value (float, int) as
well as calculating the length of the vector.

**Example**

```text
```

&gt;&gt;&gt; a = Vector3D(1.0, 1.0, 1.0)
&gt;&gt;&gt; b = Vector3D(4.0, 4.0, 4.0)
&gt;&gt;&gt; a + b == Vector3D(5.0, 5.0, 5.0)
True
&gt;&gt;&gt; b - a == Vector3D(3.0, 3.0, 3.0)
True
&gt;&gt;&gt; abs(a - b) == Vector3D(3.0, 3.0, 3.0)
True
&gt;&gt;&gt; a * 2 == Vector3D(2.0, 2.0, 2.0)
True
&gt;&gt;&gt; a * 2 == 2 * a
True
&gt;&gt;&gt; a.length == math.sqrt(a.x ** 2 + a.y ** 2 + a.z ** 2)
True
&gt;&gt;&gt; copied_a = Vector3D(a)
&gt;&gt;&gt; a == copied_a
True
&gt;&gt;&gt; copied_a.x == a.x and copied_a.y == a.y and copied_a.z == a.z
True

<details>
<summary>Methods (1)</summary>

_property_ **`length()`**

Return the Euclidean length of the vector.

</details>

#### class `Odometer`

Follow G-code lines and add up travel, extrusion and tool and filament changes.

<details>
<summary>Methods (13)</summary>

**`setTools(tools=1, filamentChanger=False)`**

Sets the tool heads and whether one nozzle takes filament from a changer.

With several heads T&lt;n&gt; picks up head n; with one head and a changer it
selects a filament slot; otherwise it is ignored.

**`setKinematics(model=None)`**

Sets the motor model (utils/kinematics.py); None counts the axes only.

**`forgetTool()`**

The selected head or slot is unknown again: the next T&lt;n&gt; only sets it.

**`set_g90_extruder(flag=False)`**

Set whether G90/G91 also switch the extruder between absolute and relative
mode.

**`reset()`**

Reset position and extrusion state, as at the start of a print.

**`reset_extruded_length()`**

Keep the last extruded length for the UI; nothing is reset.

**`processGCodeLine(line)`**

Update position and counters from one G-code line.

**`getTotalAxisTraveling()`**

Return the total axis travel.

**`getTotalExtrusionTraveling()`**

Return the total extrusion length.

**`getLastExtrusion()`**

(tool head, mm) the last line extruded or retracted.

**`getMotorTravel()`**

Return the travel per motor.

**`getToolChanges()`**

Return the number of tool changes.

**`getFilamentChanges()`**

Return the number of filament changes.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.parts`

Tracked parts: where a part sits, what it counted since it was installed, input checks.

A part (a nozzle, a belt, a build plate) is stocked, installed at a place or retired.
Each time it is installed it opens a period; the period keeps the counters of that
moment (flat, as utils/tasks.py triggerValues gives them) and, once closed, what the
place counted meanwhile. A part's totals add up the periods, wherever they were, by
metric: print time, heater time, extrusion, travel, fan time and the change counts.
Tasks count on them as "part:&lt;id&gt;:&lt;metric&gt;".

Unused parts of one kind can be one entry with a quantity; installing from it splits one
piece off as a part of its own.

#### class `PartValidationError`

Bases: `ValueError`

The submitted part or action is not valid; messages lists every problem.

#### Functions

<details>
<summary>Functions (45)</summary>

**`partKey(partId, metric)`**

The task counter of one metric of a part.

**`parsePartKey(key)`**

(part id, metric) of a part counter, or None.

**`isPartKey(key)`**

Return whether the key is a part counter key.

**`retargetKey(key, outId, inId)`**

The counter key moved from part outId to part inId; other keys stay.

**`toolPlaceIndex(place)`**

Return the tool index of a tool place, or None for other places.

**`placeMetrics(place)`**

(metric, counter key) pairs a place counts, in display order.

A tool head has pairs for one head and for several; see isHeadMetric.

**`isHeadMetric(place, metric, heads)`**

Whether a place counts the metric on a printer with this many tool heads.

Tool changes need several heads; filament changes belong to a head only if it is the
only one.

**`countedMetrics(place, keys=None)`**

The metrics a place counts when only keys (printer setup) are counted; None counts
everything.

**`primaryMetric(place)`**

The metric that sums a place up best: what wears a part there most.

**`placesFrom(keys, filamentChanger=True)`**

Every place the counted keys (printer setup, or all counters) offer, in order;
filamentChanger tells whether the printer has one.

**`isPlace(place)`**

Return whether the place has metrics, i.e. is a known place.

**`periodMetrics(place, current, baseline)`**

What a place counted between baseline (flat values) and current counters.

A counter the place lacks right now is left out; one missing from the baseline
counts from zero.

**`flatPeriodMetrics(place, values, baseline, heads)`**

periodMetrics between two flat value sets (utils/tasks.py triggerValues), such
as the counters saved for a past day; heads is the number of tool heads.

**`addMetrics(total, more)`**

Add the numeric metrics of ``more`` to ``total`` and return ``total``.

**`openPeriod(part)`**

The period of an installed part, or None.

**`partValues(part, counters)`**

A part's totals by metric: its closed periods plus the open one up to counters.

**`periodHistory(part, parts)`**

Where each install period of a part ended: [{out, replacedBy}], one per period.

out is the stored destination (stock, retired, moved); periods closed before it
was stored take it from what followed: an own install at the same moment is a
move, the last period ends in the part's status now, else it stays None.
replacedBy is the part installed at the same place at the moment it left.

**`sameMoment(a, b)`**

Whether two Unix times are one swap or move.

**`shownMetrics(part, totals)`**

The metrics a part counted, at its place now or before, in display order.

**`lastPlace(part)`**

Return the place of a part's last period, or None.

**`withPartMetrics(counters, parts)`**

A copy of counters with "partMetrics": the totals of every part by id.

**`taskKeys(parts, counters=None)`**

The part counters a task may use: what stocked and installed parts count.

A spare never installed counts nothing yet, so it offers none.

**`rateKeys(parts)`**

Part counter -&gt; counter key of its place, for every installed part.

**`jobParts(parts, baseline, final)`**

What a print added to every part installed at its end, by place metric.

**`jobPartsCost(entries)`**

The summed cost of the parts of a job report, None when none has a cost.

**`partQuantity(part)`**

The pieces of a part entry, at least one.

**`quantityErrors(part)`**

Why a part (as it would be stored) cannot have its quantity; empty if it can.

Only unused parts are alike; a build plate is found by its number.

**`isUnused(part)`**

Whether a part was never installed, so it is like any other of its kind.

**`isSameKind(part, other)`**

Whether two parts have the same name and part number, whatever the case.

**`sparesOf(part, parts)`**

The stock entries of parts with unused pieces of part's kind, no build plates.

**`sparesErrors(part, spares)`**

Why the spares (sparesOf) of a part cannot be set with it; empty if they can.

**`morePlacesErrors(part)`**

Why further pieces of a part cannot be installed with it; empty if they can.

**`splitPart(part)`**

One piece of a stock entry as a new part, without where it goes.

**`hasCost(part)`**

Whether a part has a price and an expected life to spread it over.

**`wearCost(part, before, after)`**

The share of a part's price used between two values of its life metric.

The price is spread evenly over the expected life; use beyond it costs nothing,
so the costs of a part never add up to more than its price. None without a
price or an expected life.

**`jobCost(part, totals, added)`**

The cost of one print for a part: its life metric's use during the print.

totals are the part's totals at the print's end, added what the print counted.

**`writtenOff(part, totals)`**

How far a part is used up: {share 0..1, value left}, None without costs.

**`validatePart(data, places=None, now=None, isNew=False, guides=None)`**

Checks a submitted part; returns name, ref, the note fields, bedTypes, guides,
quantity and the purchase fields (validatePurchase).

A new part also takes where it goes: place (None keeps it in stock) and
installedAt, the Unix time it was installed (defaults to now, never later).
spares, if sent, are the unused pieces of the part's kind to have in stock;
morePlaces, if sent, where further pieces are installed, since the same date. A
changed part takes installedAt as its corrected date and moreInstalledAt, the date of
the further pieces.
guides is the set of existing guide ids, None skips that check.

**`validateMorePlaces(value, places, errors)`**

The places of further pieces: a list of known ones, empty when missing.

**`validateQuantity(value, errors, name='quantity', least=1)`**

The pieces of a part entry: a whole number from least on, 1 when missing.

name is what an error calls it.

**`validatePurchase(data, isNew, now, errors)`**

The purchase fields of a part that data sends (all for a new part).

vendor is text, purchasedAt a Unix time not in the future, price a sum of at
least zero; lifetime (above zero) and lifetimeMetric come as a pair. Empty values
clear a field.

**`validateBedTypes(value, errors)`**

The plate types of a part: trimmed text, each once (case ignored).

**`validateInstall(data, places, now=None)`**

Checks an install request: place, the part it replaces and where that goes,
and installedAt, the Unix time a part from stock was installed (None: now).

**`validateRemove(data)`**

Checks a remove request: the part goes to stock or is retired.

**`validateSwap(data)`**

Checks the part swap of a done task: out, in (a part id or "new") and outTo.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.printerfiles`

Finds a print's file on the printer, whatever the connector calls it.

A connector may name a print by its file only, without the folder it was started from,
and append ".3mf" to the name of a plain G-code file.

#### Functions

<details>
<summary>Functions (3)</summary>

**`isSameFile(reported, path)`**

Whether the reported name can stand for the file at path.

**`isRefused(error)`**

Whether the printer has no such file; any other failure may pass.

**`find(connection, reported, refused=())`**

The newest file of that name on the printer, in any folder, or None.

Files at a refused path are left out: the connector's listing may be outdated.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.printersetup`

Printer setup: the parts a printer has and the counter each part feeds.

The counted parts follow the printer profile, as OctoPrint reports temperatures
by it; the connector adds what the profile cannot say (kinematics, filament
changer, air filter, fans) and decides which counters it can feed at all.

#### Functions

<details>
<summary>Functions (37)</summary>

**`fact(value, source, detail=None)`**

Return a detected fact with its value, source and optional detail.

**`fromProfile(profile)`**

What the printer profile says beyond the heaters.

A round bed means a delta; a rectangular one is taken as Cartesian, marked
as assumed, since serial firmware does not report its kinematics. Several
extruders on a shared nozzle mean a filament changer.

**`fromSerial(firmwareData=None, capabilities=None)`**

Facts from the firmware's M115 answer and its capability report.

**`serialFanFacts(profile, indices=())`**

The fans of a serial printer: per printer profile tool, plus M106 fans seen.

**`fromMoonraker(settings)`**

Facts from Klipper's configuration (configfile.settings, lower-case sections).

**`klipperHeaterKind(name, section=None)`**

What a Klipper heater_generic is: chamber, dragonBreath, pandaBreath or other.

**`klipperHeaters(settings)`**

Every heater_generic of Klipper's configuration: name and kind, as configured.

**`bambuModel(value)`**

The bpm model key ("a1_mini") of a PrinterModel value or name.

**`fromBambu(model, capabilities=None, amsModels=None, amsConnected=None)`**

Facts from the Bambu connector: model, capabilities and AMS units.

amsConnected is the number of AMS units the printer reports as attached, None
where unknown. The has_ams capability only says the printer sends AMS data,
which it does without an AMS too; it counts only without that number.

**`fromPandaBreathPlugin(configured)`**

A Panda Breath set up in the OctoPrint-PandaBreath plugin.

**`mergeFacts(*parts)`**

Later facts win, except that a printer source beats a plugin source.

**`cleanOverrides(overrides)`**

The stored overrides with unknown values replaced by auto.

A chamber heater picked by name stays, even while this printer has no such
heater; the setup then says it is missing.

**`isChamberChoice(value)`**

Whether value is a chamber heater choice of any printer (auto excluded).

**`cleanDisabled(disabled)`**

Return the disabled counters as set of strings; anything else counts as none.

**`fanList(facts, profile=None)`**

The fans of the facts, tool fans by tool first, then the others as found.

A serial printer's hotend fans follow the printer profile, so with a profile
they are worked out from it. Facts stored by versions before fans were counted
hold names only; they count as no fans until the printer is detected again.

**`filterChoices(facts, profile=None)`**

The sources an air filter can run on with this printer.

fans and heaters list what a fan or heater source may name; the other sources
map to whether this printer offers them.

**`filterSourceAvailable(airFilter, choices)`**

Whether this printer offers what the filter runs on.

**`filterSuggestions(facts, profile=None, filters=(), overrides=None)`**

Air filters the printer reports, with the source to count them by.

kind tells the UI how to name one: purifier (the printer's own counter), filterFan
(a Klipper fan named like a filter), exhaust (a Bambu printer's chamber fan) or
pandaBreath. A suggestion goes once a filter runs on its source; none are made
while the air filter property is set to none.

**`pandaPluginConfigured(facts)`**

Whether a Panda Breath is set up in the OctoPrint-PandaBreath plugin.

**`chamberHeaterChoices(facts)`**

The chamber heaters this printer offers, as override values (without auto).

The printer's own heater is what OctoPrint reports as "chamber"; on Klipper its
heaters are read by name instead, since the Moonraker connector reports only one
named "chamber".

**`autoChamberHeater(facts, profile=None)`**

The chamber heater Auto counts.

Klipper's chamber heater as detected; elsewhere the printer's own heater where the
printer profile has a heated chamber or the Bambu model has one (a serial
firmware reports a chamber sensor, not a heater); else a Panda Breath set up in
its plugin.

**`chamberHeaterSource(facts, overrides=None, profile=None)`**

The chamber heater counted: the choice in use and where it is read from.

kind is printer (OctoPrint's temperature updates), klipper (read by name), pandaBreath
(the plugin's status) or None; missing marks a choice this printer does not offer.
external tells whether it is a Panda Breath or DragonBreath.

**`chamberHeaterPayload(facts, overrides=None, profile=None)`**

The chamber heater for the settings tab: choices, detected value and the one in
use.

**`isGcodeCounter(key)`**

Whether the counter is worked out from G-code, sent or in the print file.

**`counterAvailable(key, connector)`**

Whether this connection can feed the counter; an unknown one feeds all.

**`counterNote(key, connector, facts=None)`**

What to know about where the counter comes from on this connection, or None.

**`effectiveProperty(facts, overrides, name)`**

A property's value: the user's choice, else as detected (see propertiesPayload).

**`hasFilamentChanger(facts, overrides=None)`**

Return whether the printer has a filament changer, overrides included.

**`countsUnloading(facts, overrides=None)`**

Whether each filament unloading the printer reports is a filament change: on a
Bambu printer known to have no filament changer, whose print files name no slots.

**`motorModel(facts, overrides=None)`**

The motor model for the odometer (utils/kinematics.py), None for axes only.

Klipper's own kinematics name tells CoreXZ and hybrid kinematics apart from
CoreXY; it is used as long as the kinematics in use is the detected one.

**`toolConfig(profile, facts, overrides=None)`**

(tool heads, filament changer) for the odometer, see Odometer.setTools().

**`countedHeads(profile, facts)`**

How many tool heads count print time and prints apart, 0 for none.

Takes several heads and a connection that tells which one prints: a Bambu print file
names filament slots only, never the nozzle.

**`profileTools(profile)`**

Return the number of tool heads of a printer profile; a shared nozzle counts as
1.

**`buildParts(profile, facts, disabled=(), taskUsage=None, enabled=(), overrides=None, filters=())`**

The counted parts with their counters, in display order.

Each counter: key, available (the connection feeds it), reason when not,
note on where a counter comes from on this connection, defaultOn, enabled
(available and switched on) and the number of open tasks on it; a motor counter
also has the axes it follows (formula), an air filter counter its filter. A
counter that is on by default is switched on unless in disabled, one that is off
by default only when in enabled. The air filter part is always there, so filters
can be added.

**`activeCounters(profile, facts, disabled=(), enabled=(), overrides=None, filters=())`**

The keys of every counter that is counted, shown and published.

**`profileWarnings(profile, facts, overrides=None)`**

Where the printer reports other parts than the printer profile declares.

**`propertiesPayload(facts)`**

Every property as detected: value, source, detail and whether it is assumed.

Kinematics nobody reported is unknown (value None); a part nobody reported
is taken as not present (value "none" without a source).

</details>

### `octoprint_MaintenanceManagerProPlus.utils.printstart`

Which requests to OctoPrint's API load a file or start a print, for the maintenance
mode.

#### Functions

<details>
<summary>Functions (3)</summary>

**`isTrue(value)`**

Return whether a request value means true (True, 1 or a true word).

**`startsPrint(endpoint, method, data, values=None)`**

True for a request that starts a print.

data is the JSON body, values the form fields of an upload. Covers a job start
or restart, select or slice with print, and an upload with print.

**`loadsJob(endpoint, method, data, values=None)`**

True for a request that loads a file for printing, with or without a start.

Covers select, and slice or an upload with select or print.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.sdprint`

Travel of prints from a serial printer's SD card, worked out when the file is uploaded.

A serial printer cannot hand a file on its card back, so the upload is run through an
odometer on its way to the card. Support points tie offsets on the card to the totals
reached there. OctoPrint streams each line without its comment and drops blank lines;
the firmware ends each line on the card with its own line end. The M106/M107 commands
are kept with their own offsets, as OctoPrint never sees them during the print.

#### class `PointCursor`

Hands out the travel up to an offset on the card, like gcodefile.GCodeCursor.

Axes and extrusion are interpolated between support points; tool and filament
changes count once the point after them is passed. Fan commands come with
takeFans().

<details>
<summary>Methods (6)</summary>

**`close()`**

Nothing to close.

**`advanceTo(target)`**

Move forward to ``target``, never back and never past the end.

**`advanceToEnd()`**

Move to the end.

**`skipTo(target)`**

Moves to target without handing out the travel it covered.

The fan commands stay: they tell which fans run at target.

**`take()`**

The travel since the last take, shaped like GCodeCursor.take().

**`takeFans()`**

The last speed of each fan switched since the last call, by fan id.

</details>

#### Functions

<details>
<summary>Functions (4)</summary>

**`stripComment(line)`**

Cuts a line at the first ";" not escaped by a backslash, as OctoPrint does.

**`streamedLine(line)`**

The line as OctoPrint streams it to the card, or None when it is not sent.

**`analyse(path, tools=1, filamentChanger=False, samples=SAMPLES, motorModel=None, g90Extruder=False)`**

Runs a G-code file through an odometer and returns its support points.

The result: bytes and lines sent to the card (without line ends), the tool setup
and motor model used, the points, the last one at the end of the file, and the
commands that switch a fan on or off; a mere change of speed is left out.

**`lineEnd(analysis, sdSize=None)`**

Bytes per line end on the card, fitted to the file's size there.

DEFAULT_LINE_END without a size; None when the size does not fit the analysis.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.slicerplate`

Which build plate a print file asks for, read from the slicer's comments.

OrcaSlicer, Bambu Studio and their forks write the plate type of the print
(curr_bed_type) with their settings, at the start or the end of the G-code. Any
slicer can carry a mark of the user's own, "; mmpp_plate = &lt;value&gt;", added to a
custom start G-code; Orca-type slicers also take "mmpp_plate=&lt;value&gt;" in their
printer, filament or process notes. The value names a part ("#3"), a part name or
a plate type.

#### Functions

<details>
<summary>Functions (2)</summary>

**`readPlateInfo(path)`**

The plate a G-code file asks for: bedType (the slicer's plate type, None
when the slicer offers no choice), plateRef (the user's mark), refSource
(gcode or notes) and slicer (its name and version), each None when missing.

**`parseLines(lines)`**

readPlateInfo for lines already read.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.tasks`

Maintenance tasks: which counters can trigger them, input checks and due state.

#### class `TaskValidationError`

Bases: `ValueError`

The submitted task is not valid; messages lists every problem.

#### Functions

<details>
<summary>Functions (20)</summary>

**`extrusionKey(index)`**

The extrusion counter of a tool head; the first one is plain "extrusion".

**`toolChangesKey(index)`**

The counter of how often a tool head was picked up.

**`filterKey(filterId)`**

The run time counter of an air filter.

**`filterId(key)`**

The air filter id (a string) of a filter counter, or None.

**`toolIndex(key, prefix)`**

The head number of a key like "&lt;prefix&gt;tool&lt;n&gt;", or None.

**`extrusionIndex(key)`**

The head number of an extrusion counter, or None.

**`toolChangesIndex(key)`**

Return the tool index of a tool changes counter key, or None.

**`headKey(counter, index)`**

The counter of one tool head, see HEAD_COUNTERS.

**`wholePrinterKey(key)`**

The counter of the whole printer a tool head's one belongs to; other keys stay.

**`flatValue(values, key)`**

A value of a flat counter set (triggerValues), None if it is missing.

A set without the counter of a tool head has the whole printer's for it.

**`flatDifference(values, baseline)`**

What every counter of a flat set counted since baseline; nothing below zero.

**`counterValue(counters, key)`**

The current value of a trigger counter, or None if the snapshot lacks it.

**`availableCounters(counters, active=None)`**

The counters a task can use: the counted ones (active, printer setup), or
without a setup the fixed ones and every heater, fan, motor, air filter and tool
head counted so far.

**`triggerValues(counters)`**

Every trigger counter with a value, by trigger key, and those of each tool head
(HEAD_COUNTERS), which only the parts there count on.

**`isNumber(value)`**

Return whether the value is a finite real number (booleans excluded).

**`validateTask(data, available, now=None, current=None, guides=None)`**

Checks a submitted task and returns its cleaned fields.

available lists the counters a task may use; the counter of the task being
edited (current) stays allowed, even if it is not reported right now.
lastDone (a Unix timestamp, only for new tasks) must not lie after now.
guides is the set of existing guide ids, None skips that check; a change
that does not send guides keeps them.

**`validateParts(value, errors)`**

Checks a list of parts; returns it cleaned, an empty list if there is none.

**`validateDone(data, now=None)`**

Checks a "done" request; returns (note fields, doneAt, parts).

doneAt is a Unix timestamp or None; parts are the parts used, or None when the
request names none, so the task's own list applies.

**`taskState(task, counters, now)`**

Due state of a task: one part per trigger, the further one decides.

task holds counter, interval, reference, intervalDays and since (Unix
timestamp); now is a Unix timestamp. A part whose counter is missing
has no progress and never makes the task due; neither does one whose
counter is switched off (counterDisabled), which is marked disabled.

**`alertTransition(alertedStatus, status)`**

The state to alert for when a task climbs above its alerted state, else None.

A drop is no transition: the alerted state only goes down when the task is
changed or done, so a counter missing for a moment gives no second alert.

</details>

### `octoprint_MaintenanceManagerProPlus.utils.trips`

Job and trip counters: what the lifetime counters added since a print or a reset.

#### Functions

<details>
<summary>Functions (4)</summary>

**`core(snapshot)`**

The counters of a snapshot without its tracking start, as kept for a job or
trip.

**`difference(current, baseline)`**

What current counted since baseline, in the same form; nothing goes below zero.

A counter that baseline lacks (a heater, fan, motor, air filter or tool head added
later) counts from zero; one that current lacks (stored before it was counted) is
left out.

**`tripState(key, entry, current, trackingStarted)`**

The job or a trip as shown: when it started and what it counted.

entry is the stored row (startedAt, endedAt, baseline, final) or None. A trip
never reset counts from the tracking start, like the lifetime counters; without
a print so far the job is None. A job runs until it has its final counters.

**`tripStates(trips, current, trackingStarted)`**

The job and every trip, by key; current is a counter snapshot.

</details>

## JavaScript

### `octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-APIClient.js`

REST client for the MaintenanceManagerProPlus blueprint routes.

Author: Ajimaru
License: AGPLv3

#### `MaintenanceManagerProPlusAPIClient(pluginId, baseUrl)`

Calls the plugin's blueprint routes; task methods return OctoPrint's promise.

**Parameters**

- `pluginId` (string): Plugin identifier.
- `baseUrl` (string): OctoPrint's base URL.

<details>
<summary>Members (26)</summary>

**`url(path)`**

Return the full URL of a plugin blueprint route.

**Parameters**

- `path` (string): Route path.

**Returns (string):** URL.

**`callCounters(responseHandler)`**

Raw counters; later changes arrive as plugin messages.

**Parameters**

- `responseHandler` (function(Object)): Gets counters, trips, active and fans.

**`resetTrip(key)`**

Starts trip "a" or "b" again from zero; answers with the job and both trips.

**Parameters**

- `key` (string): Trip key.

**Returns (Promise):** Request.

**`setFilterManual(filterId, on)`**

Switches an air filter run by hand; answers with every air filter.

**Parameters**

- `filterId` (string): Air filter id.
- `on` (boolean): Running.

**Returns (Promise):** Request.

**`setMaintenanceMode(on, unload)`**

Switches the maintenance mode; answers with its new state.

**Parameters**

- `on` (boolean): Whether loading files and print starts are blocked.
- `[unload]` (boolean): Take a loaded file out first.

**Returns (Promise):** Request.

**`callBuildPlate()`**

The build plate check: mode, plates at the bed, last detection, open warning.

**Returns (Promise):** Request.

**`dismissBuildPlate()`**

Closes the build plate warning for everyone; answers with the check.

**Returns (Promise):** Request.

**`callTasks()`**

Loads the tasks with their state and the available counters.

**Returns (Promise):** Request.

**`createTask(task)`**

Adds a task.

**Parameters**

- `task` (Object): Task fields.

**Returns (Promise):** Request answering with the task list.

**`updateTask(taskId, task)`**

Changes a task.

**Parameters**

- `taskId` (number): Task id.
- `task` (Object): Task fields.

**Returns (Promise):** Request answering with the task list.

**`deleteTask(taskId)`**

Deletes a task; its history stays.

**Parameters**

- `taskId` (number): Task id.

**Returns (Promise):** Request answering with the task list.

**`markTaskDone(taskId, data)`**

Marks a task as done.

**Parameters**

- `taskId` (number): Task id.
- `data` (Object): Optional `note`, `doneAt`, `parts` and `swap`.

**Returns (Promise):** Request answering with the task list.

**`repeatTask(taskId)`**

Brings back a completed one-time task.

**Parameters**

- `taskId` (number): Task id.

**Returns (Promise):** Request answering with the task list.

**`callSchedule(start, end)`**

Log entries and open tasks with their due dates between two Unix timestamps.

**Parameters**

- `start` (number): Unix timestamp.
- `end` (number): Unix timestamp.

**Returns (Promise):** Request.

**`callLog(params)`**

Loads one page of the history, newest first, with its total and filter options.

**Parameters**

- `params` (Object): limit, offset and the filter: q, task, from, to.

**Returns (Promise):** Request.

**`exportLog(body)`**

The filtered history as a file.

**Parameters**

- `body` (Object): format, texts, counters and the filter of callLog.

**Returns (Promise&lt;{blob: Blob, name: string):** &gt;} The file; rejects with an Error naming what the server refused.

**`callParts()`**

Loads the parts with their totals, the places and the manage permission.

**Returns (Promise):** Request.

**`createPart(part)`**

Adds a part, in stock or installed at a place.

**Parameters**

- `part` (Object): Part fields.

**Returns (Promise):** Request answering with the parts.

**`updatePart(partId, part)`**

Changes a part's name, part number and notes.

**Parameters**

- `partId` (number): Part id.
- `part` (Object): Part fields.

**Returns (Promise):** Request answering with the parts.

**`deletePart(partId)`**

Deletes a part.

**Parameters**

- `partId` (number): Part id.

**Returns (Promise):** Request answering with the parts.

**`callGuides()`**

Loads the guides, their kinds and the manage permission.

**Returns (Promise):** Request.

**`createGuide(guide)`**

Adds a guide.

**Parameters**

- `guide` (Object): Title, url, kind and notes.

**Returns (Promise):** Request answering with the guides and the new id.

**`updateGuide(guideId, guide)`**

Changes a guide.

**Parameters**

- `guideId` (number): Guide id.
- `guide` (Object): Title, url, kind and notes.

**Returns (Promise):** Request answering with the guides.

**`deleteGuide(guideId)`**

Deletes a guide; tasks and parts lose their link to it.

**Parameters**

- `guideId` (number): Guide id.

**Returns (Promise):** Request answering with the guides.

**`installPart(partId, data)`**

Installs or moves a part, maybe replacing one.

**Parameters**

- `partId` (number): Part id.
- `data` (Object): `place`, `replaces`, `replacedTo` and `moveTasks`.

**Returns (Promise):** Request answering with the parts.

**`removePart(partId, data)`**

Takes a part to stock or retires it.

**Parameters**

- `partId` (number): Part id.
- `data` (Object): `to`: "stock" or "retired".

**Returns (Promise):** Request answering with the parts.

</details>

### `octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-database.js`

Database of the plugin: the "Database" settings tab (local SQLite or a shared
MySQL/MariaDB), and the notice shown when the database is not usable. Built on
Knockout passed in, so it also runs under Node for the tests; exported as
`MaintenanceManagerProPlusDatabase` in the browser and as a CommonJS module.

Author: Ajimaru
License: AGPLv3

<details>
<summary>Members (21)</summary>

**`identity(text)`**

Return the text unchanged; fallback when no translation function is given.

**Parameters**

- `text` (string): Text.

**Returns (string):** The same text.

**`unwrap(value)`**

Return the value of an observable, or the value itself.

**Parameters**

- `value` (any): Observable or plain value.

**Returns (any):** The value.

**`fill(template, values)`**

Fill `%(name)s` placeholders of a template with values.

**Parameters**

- `template` (string): Template text.
- `values` (Object): Values by placeholder name.

**Returns (string):** Filled text; unknown placeholders stay.

**`errorText(error, t)`**

A reason sent by the server in the viewer's language; unknown ones as they are.

**`statusNotice(database, t)`**

What to tell about the database state: {level, title, text}, or null when
all is well. level is "error" or "warning".

**`noticeKey(database)`**

A key per notice, so the same notice pops up once per page.

**`ageText(seconds, t)`**

Return how long ago something happened, as short translated text.

**Parameters**

- `seconds` (?number): Age in seconds, or null if stopped.
- `[t]` (Function): Translation function.

**Returns (string):** Age text.

**`instanceRows(instances, t)`**

The instances that use the shared database, for the table.

**`sumRows(rows)`**

Add up row counts.

**Parameters**

- `rows` (Object): Row counts by table.

**Returns (number):** Total.

**`localText(local, t)`**

What the local file holds of this instance, for the copy offer.

**`copyText(result, t)`**

The outcome of the copy at the last start.

**`testText(result, t)`**

The outcome of a connection test.

**`connectionBody(values)`**

The connection settings in the dialog, for a test before saving.

**`createSettings(ko, options)`**

Create the view model of the database settings.

**Parameters**

- `ko` (Object): Knockout.
- `options` (Object): Settings, API and translation options.

**Returns (Object):** View model.

**`setting(key)`**

Return the observable of a database setting.

**Parameters**

- `key` (string): Logical setting key.

**Returns (?Function):** The observable, or null.

**`value(key)`**

Return the value of a database setting.

**Parameters**

- `key` (string): Logical setting key.

**Returns (any):** The value.

**`applyStatus(database)`**

Take a pushed database status.

**Parameters**

- `database` (Object): Database status.

**`refresh()`**

Loads the state of the database and the instances sharing it.

**`test()`**

Tries the connection settings in the dialog, saved or not.

**`upgrade()`**

Downloads a dump of the database first, then upgrades its scheme.

**`dump()`**

Downloads a dump of the plugin's tables in the external database.

</details>

### `octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-format.js`

Display formatting for MaintenanceManagerProPlus, shared by navbar, tab and popup.
Pure functions, so they also run under Node for the tests; exported as
`MaintenanceManagerProPlusFormat` in the browser and as a CommonJS module.

Author: Ajimaru
License: AGPLv3

<details>
<summary>Members (126)</summary>

**`numberFormat(locale, digits)`**

Return a cached number format with a fixed number of decimals.

**Parameters**

- `[locale]` (string): Locale tag; underscores are allowed.
- `digits` (number): Number of decimals.

**Returns (Intl.NumberFormat):** The format.

**`significantFormat(locale)`**

Return a cached number format with at most two significant digits.

**Parameters**

- `[locale]` (string): Locale tag; underscores are allowed.

**Returns (Intl.NumberFormat):** The format.

**`isNumber(value)`**

Check for a finite number.

**Parameters**

- `value` (any): Value to check.

**Returns (boolean):** True for a finite number.

**`fixedUnit(measure, units)`**

The unit picked for a measure in options.units ({distance, extrusion, time}),
null where the unit is chosen automatically.

**`formatFixed(value, unit, locale)`**

A value in a picked unit: "1,234.5 h", "12.345 km".

**`pad(value)`**

Pad a number below ten with a leading zero.

**Parameters**

- `value` (number): Number to pad.

**Returns (string):** Two-digit number.

**`formatDistance(mm, locale)`**

Whole millimetres below 1 m, then metres or kilometres with three decimals.
The unit is picked on the rounded value, so 999.6 mm reads 1.000 m.

**`formatPrintTime(seconds, format)`**

"dhms": 1d 04h 05m 09s, units after the first one zero-padded.
"hms": 28:05:09, the hours keep counting past a day.

**`formatShortTime(seconds)`**

The two leading units of formatPrintTime's "dhms": 12d 08h, 4h 05m, 5m 09s.

**`toolIndex(name)`**

Return the index of a `toolN` heater name.

**Parameters**

- `name` (string): Heater name.

**Returns (?number):** Tool index, or null for other heaters.

**`hasHeater(heaters, name)`**

Check whether a heater name is in a heater map.

**Parameters**

- `heaters` (Object): Heaters by name.
- `name` (string): Heater name.

**Returns (boolean):** True if the heater exists.

**`parsePartKey(key)`**

Part id and metric of a part counter ("part:3:extrusion"), else null.

**`metricKind(metric)`**

Part metrics are times (seconds), distances (millimetres) or counts.

**`metricMeasure(metric)`**

Which display unit setting a part metric follows: extrusion has its own.

**`headIndex(key, prefix)`**

Return the tool head index of a per-head counter key.

**Parameters**

- `key` (string): Counter key.
- `prefix` (string): Prefix of the per-head counter.

**Returns (?number):** Head index, or null if the key does not match.

**`extrusionIndex(key)`**

The tool head of an extrusion counter: "extrusion" is the first one.

**`toolChangesIndex(key)`**

Return the tool head index of a tool changes counter key.

**Parameters**

- `key` (string): Counter key.

**Returns (?number):** Head index, or null.

**`extrusionKey(index)`**

Return the extrusion counter key of a tool head.

**Parameters**

- `index` (number): Head index.

**Returns (string):** Counter key.

**`toolChangesKey(index)`**

Return the tool changes counter key of a tool head.

**Parameters**

- `index` (number): Head index.

**Returns (string):** Counter key.

**`numbered(label, index, count)`**

Append a 1-based number to a label when there are several heads.

**Parameters**

- `label` (string): Base label.
- `index` (number): Head index.
- `count` (number): Number of heads.

**Returns (string):** Label, numbered if needed.

**`headIndices(values, active, indexOf, minimum)`**

Return the head indices to show: the active ones, else those with values.

**Parameters**

- `values` (Array): Per-head values.
- `active` (?Array&lt;string&gt;): Active counter keys, or null for all.
- `indexOf` (Function): Maps a counter key to a head index or null.
- `minimum` (number): Number of heads shown at least.

**Returns (Array&lt;number&gt;):** Head indices.

**`fanToolCount(fans)`**

The number of tools the fans belong to.

**`fanLabel(fan, labels, tools)`**

Names a fan of the printer setup; tool fans are numbered when there are several.

**`motorIds(counters, active)`**

Return the motor ids to show: the active ones, else those with travel.

**Parameters**

- `counters` (Object): Counter values.
- `active` (?Array&lt;string&gt;): Active counter keys, or null for all.

**Returns (Array&lt;string&gt;):** Motor ids.

**`motorLabel(id, labels)`**

Names a motor that drives several axes: "Motor A".

**`fanList(counters, labels)`**

Return the labelled fans plus fans that only appear in the counters.

**Parameters**

- `counters` (Object): Counter values.
- `labels` (Object): Labels with a `fans` list.

**Returns (Array&lt;Object&gt;):** Fans with id and label.

**`filterList(counters, labels)`**

Return the labelled air filters plus filters that only appear in the counters.

**Parameters**

- `counters` (Object): Counter values.
- `labels` (Object): Labels with a `filters` list.

**Returns (Array&lt;Object&gt;):** Air filters.

**`filterLabel(entry, labels)`**

Names an air filter: its name and, if given, its place.

**`counterSpecs(counters, labels, active, withFans)`**

Build the specs of all counters to show: key, label, kind and value getter.

**Parameters**

- `counters` (Object): Counter values.
- `labels` (Object): Translated labels.
- `active` (?Array&lt;string&gt;): Active counter keys, or null for all.
- `withFans` (boolean): Whether to include the fans.

**Returns (Array&lt;Object&gt;):** Counter specs.

**`counted()`**

Count every counter while no active list is given.

**Returns (boolean):** Always true.

**`counted(key)`**

Check whether a counter is in the active list.

**Parameters**

- `key` (string): Counter key.

**Returns (boolean):** True if the counter is active.

**`heater(name)`**

Return a getter for the on-time of a heater.

**Parameters**

- `name` (string): Heater name.

**Returns (Function):** Getter that takes the counter values.

**`field(name)`**

Return a getter for a counter field.

**Parameters**

- `name` (string): Field name.

**Returns (Function):** Getter that takes the counter values.

**`formatCount(value, locale)`**

Format a count without decimals.

**Parameters**

- `value` (number): Count; rounded down.
- `[locale]` (string): Locale tag.

**Returns (string):** Formatted count.

**`specText(spec, value, options)`**

Format a counter value according to its spec kind (count, time, length, ...).

**Parameters**

- `spec` (Object): Counter spec.
- `value` (number): Counter value.
- `options` (Object): Formatting options such as `locale` and units.

**Returns (string):** Formatted value.

**`filterFields(spec)`**

Return the air filter fields of a counter spec for the UI.

**Parameters**

- `spec` (Object): Counter spec.

**Returns (Object):** `filterId`, `manual` and `running`.

**`counterRows(counters, options)`**

The rows shown in navbar and popup: the lifetime counters.

**`counterTable(counters, trips, options)`**

The rows of the counter table: lifetime, job, trip A and trip B per counter.
The rows follow the lifetime counters; a counter a job or trip lacks (a heater
reported later) shows 0, and "-" stands for no job yet. Only here fans show.

**`counterColumns(counters, trips, options)`**

The heads of the counter table: lifetime, job, trip A and trip B, each with its
title, since when (the date, the full time as tooltip) and whether it can be reset.
Every column has every field, as the bindings read them all. options holds the
texts, sprintf and the date formatters (Unix timestamp -&gt; text).

**`column(key, title, text, timestamp, resettable)`**

Build a column of the counter table header.

**Parameters**

- `key` (string): Counter key.
- `title` (string): Column title.
- `text` (string): Detail text; may contain a `%(date)s` placeholder.
- `timestamp` (?number): Date shown in the detail, if any.
- `resettable` (boolean): Whether the counter can be reset.

**Returns (Object):** Column data.

**`counterKind(key)`**

Trigger counters are times (seconds), distances (millimetres) or counts.

**`counterMeasure(key)`**

Which display unit setting a counter follows: extrusion has its own.

**`measureUnit(measure, units)`**

Return the display factor and unit of a measure.

**Parameters**

- `measure` (string): Measure such as time or length.
- `units` (Object): Unit preferences.

**Returns ({factor: number, unit: string):** } Factor and unit.

**`defaultTaskCounter(available)`**

The counter a new task starts with: the power-on time, which stands still while
the printer is off. None when it is not counted.

**`taskUnit(key, units)`**

Return the display factor and unit of a counter used by a task.

**Parameters**

- `key` (string): Counter key.
- `units` (Object): Unit preferences.

**Returns ({factor: number, unit: string):** } Factor and unit.

**`counterLabel(key, labels, tools)`**

Names a trigger counter like the counter rows; tools counts the tool heaters,
labels.fans lists the fans of the printer setup, labels.filters the air filters.

**`toolHeaterCount(keys)`**

Counts the tool heads among counter keys: their heaters, extruders and changes.

**Parameters**

- `keys` (string[]): Counter keys.

**Returns (number):** Number of tool heads.

**`toDialogUnits(key, value, units)`**

Intervals are entered in the picked units (options.units), else in hours and
metres; counts as they are.

**`fromDialogUnits(key, value, units)`**

Converts a dialog value (comma allowed) back to seconds, millimetres or the count.

**Parameters**

- `key` (string): Counter key.
- `value` ((string|number)): Value as entered.
- `[units]` (Object): Picked display units.

**Returns (?number):** Value in the counter's unit, null when not a number.

**`dialogUnit(key, units)`**

Unit shown in the task dialog for a counter.

**Parameters**

- `key` (string): Counter key.
- `[units]` (Object): Picked display units.

**Returns (string):** The picked unit, else `h` for times, `m` for distances, `×` for counts.

**`formatAmount(value, unit, locale, roundDown)`**

Format an amount with a unit: one decimal below 10, else none.

**Parameters**

- `value` (number): Amount.
- `unit` (string): Unit suffix.
- `[locale]` (string): Locale tag.
- `roundDown` (boolean): Round down instead of to the nearest value.

**Returns (string):** Formatted amount, or "-" if it is not a number.

**`formatInterval(value, unit, locale)`**

Format an interval as entered: up to two decimals, trailing zeros dropped.

**Parameters**

- `value` (number): Interval.
- `unit` (string): Unit suffix.
- `[locale]` (string): Locale tag.

**Returns (string):** Formatted interval, or "-" if it is not a number.

**`partText(measure, part, locale, units)`**

"312 h / 500 h", "2.5 d / 180 d"; an unknown counter reads "- / 500 h". measure
is "days" or what counterMeasure gives; units holds the picked display units.

**`progressPercent(progress)`**

Progress as a whole percentage for a progress bar, clamped to 0–100.

**Parameters**

- `progress` (?number): Share of the interval used.

**Returns (number):** Percentage.

**`worstStatus(tasks)`**

The most urgent status among tasks.

**Parameters**

- `tasks` (Object[]): Tasks with their state.

**Returns (string):** `ok`, `soon` or `due`.

**`countStatus(tasks, status)`**

Counts the tasks with a given status.

**Parameters**

- `tasks` (Object[]): Tasks with their state.
- `status` (string): `ok`, `soon` or `due`.

**Returns (number):** Number of tasks.

**`isCompleted(task)`**

Check whether a task is completed.

**Parameters**

- `task` (Object): Task.

**Returns (boolean):** True if completed.

**`alertStatus(task)`**

Return the alert status of a task.

**Parameters**

- `task` (Object): Task.

**Returns (?string):** "soon" or "due", or null if the task does not alert.

**`byName(a, b)`**

Compare two items by name, for sorting.

**Parameters**

- `a` (Object): First item.
- `b` (Object): Second item.

**Returns (number):** Sort order.

**`pendingAlerts(tasks, lastSeen)`**

Tasks this browser has not been told about: alerted after lastSeen (a Unix
timestamp). Without lastSeen, on a browser's first visit, every task that is due
soon or due counts.

**`mergeAlerts(shown, incoming)`**

Adds new alerts to the shown ones; a task that climbs again replaces its entry.

**`currentAlerts(shown, tasks)`**

Keeps the shown alerts whose task is still due soon or due, with its current state.

**`alertSummary(entries)`**

What the notice shows: due tasks first; seen is what the browser keeps once it is closed.

**`dueForPrintStart(tasks)`**

Open tasks with alerts on that are due now, for the print start warning.

**`usedText(entry, options)`**

What a task used between two completions: "312 h Hotend heater · 41 d".

**`formatQuantity(quantity, locale)`**

A part quantity as typed: up to three decimals, no trailing zeros.

**`partLink(ref)`**

The web address of a part number or link, or null when it is no http(s) link.

**`partItems(parts, locale)`**

Parts for display: "2× Nozzle 0.4" with the part number or link beside it.

**`partsText(parts, locale)`**

All parts in one line: "1× Nozzle 0.4, 2× M3 screw"; empty without parts.

**`cleanParts(rows)`**

The parts of a dialog as the server takes them. Rows without name and part
number are left out, as are rows not ticked as used; a quantity that is no
number is sent as typed, so the server reports it.

**`partSuggestions(field, tasks, entries, tracked)`**

Collect distinct values of a part field from tasks, log entries and parts.

**Parameters**

- `field` (string): Part field such as name or ref.
- `tasks` (Array): Tasks.
- `entries` (Array): Log entries.
- `tracked` (Array): Tracked parts.

**Returns (Array&lt;string&gt;):** Suggestions.

**`add(value)`**

Add a value once, ignoring case and blanks.

**Parameters**

- `value` (any): Value to add.

**`partNames(tasks, entries, tracked)`**

Every part name of the tasks, the history and the tracked parts, sorted, for
name suggestions.

**`partRefs(tasks, entries, tracked)`**

Every part number or link, likewise.

**`refForName(name, tasks, entries, tracked)`**

The part number or link that goes with a part name, the latest one first.

**`look(part)`**

Take the reference of the first part whose name matches.

**Parameters**

- `part` (Object): Part to check.

**`partTitle(part)`**

"#3 Nozzle 0.4".

**`partQuantity(part)`**

The pieces of a part entry, at least one.

**`isUnusedPart(part)`**

Never installed: such parts are alike and can share an entry.

**`partKind(part)`**

Names a part's kind: equal for the same name and part number, whatever the case.

**`isSpare(part)`**

A spare in stock that is like any other of its kind; a build plate never is.

**`sparesOf(parts, part)`**

The stock entries with unused spares of a part's kind: {entries, count}.

**`installedOf(parts, part)`**

The installed parts of a part's kind, itself included.

**`sparesText(parts, part, labels)`**

"3 spares in stock" for an installed part, empty without any.

**`stockTitle(part, labels)`**

"#3 Nozzle 0.4 (5 in stock)"; the pieces only when there are several.

**`metricLabel(metric, labels)`**

Return the label of a part metric.

**Parameters**

- `metric` (string): Metric key.
- `labels` (Object): Labels with a `metrics` map.

**Returns (string):** Label, or the key if there is none.

**`placeToolCount(places)`**

How many tool heads the places hold.

**`placeLabel(place, labels, tools)`**

Names a place like the counters: "Tool head 2", "Bed", "Y axis", "Motor A" or a
fan; tools is the number of tool heads.

**`metricText(metric, value, options)`**

A metric value in the picked units: "12.4 h", "1.250 m", "3".

**`partRows(parts, live, options, filter)`**

The rows of the parts table: installed first, then stocked, then retired.
live holds totals pushed since the parts were loaded, by part id; filter is
a status ("installed", "stock", "retired") or "all". options holds labels,
locale, units, tools and dateText (Unix timestamp -&gt; text).

**`spareKey(row)`**

What unused spares of one kind share, or null for a row that stands alone.

**`groupPartRows(rows, open)`**

partRows with several entries of one spare (same name and part number) under a
group row {group: true, key, name, ref, quantityText, numbers, open, first};
open says by key which groups show their entries.

**`purchaseText(part, options)`**

"Vendor · 12.03.2026 · 24.90 €": what is known of a part's purchase.

**`wearText(part, totals, options)`**

"35 % used · 16.18 € left" for a part with a price and an expected life.

**`historyText(metric, value, options)`**

A metric in the install history: times as formatShortTime unless a unit is picked.

**`periodOutText(period, labels)`**

"→ stock, for #7": where an install period ended and which part came instead.

**`partHistory(part, live, options)`**

The install history of a part: every period, newest first, with what it counted
there, and a total row. live holds the part's pushed totals (or nothing); the
open period then gets what they add over the closed ones. options as for
partRows, plus now (Unix seconds).

**`partSwapText(swap)`**

"#1 Nozzle 0.4 → #2 Nozzle 0.4" for a part swapped when a task was done.

**`historyRows(entries, options)`**

History rows of log entries (newest first, one page as the server filtered it).
options.repeatable maps a completed one-time task's id to its newest entry's
id: that entry can repeat the task.

**`exportCounters(keys, options)`**

Label, unit and divisor of each counter key, for the history export: the
same names and display units as the task list. Counts have no unit.

**`taskRows(tasks, options)`**

The rows of the task table: one progress bar per trigger, the further one first.
Completed one-time tasks are left out.

**`dateInputValue(date)`**

Value of an &lt;input type="date"&gt; for the local day of a Date.

**`isBadDateInput(value, badInput)`**

Whether a date field holds no usable day: typed in part or one that does not
exist (badInput, its value is empty then), or with a year such as 26, which
browsers take as year 26.

**`dateInputToTimestamp(value, now)`**

Unix timestamp of the local start of an &lt;input type="date"&gt; day.
Empty or today gives null, so the server takes the current time.

**`fill(template, values)`**

Fills "%(name)s" placeholders like _.sprintf, which the tests do not have.

**`firstDayOfWeek(setting, localeFirstDay)`**

0 = Sunday ... 6 = Saturday; "locale" takes the first day of the language.

**`rotateWeekdays(names, firstDay)`**

Weekday names given Sunday first (as moment has them), starting at firstDay.

**`scheduleWeeks(year, month, firstDay, today)`**

The whole weeks a month (0-11) touches; each day with its key and day number,
and whether it lies in the month and is today.

**`scheduleRange(weeks)`**

Unix timestamps from the first shown day to the end of the last one.

**`scheduleEntries(data, today)`**

Entries by day key: log entries on the day they were done, open tasks on the
day they fall due; a due task stays on today. Most urgent first.

**`add(key, entry)`**

Add an entry to a day.

**Parameters**

- `key` (string): Day key.
- `entry` (Object): Schedule entry.

**`perDayAmount(key, value, locale, units)`**

Format a counter's average use per day; short times in minutes.

**Parameters**

- `key` (string): Counter key.
- `value` (number): Use per day.
- `[locale]` (string): Locale tag.
- `units` (Object): Unit preferences.

**Returns (string):** Formatted amount.

**`rateText(rate, key, options)`**

"Ø 1.6 h per day, last 30 days"; options.labels has the two templates.

**`leftText(task, options)`**

What the counter trigger of a task has left: "8 h left".

**`dayDifference(timestamp, today)`**

Calendar days from today to the local day of a Unix timestamp.

**`dateOnlyFormat(format)`**

The date part of a moment date and time format: "YYYY-MM-DD HH:mm" -&gt; "YYYY-MM-DD".

**`reportPercent(progress, locale)`**

Format a progress fraction as whole percent.

**Parameters**

- `progress` (number): Progress from 0 to 1.
- `[locale]` (string): Locale tag.

**Returns (string):** Formatted percent, or "-".

**`jobReportText(report, options)`**

The maintenance report of one print as plain text, for other plugins to show:
the file and its end, what the print wore and the tasks it moved. options holds
labels, locale, units, the texts and dateText (Unix timestamp -&gt; text).

**`moneyText(value, currency, locale)`**

A sum with two decimals and the currency symbol after it: "24.90 €".

**`parseMoney(text)`**

A price as typed (comma allowed); empty gives null, anything else NaN.

**`dayInputToTimestamp(value)`**

Unix timestamp of the local start of an &lt;input type="date"&gt; day, else null.

**`lifetimeToDialog(metric, value, units)`**

The expected life of a part in the dialog's unit (as for task intervals).

**`lifetimeFromDialog(metric, value, units)`**

An expected life as typed back to seconds, millimetres or the count.

**`lifetimeUnit(metric, units)`**

The unit the expected life is entered in for a metric.

**`partPrimaryMetric(metrics)`**

The metric that wears a part most among the ones it counted (utils/parts.py).

**`partWear(part, totals)`**

How far a part is used up by its expected life: {share 0..1, left}, else null.

</details>

### `octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-guides.js`

Sub-tab "Guides" of the Maintenance tab: links to maintenance and support
documents, and the guide links of tasks and parts. Built on Knockout passed in,
so it also runs under Node for the tests; exported as
`MaintenanceManagerProPlusGuides` in the browser and as a CommonJS module.

Author: Ajimaru
License: AGPLv3

<details>
<summary>Members (23)</summary>

**`identity(text)`**

Return the text unchanged; fallback when no translation function is given.

**Parameters**

- `text` (string): Text.

**Returns (string):** The same text.

**`escapeHtml(text)`**

Text for HTML: OctoPrint's confirmation dialog takes its message as HTML.

**`fill(template, values)`**

Fill `%(name)s` placeholders of a template with values.

**Parameters**

- `template` (string): Template text.
- `values` (Object): Values by placeholder name.

**Returns (string):** Filled text; unknown placeholders stay.

**`safeUrl(url)`**

The link if it is a web or mail address, else null.

**`kindLabel(kind, t)`**

The name of a kind; written out so the strings are extracted.

**`kindIcon(kind)`**

Return the Font Awesome icon class of a guide kind.

**Parameters**

- `kind` (string): Guide kind such as maintenance.

**Returns (string):** Icon class.

**`guideLinks(guides, ids, t)`**

The guides of ids that exist and have a safe link, in the order of ids.

**`guideUsage(guideId, tasks, parts)`**

The tasks and parts that link to a guide: {tasks: [name], parts: [name]}.

**`uses(item)`**

Check whether a task or part links the guide.

**Parameters**

- `item` (Object): Task or part.

**Returns (boolean):** True if it links the guide.

**`guideRows(guides, tasks, parts, kind, t)`**

The guides as rows of the table, by title, of one kind or all.

**`guideChoices(guides, t)`**

The guides to tick in a task or part dialog, by title.

**`linksHtml(links, escape)`**

Links of a list for HTML outside Knockout (the alert notice); escape: text → HTML.

**`createGuides(ko, options)`**

The guides sub-tab.

options: gettext, rows (the rows module), api {list, create, update, remove}
(promises), tasks() and parts() (for the usage column), errorMessages(error),
notifyError(error), confirm({title, message, proceed, onproceed}),
modal(name, "show"|"hide"), notes ({load(text, delta), read()} or null) and
changed() (after a change).

**`linksFor(ids)`**

The links of a task or part (its guide ids).

**`find(id)`**

Return a guide by id.

**Parameters**

- `id` (number|string): Guide id.

**Returns (?Object):** The guide, or null.

**`apply(data)`**

Take the guides from a server response.

**Parameters**

- `data` (Object): Response with the guides.

**`load()`**

Load the guides from the server.

**Returns (Promise):** Resolves once the guides are applied.

**`clear()`**

Forget the loaded guides.

**`request(promise, state, modal)`**

Run a guide request: show saving state, apply the result, close the dialog.

On failure the errors go to the dialog state, else to a notification.

**Parameters**

- `promise` (Promise): The API request.
- `state` (?Object): Dialog state with `saving` and `errors`.
- `modal` (?string): Dialog to close on success.

**Returns (Promise):** The request.

**`showEditor(row)`**

Open the guide editor for a guide, or for a new guide.

**Parameters**

- `row` (?Object): Guide row, or null for a new guide.

**`editorRequest()`**

Build the request body from the guide editor.

**Returns (Object):** Guide fields.

**`saveEditor()`**

Create or update the guide from the editor.

**Returns (Promise):** The request.

**`deleteGuide(row)`**

Ask for confirmation, naming the tasks and parts that use it, and delete a
guide.

**Parameters**

- `row` (Object): Guide row.

</details>

### `octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-mqtt.js`

Shared MQTT settings tab: topic preview, status line and the field adapter.
Keep this file identical in SpoolManagerExtended, TempETA and
MaintenanceManagerProPlus; only NAMESPACE differs. Pure functions run under
Node for the tests.

Author: Ajimaru
License: AGPLv3

<details>
<summary>Members (11)</summary>

**`slugify(value)`**

Same rules as slugify() in mqttcore.py.

**Parameters**

- `value` (any): Instance name or other text.

**Returns (string):** Lower case with `_` for everything else; `octoprint` when empty.

**`cleanTopic(value, fallback)`**

Same rules as cleanTopic() in mqttcore.py.

**Parameters**

- `value` (any): Topic as entered.
- `fallback` (string): Returned when nothing is left.

**Returns (string):** Topic without wildcards and outer slashes.

**`stateTopic(base, instance, append)`**

The plugin's topic root, with or without the instance name.

**Parameters**

- `base` (string): Base topic.
- `instance` (string): Instance name.
- `append` (boolean): Whether to append the instance name.

**Returns (string):** Topic.

**`topicList(base, instance, append, entries)`**

entries: [{suffix, note}]; suffix "" is the state topic itself.

**Parameters**

- `base` (string): Base topic.
- `instance` (string): Instance name.
- `append` (boolean): Whether to append the instance name.
- `entries` (Object[]): Topic suffixes with notes.

**Returns (Object[]):** `{topic, note}` for the topic preview.

**`deviceName(product, instance)`**

Same as Identity.device() in mqttcore.py.

**Parameters**

- `product` (string): Plugin name shown in Home Assistant.
- `instance` (string): Instance name.

**Returns (string):** Device name, e.g. `TempETA (workshop)`.

**`ageText(seconds, t)`**

Describe how long ago something happened.

**Parameters**

- `seconds` (number): Age in seconds.
- `t` (Function): gettext function.

**Returns (string):** "just now", "… s ago", "… min ago" or "… h ago"; empty for invalid input.

**`statusView(status, t)`**

Three badges: state "ok", "warn" or "off" plus a label and an optional detail.

**Parameters**

- `status` (?Object): Status from the plugin API, or null while loading.
- `t` (Function): gettext function.

**Returns (Object):** Badges `plugin`, `broker` and `ha`, each with `state` and `text`.

**`createSettings(ko, options)`**

Knockout adapter the shared tab template binds to.

**Parameters**

- `ko` (Object): Knockout.
- `options` (Object): Adapter options.
- `options.settings` (Function): The plugin's settings observables, or null before load.
- `options.keys` (Object): Setting name for each of KEYS.
- `options.topics` (Function): Returns `[{suffix, note}]` of the plugin's topics.
- `options.fetchStatus` (Function): Returns a promise of `{status, instancePlaceholder}`.
- `[options.available]` (Function): Returns false to disable the whole tab.
- `options.product` (string): Device name in Home Assistant, before the instance.
- `options.defaults` (Object): `{base, prefix}`.
- `options.interval` (Object): `{min, max, step}` of the publish interval.

**Returns (Object):** Computed fields and `refresh()` for the template.

**`setting(key)`**

Return the value of an MQTT setting by its logical key.

**Parameters**

- `key` (string): Logical key, mapped to a setting name by `options.keys`.

**Returns (any):** The setting observable, or null if it is missing.

**`refresh()`**

Load the MQTT status and the instance-name placeholder from the plugin.

**`done()`**

Clear the refreshing flag once the status request has finished.

</details>

### `octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-notes.js`

Formatted notes of tasks and done tasks: the Quill editor and the read-only display.
The helpers without an editor are pure, so they also run under Node for the tests;
exported as `MaintenanceManagerProPlusNotes` in the browser and as a CommonJS module.

Author: Ajimaru
License: AGPLv3

<details>
<summary>Members (9)</summary>

**`normalizeLinkUrl(url)`**

A link without a scheme points to another site; the browser would otherwise
resolve it against the OctoPrint page.

**`parseDelta(delta)`**

The stored editor document, or null if there is none or it is not valid.

**`repairDeltaLinks(delta)`**

Link addresses of a stored document, normalized: loading it skips the editor's check.

**`escapeHtml(text)`**

Escape text for use in HTML.

**Parameters**

- `text` (string): Text.

**Returns (string):** Escaped text.

**`displayHtml(text, html)`**

HTML to show for a note: the sanitized HTML from the server, or the plain text of
notes written before formatting existed.

**`createEditor(Quill, element, bounds)`**

Creates the editor in an element. Each plugin with Quill ships its own build under
the same global, so the link check is patched on this editor's own registry.

**Parameters**

- `Quill` (Function): The Quill constructor.
- `element` (Element): Element to turn into the editor.
- `[bounds]` (Element): Element the link popup stays within.

**`link.sanitize(url)`**

Normalize a link URL, then run the original sanitizer on it.

**Parameters**

- `url` (string): Entered URL.

**Returns (string):** Sanitized URL.

**`load(editor, text, delta)`**

Puts a stored note into the editor; notes without a document load as text.

**`read(editor)`**

The note of the editor as plain text, document (JSON) and HTML; empty if blank.

</details>

### `octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-parts.js`

Sub-tab "Parts" of the Maintenance tab: the tracked parts, their dialogs and the
part swap of the done dialog. Built on Knockout passed in, so it also runs under
Node for the tests; exported as `MaintenanceManagerProPlusParts` in the browser
and as a CommonJS module.

Author: Ajimaru
License: AGPLv3

<details>
<summary>Members (59)</summary>

**`identity(text)`**

Return the text unchanged; fallback when no translation function is given.

**Parameters**

- `text` (string): Text.

**Returns (string):** The same text.

**`escapeHtml(text)`**

Text for HTML: OctoPrint's confirmation dialog takes its message as HTML.

**`fill(template, values)`**

Fill `%(name)s` placeholders of a template with values.

**Parameters**

- `template` (string): Template text.
- `values` (Object): Values by placeholder name.

**Returns (string):** Filled text; unknown placeholders stay.

**`taskPartId(task, format)`**

The installed part a task counts on, or null: its counter is "part:&lt;id&gt;:…".

**`swapOutOptions(parts, task, format, labels, tools)`**

The installed parts a done task can swap, the one it counts on first.

**`swapInOptions(parts, out, format, t, labels)`**

What replaces it: a part in stock, or a new part named like the old one.

**`defaultSwapIn(parts, out)`**

A spare named like the old part comes first, else a new part.

**`metricsAt(places, key)`**

The metrics a place counts, without a place those of every place.

**Parameters**

- `places` (Object[]): Places with their metrics, as sent by the server.
- `key` (?string): Place key.

**Returns (string[]):** Metrics.

**`defaultReplaces(parts, place, name, ownId, plate)`**

The part a newly installed one most likely replaces: same name, else none.

**`isPlate(part)`**

Check whether a part is a build plate.

**Parameters**

- `part` (Object): Part.

**Returns (boolean):** True if the part has bed types.

**`defaultPlace(part, places)`**

Where a part goes first: its last place; a build plate on the bed.

**`nextPlace(first, taken, places)`**

Where the next piece of a part goes: pieces at a tool head take the following
heads, around to the first, that have none yet; others go where the first is.

**`isToolHead(place)`**

Check whether a place is a tool head (`toolN`).

**Parameters**

- `place` (string): Place key.

**Returns (boolean):** True for a tool head.

**`splitBedTypes(bedTypes, known)`**

Splits a part's plate types into the known ones and the user's own.

**`joinBedTypes(known, otherText)`**

The plate types to send: the checked known ones, then the typed ones.

**`swapRequest(outId, inValue, outTo)`**

The body of a done request's part swap, null without one.

**`createParts(ko, options)`**

The Parts sub-tab. options: api (list, create, update, remove, install, take:
each returns a thenable), format, rows (the rows module), gettext,
labels() (format labels), units(),
locale(), dateText, dateInput (format.dateInputValue), dateToTimestamp,
errorMessages(error), notifyError(error), refForName(name),
guideTitles(ids) (optional, for the search),
confirm({title, message, proceed, onproceed}),
modal(name, "show"|"hide"), notes ({load(text, delta), read()} or null) and
changed() (after every change, to reload the tasks).

**`labels()`**

Return the translated labels.

**Returns (Object):** Labels.

**`currency()`**

Return the configured currency, or an empty string.

**Returns (string):** Currency.

**`placeText(place)`**

Return the display label of a place.

**Parameters**

- `place` (string): Place key.

**Returns (string):** Label.

**`found(row)`**

Check a part row against the search text.

**Parameters**

- `row` (Object): Part row.

**Returns (boolean):** True if the row matches.

**`toggleGroup(row)`**

Open or close a group of parts in the table.

**Parameters**

- `row` (Object): Group row.

**`installFromGroup(row)`**

Installs a piece of the oldest entry of a group.

**`isExpanded(row)`**

Check whether a part's history is shown.

**Parameters**

- `row` (Object): Part row.

**Returns (boolean):** True if expanded.

**`toggleHistory(row)`**

Show or hide a part's history.

**Parameters**

- `row` (Object): Part row.

**`historyFor(row)`**

The install history of a row's part, with the newest pushed totals.

property **`names`**

The parts as the format labels name them: {id, name}.

**`find(id)`**

Return a part by id.

**Parameters**

- `id` (number|string): Part id.

**Returns (?Object):** The part, or null.

**`apply(data)`**

Take parts, places and known bed types from a server response.

**Parameters**

- `data` (Object): Response with the parts.

**`applyLive(metrics)`**

Take the live metrics of the installed parts.

**Parameters**

- `metrics` (Object): Metrics by part.

**`load()`**

Load the parts from the server.

**Returns (Promise):** Resolves once the parts are applied.

**`clear()`**

Forget the loaded parts and live metrics.

**`request(promise, state, modal)`**

Run a part request: show saving state, apply the result, close the dialog.

On failure the errors go to the dialog state, else to a notification.

**Parameters**

- `promise` (Promise): The API request.
- `state` (?Object): Dialog state with `saving` and `errors`.
- `modal` (?string): Dialog to close on success.

**Returns (Promise):** The request.

**`piecesWanted()`**

Return the number of pieces entered in the editor, if it is in range.

**Returns (?number):** Pieces, or null if invalid.

**`fillPlaces(restart)`**

Offer one place for each further piece; picked ones stay unless `restart`.

**Parameters**

- `restart` (boolean): Start the list over.

**`showSpares(part)`**

Show the number of spares of a part's kind in the editor.

The field is locked when the spares are spread over several entries.

**Parameters**

- `part` (Object): Part.

**`countedMetrics()`**

The counters the expected life can use: those of the part's place, in stock
those of any place.

**Returns (string[]):** Metrics; all of them while none is known.

**`offeredMetric(metric)`**

The counter if it is on offer, else the one to start with at the place.

**Parameters**

- `metric` (string): Metric.

**Returns (string):** Metric.

**`showEditor(row)`**

Open the part editor for a part, or for a new part.

**Parameters**

- `row` (?Object): Part row, or null for a new part.

**`showCopy(row)`**

A new part that starts with the data of another one; what that one counted
and when it was bought stay behind.

**`openEditor(part, copy)`**

Fill the part editor and open it.

**Parameters**

- `part` (?Object): Part to edit or copy, or null for a new part.
- `copy` (boolean): Create a copy instead of editing.

**`showLife(part)`**

Show a part's lifetime in the editor: its own, else the one of its task.

**Parameters**

- `part` (?Object): Part.

**`lifeRequest()`**

Return the lifetime fields to send; an unchanged value is sent as loaded.

**Returns (Object):** `lifetime` and `lifetimeMetric`.

**`suggestRef()`**

Typing a known name fills in its part number, if none is given yet.

**`editorRequest()`**

Build the request body from the part editor.

**Returns (Object):** Part fields.

**`countRequest(text)`**

Return a whole number as number, anything else as text for the server to
reject.

**Parameters**

- `text` (string): Entered text.

**Returns (number|string):** Value to send.

**`moneyRequest(text)`**

Return a parsed price, or the text if it cannot be parsed.

**Parameters**

- `text` (string): Entered text.

**Returns (?number|string):** Value to send.

**`hasBadDate(state, modal)`**

Show a date error in the dialog, if there is one.

**Parameters**

- `state` (Object): Dialog state.
- `modal` (string): Dialog id.

**Returns (boolean):** True if a date is invalid.

**`saveEditor()`**

Save the part from the editor.

**Returns (?Promise):** The request, or null if the input is invalid.

**`openInstall(partId, place, replaces, pickPart)`**

Fill the install dialog and open it.

**Parameters**

- `partId` (?number): Part to install.
- `place` (string): Place to install it at.
- `replaces` (?Object): Part it replaces, if any.
- `pickPart` (boolean): Whether the user picks the part.

**`showInstall(row)`**

Installs a stocked part, or moves an installed one.

**`showReplace(row)`**

Replaces an installed part with a spare from stock.

**`installRequest()`**

Build the request body from the install dialog.

**Returns (Object):** Install fields.

**`saveInstall()`**

Install the part from the install dialog.

**Returns (?Promise):** The request, or null if the input is invalid.

**`showRemove(row)`**

Open the remove dialog for a part.

**Parameters**

- `row` (Object): Part row.

**`saveRemove()`**

Remove the part as chosen in the remove dialog.

**Returns (Promise):** The request.

**`retire(row)`**

Retire a part.

**Parameters**

- `row` (Object): Part row.

**Returns (Promise):** The request.

**`restock(row)`**

Put a part back into stock.

**Parameters**

- `row` (Object): Part row.

**Returns (Promise):** The request.

**`deletePart(row)`**

Ask for confirmation and delete a part.

**Parameters**

- `row` (Object): Part row.

</details>

### `octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-rows.js`

Keeps the row objects of a table over its updates. Knockout's `foreach` builds a new
table row for every new object, so rows rebuilt with each pushed counter would throw
the whole table away every time. Built on Knockout passed in, so it also runs under
Node for the tests; exported as `MaintenanceManagerProPlusRows` in the browser and
as a CommonJS module.

Author: Ajimaru
License: AGPLv3

<details>
<summary>Members (10)</summary>

**`sameValue(a, b)`**

Compare two values as sent by the server: plain objects, arrays and primitives.

**Parameters**

- `a` (any): First value.
- `b` (any): Second value.

**Returns (boolean):** True if both hold the same.

**`onlyChanges(observable)`**

Let an observable or computed notify only when its value really changed.

By default Knockout takes every object as changed, also an equal one.

**Parameters**

- `observable` (Function): Observable or computed.

**Returns (Function):** The same observable.

**`keepRows(ko, spec)`**

Create a function that takes the newly built rows and returns the kept ones.

A row is kept while its key and its fixed fields stay the same; its live fields
become observables and are updated in place. A row with another fixed field is
replaced. Without any added, removed, moved or replaced row the very same array
is returned.

**Parameters**

- `ko` (Object): Knockout.
- `spec` (Object): How to keep the rows.
- `spec.key` (Function): Returns the key of a row.
- `[spec.live]` (string[]): Fields that become observables.
- `[spec.lists]` (Object): Fields with rows of their own, by name: their spec.
- `[spec.quiet]` (string[]): Plain fields updated without a new row; the table must not show them.

**Returns (Function):** Takes an array of rows and returns the kept rows.

**`fixedFields(row)`**

The fields that a kept row must have in common with the new one.

**`wrap(row)`**

Wraps a new row: a copy with observables for the live fields.

**`write(observable, value)`**

Writes only a changed value: Knockout takes every array as changed.

**`update(entry, row)`**

Takes the new values into a kept row.

**`fits(entry, row)`**

Whether a kept row can show the new one without being replaced.

**`keptRows(ko, spec, read)`**

Create a computed of kept rows, see keepRows.

**Parameters**

- `ko` (Object): Knockout.
- `spec` (Object): How to keep the rows.
- `read` (Function): Builds the rows.

**Returns (Function):** Computed that notifies only when a row is added, removed, moved or replaced.

**`matches(query, texts)`**

Check a row against a search text: one of its texts contains it, case ignored.
The history search on the server follows the same rule.

**Parameters**

- `query` (string): Search text; empty matches every row.
- `texts` (Array): Texts of the row; missing ones are skipped.

**Returns (boolean):** True if the row matches.

</details>

### `octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus-setup.js`

Settings tab "Printer setup": the detected parts, the counter each one feeds and
the switches. The view builders are pure, so they also run under Node for the tests;
exported as `MaintenanceManagerProPlusSetup` in the browser and as a CommonJS module.

Author: Ajimaru
License: AGPLv3

<details>
<summary>Members (49)</summary>

**`identity(text)`**

Return the text unchanged; fallback when no translation function is given.

**Parameters**

- `text` (string): Text.

**Returns (string):** The same text.

**`fill(template, values)`**

Fills "%(name)s" and "%(name)d" placeholders.

**Parameters**

- `template` (string): Text with placeholders.
- `values` (Object): Values by name.

**Returns (string):** Filled text.

**`unwrap(value)`**

Return the value of an observable, or the value itself.

**Parameters**

- `value` (any): Observable or plain value.

**Returns (any):** The value.

**`valueLabels(t)`**

Return the translated labels of the setup property values.

**Parameters**

- `t` (Function): Translation function.

**Returns (Object):** Labels by property and value.

**`propertyTitles(t)`**

Return the translated titles of the setup properties.

**Parameters**

- `t` (Function): Translation function.

**Returns (Object):** Titles by property.

**`effectiveValue(detected, override)`**

The value in use: the one set here, else the detected one (null if unknown).

**Parameters**

- `detected` (Object): Detected property with its value.
- `override` (string): Setting, `auto` for the detected value.

**Returns ({value: any, manual: boolean):** } Value in use and whether it was set here.

**`sourceText(source, data, t)`**

Return the display text of where a setup value came from.

**Parameters**

- `source` (string): Source such as profile, printer, plugin or manual.
- `data` (Object): Setup data, for the connector name.
- `t` (Function): Translation function.

**Returns (string):** Source text.

**`detectedText(name, detected, labels)`**

Return the display text of a detected property value, with its detail.

**Parameters**

- `name` (string): Property name.
- `detected` (?Object): Detected value and detail.
- `labels` (Object): Value labels.

**Returns (?string):** Text, or null if nothing was detected.

**`chamberChoiceText(value, heaters, t)`**

The text of a chamber heater choice.

**Parameters**

- `value` (string): none, printer, pandaBreath or klipper:&lt;name&gt;.
- `heaters` (Object): Klipper heater kinds by name.
- `t` (Function): gettext.

**Returns (string):** Text.

**`chamberPart(data)`**

Return the chamber entry of the setup parts.

**Parameters**

- `data` (Object): Setup data.

**Returns (?Object):** The chamber part, or null.

**`chamberRow(data, t)`**

The counted chamber heater row: Auto, none and what this printer offers. A
choice stored for another printer stays listed, marked as not on this printer.

**Parameters**

- `data` (Object): /printersetup payload.
- `t` (Function): gettext.

**Returns (Object|null):** Row, null without chamber heater data.

**`propertyRows(data, options)`**

One row per property: the choices with "Auto (detected: ...)" first.

**Parameters**

- `data` (Object): /printersetup payload.
- `options` (Object): Overrides, labels and texts.

**Returns (Object[]):** Rows.

**`heatedBedRow(data, t)`**

The heated bed, shown with the properties but not set here: it comes from the
printer profile; a printer that reports its own (Klipper) confirms it.

**Parameters**

- `data` (Object): /printersetup payload.
- `t` (Function): gettext.

**Returns (Object|null):** title, text, source and whether the printer disagrees.

**`toolHeadsRow(data, t)`**

The tool heads, shown with the properties but not set here: their number comes
from the printer profile (one for a shared nozzle); Klipper and Bambu confirm it.

**Parameters**

- `data` (Object): /printersetup payload.
- `t` (Function): gettext.

**Returns (Object|null):** title, text, source and whether the printer disagrees.

**`profileRows(data, t)`**

The rows the printer profile decides: tool heads and heated bed.

**`isSwitchedOn(counter, disabled, enabled)`**

Check whether a counter is on, given the user's switches and its default.

**Parameters**

- `counter` (Object): Counter.
- `disabled` (Array&lt;string&gt;): Keys switched off.
- `enabled` (Array&lt;string&gt;): Keys switched on.

**Returns (boolean):** True if the counter counts.

**`sourceLabels(t)`**

Return the translated labels of the counter sources.

**Parameters**

- `t` (Function): Translation function.

**Returns (Object):** Labels by source.

**`filterSourceText(filter, t, counterLabel)`**

What an air filter runs on, as told under its counter.

**Parameters**

- `filter` (Object): Air filter (source, ref).
- `t` (function(string): string): gettext.
- `counterLabel` (function(string): string): Names a counter key.

**Returns (string):** Text.

**`counterRow(counter, state, options)`**

Build the table row of a counter: state, notes and switch.

**Parameters**

- `counter` (Object): Counter.
- `state` (Object): Disabled and enabled counter keys.
- `options` (Object): Translation and label options.

**Returns (Object):** Row.

**`partRows(data, state, options)`**

One row per part: the counted ones from the server (the fans last), then the
parts the properties add.

**Parameters**

- `data` (Object): /printersetup payload.
- `state` (Object): Switched counters and overrides.
- `options` (Object): `t` (gettext) and `counterLabel`.

**Returns (Object[]):** Rows.

**`effective(name)`**

Return the effective value of a property: the override, else the detected one.

**Parameters**

- `name` (string): Property name.

**Returns (Object):** Effective value.

**`sourceOf(name, value)`**

Return the source text of a property's effective value.

**Parameters**

- `name` (string): Property name.
- `value` (Object): Effective value.

**Returns (string):** Source text.

**`detailOf(name, value)`**

Return the detail of a property's effective value, if it was detected.

**Parameters**

- `name` (string): Property name.
- `value` (Object): Effective value.

**Returns (string):** Detail.

**`partRow(part)`**

Build the table row of a setup part.

**Parameters**

- `part` (Object): Setup part.

**Returns (Object):** Row.

**`suggestionRows(data, options)`**

The air filters the printer reports that are not counted yet, each with a name.

**Parameters**

- `data` (Object): /printersetup payload.
- `options` (Object): `t` (gettext) and `counterLabel`.

**Returns (Object[]):** Rows: key, name, text and the suggestion itself.

**`sourceOptions(data, t, current)`**

The sources an air filter can run on with this printer; the current one of an
edited filter stays offered.

**Parameters**

- `data` (Object): /printersetup payload.
- `t` (function(string): string): gettext.
- `current` (string): Source of the filter being edited.

**Returns (Object[]):** Options: value and text.

**`refOptions(data, source, counterLabel, current)`**

The fans or heaters a fan or heater source can name; the current one stays.

**Parameters**

- `data` (Object): /printersetup payload.
- `source` (string): fan or heater.
- `counterLabel` (function(string): string): Names a counter key.
- `current` (string): Ref of the filter being edited.

**Returns (Object[]):** Options: value and text.

**`filterTimeUnit(setting)`**

The unit of the air filter run times for the time unit setting.

**Parameters**

- `setting` (string): Time unit setting ("dhms", "hms", "min", "h", "d").

**Returns (string):** `min`, `h` or `d`.

**`parseAmount(value)`**

Reads a run time as typed; a decimal comma is taken as well.

**Parameters**

- `value` (any): Input.

**Returns (number|null|undefined):** Number, null when empty, undefined when invalid.

**`filterRequest(fields, isNew, t, unit)`**

The request of the air filter editor, or the problems with it.

**Parameters**

- `fields` (Object): name, place, source, ref and, for a new filter, replaceAfter, alreadyRan (in unit) and taskName.
- `isNew` (boolean): Whether the filter is added.
- `t` (function(string): string): gettext.
- `[unit]` (string): Unit of the run times: `min`, `h` (default) or `d`.

**Returns ({body: Object, errors: string[]):** } Request body and problems.

**`warningTexts(data, t)`**

Where the printer reports other parts than the printer profile declares.

**Parameters**

- `data` (Object): /printersetup payload.
- `t` (function(string): string): gettext.

**Returns (string[]):** Warnings.

**`statusView(data, options)`**

The status line: connection, model, printer profile and when it was detected.

**Parameters**

- `data` (Object): /printersetup payload.
- `options` (Object): Date formatter and texts.

**Returns (Object):** Fields of the status line.

**`plateTitle(plate)`**

"#3 Satin".

**`buildPlateView(data, t)`**

The build plate line of the setup: the plates at the bed and what the last
print file asked for.

**Parameters**

- `data` (Object): /printersetup payload.
- `t` (Function): gettext.

**Returns (Object):** installed and last (texts; last is "" before any print).

**`createSettings(ko, options)`**

The knockout side of the tab.

**Parameters**

- `ko` (Object): Knockout.
- `options` (Object): settings() gives the plugin's settings (observables) or null; fetch() and detect() return promises of the /printersetup payload, as do createFilter(body), updateFilter(id, body) and deleteFilter(id); also counterLabel(key), confirm(message, onProceed), formatDate(timestamp) and gettext.

**Returns (Object):** Observables and actions bound by the settings tab.

**`setting(name)`**

Return a plugin setting observable.

**Parameters**

- `name` (string): Setting name.

**Returns (?Function):** The observable, or null.

**`writeOverride(name, value)`**

Store a setup override in the settings.

**Parameters**

- `name` (string): Property name.
- `value` (any): Override value.

**`setCounter(key, on, defaultOn)`**

A counter on by default is kept in disabledCounters while off, one off by
default in enabledCounters while on.

**Parameters**

- `key` (string): Counter key.
- `on` (boolean): Switched on.
- `defaultOn` (boolean): Whether the counter is on by default.

**`openEditor(values)`**

Fill the air filter editor and open it.

**Parameters**

- `values` (Object): Filter values; without id for a new filter.

**`addFilter(row)`**

Opens the editor for a new filter, filled from a suggestion if given.

**Parameters**

- `row` (Object): Suggestion row, or anything else for an empty filter.

**`editFilter(counter)`**

Opens the editor for a filter of the parts table.

**Parameters**

- `counter` (Object): Counter row with its filter.

**`cancelFilter()`**

Close the air filter editor without saving.

**`requestFailed(jqXHR, fallback)`**

Return the error messages of a failed request.

**Parameters**

- `jqXHR` (Object): Failed request.
- `fallback` (string): Message used when the response has none.

**Returns (Array&lt;string&gt;):** Error messages.

**`saveFilter()`**

Stores the filter of the editor; a new one also adds its replacement task.

**`deleteFilter(counter)`**

Asks, then deletes a filter with its run time.

**Parameters**

- `counter` (Object): Counter row with its filter.

**`proceed()`**

Delete the filter after confirmation and apply the response.

**`load(request)`**

Run a setup request and show its result.

**Parameters**

- `request` (?Function): Function returning the request promise.

**`refresh()`**

Loads the printer setup from the server.

**`detect()`**

Reads the connected printer again.

</details>

### `octoprint_MaintenanceManagerProPlus/static/js/MaintenanceManagerProPlus.js`

View model for MaintenanceManagerProPlus: navbar menu, tab with the counters, the
schedule and the maintenance tasks, the alerts and the optional popup; plus the
settings view model that binds the printer setup and MQTT tabs.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `MaintenanceManagerProPlusViewModel(parameters)`

Navbar menu, Maintenance tab, dialogs, alerts and popup.

**Parameters**

- `parameters` (Array): settingsViewModel, loginStateViewModel, printerStateViewModel and filesViewModel.

<details>
<summary>Members (115)</summary>

**`_pluginSettings()`**

Return this plugin's settings view model.

**Returns (?Object):** Plugin settings, or null before they are loaded.

**`_setting(name, fallback)`**

Return a plugin setting value.

**Parameters**

- `name` (string): Setting name.
- `fallback` (any): Value used when the setting is missing or empty.

**Returns (any):** The value.

**`_locale()`**

Return OctoPrint's UI locale, if set.

**Returns (string|undefined):** Locale tag.

**`units()`**

Return the unit preferences from the settings.

**Returns (Object):** Units by measure.

**`resetTrip(column)`**

Asks, then starts a trip from zero (permission Manage maintenance).

**Parameters**

- `column` (Object): Trip column of the counter table.

**`toggleFilter(row)`**

Switches an air filter run by hand (permission Manage maintenance).

**Parameters**

- `row` (Object): Counter row of the filter.

**`filterSwitchTitle(row)`**

Return the tooltip of an air filter's switch.

**Parameters**

- `row` (Object): Counter row of the filter.

**Returns (string):** Tooltip.

**`_applyDatabase(database)`**

Take the database status from a server response or push.

**Parameters**

- `[database]` (Object): Database status; ignored when undefined.

**`_showCopyResult(result)`**

Show the result of a database copy once per copy.

**Parameters**

- `result` (?Object): Copy result with its time.

**`_applyMaintenanceMode(mode)`**

Take a maintenance mode state from the server.

**Parameters**

- `mode` (?Object): Mode with \`active\`, since and user.

**`setMaintenanceMode(on, unload)`**

Switches the maintenance mode (permission Manage maintenance).

**Parameters**

- `on` (boolean): Block loading files and print starts.
- `[unload]` (boolean): Take a loaded file out first.

**Returns (Promise):** Request, resolved once the new state is applied.

**`_jobLoadedText(job)`**

Why a job keeps the maintenance mode off; escaped.

**`_showJobLoadedDialog(job, unloadTried)`**

Explain that the maintenance mode stays off while a job is loaded.

**Parameters**

- `job` (Object): The loaded job.
- `unloadTried` (boolean): Whether unloading the job was already tried.

**`toggleMaintenanceMode()`**

Switch the maintenance mode on or off, if the user may manage it.

**`_guardPrintButtons(printerState, files)`**

Greys out OctoPrint's load and print buttons while the maintenance mode is on.
Wrapped before binding, so the buttons bind the wrappers; another plugin's
onBeforePrintStart dialog could otherwise come first and hide ours.

**Parameters**

- `printerState` (Object): OctoPrint's printerStateViewModel.
- `files` (Object): OctoPrint's filesViewModel.

**`_taskFound(row)`**

Check a task row against the search text.

**Parameters**

- `row` (Object): Task row.

**Returns (boolean):** True if the row matches.

**`_loadHistoryPageSize()`**

Return the history page size stored in the browser, or the default.

**Returns (number):** Page size.

**`_storeHistoryPageSize(size)`**

Store the history page size in the browser.

**Parameters**

- `size` (number): Page size.

**`_refForName(name)`**

Return the part reference last used for a part name.

**Parameters**

- `name` (string): Part name.

**Returns (string):** Reference, or an empty string.

**`formatSince(timestamp)`**

Date and time of a Unix timestamp, `-` without one.

**Parameters**

- `timestamp` (?number): Unix timestamp.

**Returns (string):** Text.

**`_applyTasks(data)`**

Take tasks and available counters from a server response.

**Parameters**

- `data` (Object): Response with the tasks.

**`loadTasks()`**

Loads the tasks and shows alerts this browser has not seen yet.

**`loadHistory()`**

Loads the shown history page and the latest entries for the suggestions.

**`_historySpan()`**

The day span of the date filter as Unix timestamps (local midnight), the
end day included; null where a date is missing.

**Returns ({from: ?number, to: ?number):** } Span.

**`day(text, next)`**

Return local midnight of a date input value as Unix timestamp.

**Parameters**

- `text` (string): Date as YYYY-MM-DD.
- `next` (boolean): Use the following day.

**Returns (?number):** Timestamp, or null for no valid date.

**`_historyFilter()`**

The filter of the history as the server takes it.

**`loadHistoryPage()`**

Loads the history page at historyOffset with the current filter.

**`_historyFilterChanged()`**

Go back to the first history page and reload it.

**`historyPrevious()`**

Show the previous history page.

**`historyNext()`**

Show the next history page.

**`resetHistoryFilter()`**

Clear the history filter.

**`_historyFilterText()`**

What the history export is filtered by, for the file's subtitle.

**`exportHistory(fileFormat)`**

Downloads the filtered history (all pages) as a CSV, XLSX or PDF file.

**Parameters**

- `fileFormat` (string): "csv", "xlsx" or "pdf".

**`_errorMessages(jqXHR)`**

Return the error messages of a failed request.

**Parameters**

- `jqXHR` (Object): Failed request.

**Returns (Array&lt;string&gt;):** Error messages.

**`_dateError(dialog)`**

Names the first shown date field of a dialog without a usable day, or "".

**`guideLinks(ids)`**

The guide links of a task, a part or an alert entry's task.

**`_guideTitles(ids)`**

The titles of the guides a task or part shows, for the search.

**`_guideLinksHtml(taskId)`**

Return the HTML links to the guides of a task.

**Parameters**

- `taskId` (number): Task id.

**Returns (string):** HTML.

**`partRow(part)`**

One row of a part list; every row has every bound field.

**Parameters**

- `[part]` (Object): Part with `name`, `quantity` and `ref`.

**Returns (Object):** Row with observables.

**`partValues(rows)`**

The plain values of part rows, as format.cleanParts takes them.

**`numberOrNull(value)`**

Parse an entered number; a comma counts as decimal point.

**Parameters**

- `value` (any): Entered value.

**Returns (?number|string):** Number, null if empty, else the text as typed.

**`showTaskDialog(task)`**

Opens the task dialog, empty for a new task.

**Parameters**

- `[task]` (Object): Task to edit.

**`addTaskPart()`**

Adds an empty part row to the task dialog.

**`removeTaskPart(row)`**

Removes a part row from the task dialog.

**Parameters**

- `row` (Object): Part row.

**`editTask(row)`**

Opens the task dialog for a row of the task list.

**Parameters**

- `row` (Object): Task row.

**`saveTask()`**

Validates the task dialog and creates or updates the task.

**`repeatTask(row)`**

A completed one-time task (a history row) comes back and counts from now.

**Parameters**

- `row` (Object): History row.

**`deleteTask(row)`**

Asks, then deletes a task; its history stays.

**Parameters**

- `row` (Object): Task row.

**`_notifyError(jqXHR, title)`**

Show a notification with the errors of a failed request.

**Parameters**

- `jqXHR` (Object): Failed request.
- `[title]` (string): Notification title.

**`showDoneDialog(row)`**

Opens the done dialog with today's date.

**Parameters**

- `row` (Object): Task row or task with `id`, `name`, `recurring` and `parts`.

**`addDonePart()`**

Adds an empty part row to the done dialog.

**`removeDonePart(row)`**

Removes a part row the user added to the done dialog.

**Parameters**

- `row` (Object): Part row.

**`saveDone()`**

Marks the task of the done dialog as done.

**`_dateText(timestamp)`**

Format a timestamp with the configured date format.

**Parameters**

- `timestamp` (?number): Unix timestamp.

**Returns (string):** Date, or "-".

**`_relativeDay(timestamp)`**

Return a timestamp as today, tomorrow, yesterday or a date.

**Parameters**

- `timestamp` (number): Unix timestamp.

**Returns (string):** Day text.

**`_dueText(task)`**

Return when a task falls due, as text.

**Parameters**

- `task` (Object): Task with its state and forecast.

**Returns (string):** Due text.

**`_scheduleChip(entry)`**

Build a chip of the schedule calendar.

**Parameters**

- `entry` (Object): Schedule entry: a done log entry or an open task.

**Returns (Object):** Chip data.

**`_scheduleShown()`**

Check whether the schedule tab is visible.

**Returns (boolean):** True if shown.

**`loadSchedule()`**

Loads the done entries and open tasks of the shown month.

**`self.schedule.move(months)`**

Move the schedule by a number of months.

**Parameters**

- `months` (number): Months to move; negative goes back.

**`self.schedule.previous()`**

Show the previous month.

**`self.schedule.next()`**

Show the next month.

**`self.schedule.goToday()`**

Show the current month.

**`_reloadScheduleIfShown()`**

Reload the schedule if it is visible.

**`_formatOptions()`**

Return the options for formatting counter values.

**Returns (Object):** Labels, locale and units.

**`_taskDetail(task)`**

Build the detail of an open task for the schedule dialog.

**Parameters**

- `task` (Object): Task.

**Returns (Object):** Detail data.

**`_doneDetail(entry)`**

Build the detail of a done log entry for the schedule dialog.

**Parameters**

- `entry` (Object): Log entry.

**Returns (Object):** Detail data.

**`showScheduleDetail(chip)`**

Opens the details of a schedule entry.

**Parameters**

- `chip` (Object): Schedule entry as bound in the calendar.

**`_afterScheduleDialog(action)`**

Close the schedule dialog, then run an action.

**Parameters**

- `action` (Function): Runs once the dialog is hidden.

**`scheduleDone()`**

Opens the done dialog for the task shown in the schedule details.

**`scheduleEdit()`**

Opens the task dialog for the task shown in the schedule details.

**`loadCounters()`**

Loads the counters, trips, active counters and fans.

**`openTab()`**

Shows the Maintenance tab.

**`openTasks()`**

Shows the whole task list of the Maintenance tab.

**`openParts()`**

Shows the parts of the Maintenance tab, without a search.

**`loadBuildPlate()`**

Load the build plate state from the server.

**`_closePlateNotice()`**

Close the build plate notification, if open.

**`_plateTitle(plate)`**

Return the display title of a build plate.

**Parameters**

- `plate` (?Object): Plate.

**Returns (string):** Title.

**`_plateMismatchHtml(mismatch)`**

Return the HTML of a build plate mismatch warning.

**Parameters**

- `mismatch` (Object): What the print asks for.

**Returns (string):** HTML.

**`_applyBuildPlate(plate)`**

Take the build plate state and show or close the mismatch warning.

**Parameters**

- `plate` (?Object): Build plate state.

**`_showPlateSwap(swap)`**

Show which build plates were swapped.

**Parameters**

- `swap` (Object): Plates taken out and put in.

**`_historyShown()`**

Check whether the history tab is visible.

**Returns (boolean):** True if shown.

**`showPopup()`**

Shows the counter popup in the lower right corner.

**`hidePopup()`**

Removes the counter popup.

**`applyPopupSetting()`**

Shows or hides the popup as the setting and the login say.

**`_alertsOn()`**

Check whether due task alerts are on for the logged-in user.

**Returns (boolean):** True if alerts are shown.

**`_loadAlertsSeen()`**

Return the alerts already seen, as stored in the browser.

**Returns (Object):** Seen alerts.

**`_storeAlertsSeen(value)`**

Store the alerts already seen in the browser.

**Parameters**

- `value` (Object): Seen alerts.

**`_alertListHtml(summary)`**

Return the HTML list of the alert entries.

**Parameters**

- `summary` (Object): Alert entries.

**Returns (string):** HTML.

**`item(entry, css, icon, text)`**

Return one alert list item.

**Parameters**

- `entry` (Object): Alert entry.
- `css` (string): CSS class.
- `icon` (string): Icon class.
- `text` (string): Item text.

**Returns (string):** HTML.

**`_noticeButtons()`**

Return the buttons of the alert notification.

**Returns (Object):** PNotify confirm options.

**`_renderAlertNotice()`**

Show, update or close the alert notification for the current entries.

**`_alertNoticeClosed(markSeen)`**

Clean up after the alert notification closed.

**Parameters**

- `markSeen` (boolean): Mark the shown alerts as seen.

**`_closeAlertNotice(markSeen)`**

Close the alert notification.

**Parameters**

- `markSeen` (boolean): Mark the shown alerts as seen.

**`_showAlerts(entries)`**

Add alert entries and show the notification, if alerts are on.

**Parameters**

- `entries` (Array&lt;Object&gt;): New alert entries.

**`_catchUpAlerts()`**

Show the alerts of due tasks not seen yet, if alerts are on.

**`_dueListHtml(tasks)`**

Return the HTML list of due tasks.

**Parameters**

- `tasks` (Array&lt;Object&gt;): Due tasks.

**Returns (string):** HTML.

**`onBeforePrintStart(callback)`**

Called by OctoPrint before a print starts from its UI; false holds the start
back until a dialog calls callback. The maintenance mode blocks the start,
due tasks ask first.

**Parameters**

- `callback` (function()): Starts the print.

**Returns ((boolean|undefined)):** false while a dialog holds the start.

**`onBeforeFileLoad()`**

Called by OctoPrint before it loads a file from its UI, also to print it;
false holds it. Turning the mode off does not go on loading, so the checks
before a print start are not skipped.

**Returns ((boolean|undefined)):** false while the maintenance mode is on.

**`_showMaintenanceStartDialog(callback)`**

Ask before starting a print while the maintenance mode is on.

**Parameters**

- `callback` (Function): Starts the print when confirmed.

**`_askAboutDueTasks(callback)`**

Ask before starting a print while maintenance tasks are due.

**Parameters**

- `callback` (Function): Starts the print when confirmed.

**Returns (boolean|undefined):** False to hold the print start, else undefined.

**`_showPrintStartWarning(warning)`**

Show the due tasks the server reported at a print start.

**Parameters**

- `warning` (Object): Warning data.

**`onBeforeBinding()`**

Follows the popup and week start settings once they are loaded.

property **`noteHtml`**

HTML of a note for the history table.

**`_createNoteEditors()`**

Create the Quill note editors, if Quill is loaded.

**`create(id)`**

Create a note editor in an element.

**Parameters**

- `id` (string): Element id.

**Returns (Object):** Editor.

**`onAfterBinding()`**

Bootstrap modals inside the tab pane would sit in its stacking context;
moved nodes keep their bindings.

**`_loadAll()`**

Load counters, tasks and all other data from the server.

**`onStartupComplete()`**

Loads counters, tasks and history once the UI is up.

**`onUserLoggedIn()`**

Also reloads the manage permission of the new user.

**`onUserLoggedOut()`**

Clears everything user-specific and closes popup and notices.

**`onSettingsSaved()`**

Turning alerts on shows what this browser has not seen yet; the printer setup
may offer other counters to the tasks now.

**`onServerReconnect()`**

After an OctoPrint restart the counters may have moved on.

**`onAfterTabChange()`**

Reloads the history or the schedule when their sub-tab is shown.

**`onDataUpdaterPluginMessage(plugin, data)`**

Applies pushed counters and tasks and shows alerts and print start warnings.

**Parameters**

- `plugin` (string): Plugin identifier.
- `data` (Object): Message payload.

</details>

#### `MaintenanceManagerProPlusSettingsViewModel(parameters)`

The settings dialog: its panes bind settings.plugins.&lt;id&gt;.*, the MQTT tab the adapter.

**Parameters**

- `parameters` (Array): settingsViewModel.

<details>
<summary>Members (6)</summary>

**`blueprint(path)`**

Return the full URL of a plugin blueprint route.

**Parameters**

- `path` (string): Route path.

**Returns (string):** URL.

**`request(jqXHR)`**

A jQuery request as a promise; a failure carries the server's message.

**`downloadDump()`**

Saves the SQL dump of the external database as a file.

**`onDataUpdaterPluginMessage(plugin, data)`**

Handle a plugin message: apply pushed counters, tasks, status and alerts.

**Parameters**

- `plugin` (string): Plugin identifier.
- `data` (Object): Message payload.

**`onBeforeBinding()`**

Binds the plugin's settings once they are loaded.

**`onSettingsShown()`**

Refreshes the MQTT status line, the printer setup and the database state.

</details>
