# CAN/LIN Raw Bus Capture Measurement Plugin for Instrument Studio in LabVIEW

This Measurement Plugin SDK-based plugin provides CAN/LIN raw bus capture, sorting, filtering, database-based signal monitoring and continuous file logging.

## Contents

1. The service logic main file is the **CAN-LIN Raw Bus Capture\Measurement Logic.vi**.
2. The UI part is implemented in the  **CAN-LIN Raw Bus Capture UI\Measurement UI.vi** file.

The UI uses the **Tables and Filtering** library for sorting and filtering, and an OOB (Out-of-Band) gRPC client loop to receive measurement data from the service.

## Prerequisites

- **LabVIEW 2025 Q3**
- **Measurement Plugin SDK 3.5.0.2**
- **Instrument Studio 2025 Q4**.
- **NI PXIe-8510** with NI-XNET-CAN and/or NI-XNET-LIN transceiver

## How to run this plugin

Open the `CAN-LIN Raw Bus Capture.lvproj` project in **LabVIEW 2025**.
![image](<img/00.png>)

Build the **CAN-LIN Raw Bus Capture UI**.

![image](<img/01.png>)

Open **Run Service.vi** from the **CAN-LIN Raw Bus Capture** class

![image](<img/02.png>)
![image](<img/03.png>)

Run the VI

![image](<img/04.png>)

Open **Instrument Studio 2025** and create **Manual Layout**

![image](<img/05.png>)

Select **CAN-LIN Raw Bus Capture** as a large Panel

![image](<img/06.png>)

The plugin can capture raw CAN, CAN FD and LIN bus traffic. A CAN database is optional: raw bus data is available regardless of database configuration. Loading a database and selecting signals enables the separate Signal table. Raw traffic can also be streamed continuously to a CSV or TDMS file.

![Plugin overview, version 0.3.0](img/plugin_overview.png)

The panel consists of four main areas:

- **Configuration:** bus type, interface, communication settings and optional CAN database.
- **Control:** sorting, filtering, logging settings, database information, pause and clear trace.
- **Trace window / Signal table:** raw bus frames in the bus.
- **Status:** communication state and bus error information.

## How to configure the plugin

Select the **CAN** or **LIN** tab in the Configuration area.

### CAN configuration

![CAN configuration](img/can_configuration.png)

1. Select the CAN interface.
2. Select the **Run Mode**: Normal or Subordinate (interface operates under the control of a master device).
3. Select the **IO Mode**: CAN, CAN FD or CAN FD + BRS.
4. Set the **Baudrate** in bits per second (e.g., `500000` for 500 kbit/s).
5. For CAN FD, select the **FD ISO Mode**: ISO, Non ISO or Legacy ISO.
6. For CAN FD, set the **FD Baudrate** in bits per second (e.g., `2000000` for 2 Mbit/s).
7. Enable **Termination ON/OFF** if termination is required for the bus.
8. Optionally, select a **CAN database file** as described below.

### LIN configuration

![LIN configuration](img/10.png)

1. Select the LIN (Local Interconnect Network) interface.
2. Enable termination if required for the bus.

The plugin connects to the LIN bus as a slave node. The LIN baud rate is fixed by the implementation.

### Load a CAN database

A database is only required when decoded signals are needed. Raw CAN frames remain available without one.

1. Use the browse button (`...`) next to **CAN database file** to select a database, such as a DBC file or a FIBEX XML file.
2. If the database contains multiple clusters, select the desired cluster in the **Select one cluster from the database** dialog and click **OK**.
3. If the database contains only one cluster (as with a typical DBC file), the Add / Remove Signals dialog opens directly without the cluster selection step.

![Cluster selection in a multi-cluster CAN database](img/cluster_selection.png)

A cluster represents a bus network within the database. Select the one matching the CAN traffic to be decoded.

### Select signals to monitor

The **Add / Remove Signals** dialog defines which decoded signals appear in the Signal table. It supports a maximum of **200 selected signals**.

![Add / Remove Signals dialog](img/signal_dialog.png)

- **Signals from Database (left):** available signals in the selected database cluster, identified by frame and signal name.
- **Names to Search / Name Contains:** narrow the list using the search controls; use **Clear Results** to reset the search.
- **Signals in View (right):** signals selected for monitoring.
- **No of signals:** number of signals currently selected.

To add signals:

1. Highlight the desired rows in **Signals from Database** on the left. Multiple rows can be selected.
2. Click **Add >>** to transfer the highlighted signals to **Signals in View**.

![Highlight the available signals on the left and click Add](img/signal_highlight.png)

3. Review the selected signals on the right. To remove signals, highlight them on the right and click **<< Remove**. Use **Up** and **Down** to adjust their order.
4. Click **OK** to confirm the selection, or **Cancel** to leave the dialog without confirming.

![Example of 16 signals added to Signals in View](img/signal_added.png)

After confirming, the **Database file valid?** indicator and the **Database Information** area provide feedback on the database and selection. **Frames in database** reports the number of frames in the selected database context; **Signals selected** reports the number selected for monitoring, not the total number available in the database.

![Database information after loading a CAN database](img/database_loaded.png)

The 200-signal limit applies to decoded signal monitoring, not to the raw bus capture or raw file logging.

## How to deploy the plugin (local only)

Build the **CAN-LIN Raw Bus Capture** and the **CAN-LIN Raw Bus Capture UI**

![image](<img/20.png>)

Copy the `src\labview\builds\CAN-LIN Raw Bus Capture\CAN-LIN Raw Bus Capture` folder under the `C:\ProgramData\National Instruments\Plug-Ins\Measurements` location.

![image](<img/21.png>)

## How to start and use the plugin

Configure the bus and, if required, the database, signal selection and logging settings before starting. Start the plugin with the **RUN** button at the top of the Instrument Studio panel.

![RUN button](img/run_button.png)

The plugin connects to the selected bus and starts listening. The plugin status indicator and Status area provide feedback. The existing service update intervals are 150 ms for CAN and 100 ms for LIN.

### Trace window

The **Trace window** displays raw bus data independently of the database or selected signals. The trace shows the latest 10k datapoints. The new trace view is a flat table rather than a tree with decoded child rows.

![Raw bus capture during acquisition](img/raw_trace.png)

| Column | Description |
| --- | --- |
| Timestamp | Timestamp of the captured frame. |
| ID | Bus frame identifier. |
| Type | Frame type. |
| Dir | Frame direction. |
| DLC | Data length code. |
| Data | Raw payload in hexadecimal notation. |

### Signal table

Switch to the **Signal table** tab to monitor the selected decoded signals. Values are updated from incoming frames matching the database definitions. Units are shown where available. Raw data is still captured even when the Signal table is selected.

![Signal table with decoded signals](img/signal_table.png)

| Column | Description |
| --- | --- |
| ID | Identifier of the associated bus frame. |
| Frame | Frame name from the database. |
| Signal | Signal name from the database. |
| Value | Decoded signal value, including its unit where available. |
| Rate | Update rate displayed in Hz. |

### Control area

![Control area](img/control_area.png)

#### Sorting

The default trace order is by timestamp. Enable **Sort by ID** to change the ordering by identifier.

#### Filter

Use the **Filter** field to restrict displayed rows. Use column names from the relevant view (for example, `ID` or `Type` in the Trace window, and `Signal`, `Value` or `Rate` in the Signal table). Clear the field to restore the unfiltered view.

Filter expressions use sets of three arguments in the format **Field, Operator, Value**, separated by logical operators. Separate keywords with spaces, use quotation marks around strings containing spaces and use the `0x` prefix for hexadecimal values. For values and rates with units, enter only the numeric value.

Examples:

```text
ID == 0xAA
Type == "CAN Data"
Value < 11 OR ID == 0x720
Rate < 99
```

Standalone logical operators, incomplete argument sets and parentheses are not supported. Invalid expressions generate a warning.

#### Pause / Resume

Use **PAUSE** to temporarily suspend display updates while inspecting data. Resume to continue monitoring. Do not rely on the display to recover every frame received while paused; use continuous file logging for recording raw traffic.

#### Clear trace

Use **CLEAR TRACE** to clear the displayed trace. This is a display operation, not a way to delete previously written log files.

#### Auto-scrolling

The Signal table supports auto-scrolling according to the existing UI behavior. Move the scrollbar up to inspect earlier rows, and scroll back to the bottom to restore automatic scrolling.

## Continuous logging to file (TDMS, CSV)

The plugin streams raw bus traffic to disk continuously instead of saving a snapshot of the last 10,000 rows. There is no fixed 10,000-row limit or other application-defined upper row limit for the log file. Available disk space and sustained logging throughput remain practical constraints.

### Configure logging

![Root folder, file format and logging controls](img/logging_configuration.png)

1. Select an existing writable directory using **Root folder for logging** and its browse button (`...`). Select a folder, not an individual output file.
2. Select **TDMS** or **CSV** under **File format**.
3. Enable **Logging to file (OFF/ON)** to record traffic, or leave it disabled to monitor without recording. Configure the option for the acquisition using the logging control.
4. Start the acquisition using the top-level **RUN** button. With logging enabled, recording starts automatically as raw frames are received. There is no separate SAVE button.
5. Stop the acquisition using the Instrument Studio **STOP** button when finished.

The plugin generates the filename automatically inside the selected root folder. The supplied examples use a bus-type prefix, `tracelog`, and a timestamp, followed by `.tdms` or `.csv`. TDMS recordings may also have an accompanying `.tdms_index` file.

![Automatically generated CSV and TDMS files](img/log_files.png)

Logging records raw bus data, not just the selected decoded signals. A CAN database is not required for raw recording, and the 200-signal selection limit does not restrict the number of raw frames written to disk.

### CSV format

CSV is useful for inspecting or processing raw traffic using a text editor, spreadsheet or analysis script. The example below shows timestamp, identifier, frame type, direction, DLC and payload data.

![Example CSV raw bus log](img/csv_example.png)

### TDMS format

TDMS is suitable for NI measurement data workflows and for replay or post-processing of recorded raw bus traffic. When TDMS logging is enabled, the plugin writes the raw captured frames continuously to disk.

To access CAN data from a TDMS recording, use tools or examples that understand the recorded bus format, for example:

- **ADAS Replay/HIL** for replay-based workflows.
- The LabVIEW example **`Replay CAN Frames from TDMS Logfile.vi`**.

This is the recommended path when you want to work with the recorded CAN frames again inside NI tooling.

## Stopping the plugin

Use **STOP** at the top of the panel to end the acquisition. Allow the plugin to complete its normal stop procedure before opening, moving or deleting the recorded files. The display is not a substitute for the log file when reviewing the full acquisition.

## Details for Developers

### Measurement Logic.vi

This VI starts when the users clicks on the RUN button in the Instrument Studio.
It gets the Measurement Configuration.ctl data from the UI and starts with the initialization of the selected XNET interface. For LIN the baud rate is fixed in the implementation.
Initialization / Open Session for CAN is implemented in the "Open and Setup CAN Session" for LIN is in the "Open and Setup LIN Session" subVI.

#### LIN

The VI starts a loop with 100ms rate and it reads messages (frames) and the state from the bus in each cycle and sends back to the UI (propagate) with the "Update Results.vi". It converts the messages to strings with the "Convert LIN frames to Trace log.vi" subVI.

#### CAN

The VI starts a loop with 1ms rate and it reads messages (frames) from the bus and stores them in a buffer.
It sends back (propagate) the collected messages with the bus state 150ms rate by the "Update Results.vi". It converts the messages to strings with the "Convert CAN frames to Trace log.vi" subVI.

### Measurement Results.ctl
It contains the data what the logic sends back periodically to the UI. It contains:

- Message buffer (2D array of strings): the collected messages from the bus since the last "Update Result.vi" call
- Status (string) : actual bus state.
- Connection (boolean): true while the logic runs.
- OOB gRPC port (int): the server port that the UI's OOB client connects to retrieve measurement data.

### Measurement UI.vi
The UI diagram contains three while loops. The state-processing loop handles Initialize, Post UI Update, Exit, and Handle Error. The main UI event loop handles user interactions and trace updates, while the OOB loop receives measurement data from the service. The Initialize case also contains a for-loop that configures the UI.

#### Main UI loop

The main UI loop handles the trace and signal displays, user interaction, sorting and filtering. The following describes the current user-visible behavior; exact event-case names and internal logging implementation should be checked against the current LabVIEW source.

- **Timeout:** processes incoming data and refreshes the raw trace and selected decoded signals.
- **Pause/Resume:** controls display updates.
- **Clear Trace:** clears the trace display.
- **IsRestarting?:** resets the acquisition-related UI state during a restart (existing behavior).
- **Database selection:** loads the selected database, prompts for a cluster if necessary and opens the signal selection dialog. The selection is limited to 200 signals.
- **Logging configuration:** provides the root folder, file format and enable state. Enabled logging streams raw data to an automatically named file during acquisition; the previous SAVE snapshot workflow is obsolete.
- **SortByID / Filter:** apply the selected display ordering and filtering.
- **HELP:** opens `CAN-LIN Raw Bus Capture.pdf` (existing behavior).
- **Exit:** stops the UI event loop.

#### OOB loop
- **Timeout:** retrieves data from the service, converts it, and enqueues it for UI processing.
- **OOB gRPC Port:** connects the client when a valid port is provided; when the port is cleared, disconnects and flushes the queue.
- **Error:** stops the OOB client loop and reports the error.
- **Exit:** stops the OOB client loop.
