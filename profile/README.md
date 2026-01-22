## Open Data Basel-Stadt

Architecture, processes, methods and code used to process Open Government Data (OGD) for Canton Basel-Stadt, Switzerland.

Open Government Data (OGD) is managed by the [DCC Data Competence Center](https://www.bs.ch/daten/databs/dcc). Explore their work on [GitHub (DCC-BS)](https://github.com/DCC-BS).

The DCC is part of the [Statistisches Amt Basel-Stadt](https://statistik.bs.ch), whose work you can also find on [GitHub (StataBS)](https://github.com/StataBS).

## Architecture Overview

### Infrastructure Components

The Open Data infrastructure of Basel-Stadt consists of the following platforms:

- **Data Processing Server** (internal)
- **Web Server** https://data-bs.ch
- **Data Platform** https://data.bs.ch
- **DMZ server**
- **Data Platform for Big Data** https://datatools.bs.ch hosten on the DMZ Server

### ETL Process Flow

Usually, data is published from data-producing governmental entities on internal network drives to [Open Data Basel-Stadt](https://data.bs.ch). From there, jobs running on the data processing server read and _extract_, _transform_ and then _load_ ([ETL](https://en.wikipedia.org/wiki/Extract,_transform,_load)) the resulting dataset to the web server via (S)FTP. These datasets are then retrieved and published by the data platform so that they can be consumed by the public.

## Technical Implementation

### System Components

#### 1. Data Processing Server (internal)

- Linux mount points below the folder `/mnt` serve the data received from other government entities
- Runs [Docker](https://en.wikipedia.org/wiki/Docker_(software)) daemon which hosts docker containers that each contain their own isolated data transformation job
- ETL jobs programmed in [Python](https://en.wikipedia.org/wiki/Python_(programming_language)). Source code of these jobs are in subfolders of the present repository, see e.g. [aue-umweltlabor](https://github.com/opendatabs/data-processing/tree/main/aue_umweltlabor)
- ETL jobs containerized in Docker images, so that each job has its own containerized environment to run in. The environment is configured using the Dockerfile, see e.g. [here](https://github.com/opendatabs/data-processing/blob/main/aue_umweltlabor/Dockerfile)
- [AirFlow](https://en.wikipedia.org/wiki/Apache_Airflow) workflow scheduler runs as a docker container
- Every ETL job to run has its own Apache Airflow [Directed Acyclical Graph (DAG)](https://en.wikipedia.org/wiki/Directed_acyclic_graph) file. It is written in Python and defines when a containerized ETL job is run, and how to proceed if the job fails. DAG files are stored in the [AirFlow repo](https://github.com/opendatabs/dags-airflow2), see e.g. [this one](https://github.com/opendatabs/dags-airflow2/blob/main/aue_umweltlabor.py)
- Deployment of source code is done via git: Push from development environment to github, pull from github to live environment in above mentioned folders

#### 2. Web Server https://data-bs.ch

- Linux server that is primarily used to host data ready to be published onto the data portal
- Hosts the [RUES Viz for real-time Rhein data](https://rues.data-bs.ch/onlinedaten/onlinedaten.html), see the [source code](https://github.com/opendatabs/data-bs.ch/tree/master/public_html/rues/onlinedaten)
- Hosts the [Dashboard Verkehrszählungen](https://data-bs.ch/mobilitaet/verkehrszaehl_dashboard/), which has its own [repository](https://github.com/opendatabs/verkehrszaehl_dashboard)
- All data on this server is public, including data that is being processed on this server before publication

#### 3. Data Platform https://data.bs.ch

- The data platform is a cloud service that is not hosted on the BS network, but by [Huwise](https://huwise.com)
- It presents data to the public in diverse formats (table, file export, Viz, API)
- Simple processing steps can be applied also here
- All data on this server is public, including data that is being processed on this server before publication
- Data is retrieved from the web server via FTP or HTTPS. Exceptions include:
  - Real-time data being pushed into the data platform via [Huwise Real Time API](https://userguide.huwise.com/en/articles/2045122), e.g. [Occupation status of parking lots](https://data.bs.ch/explore/dataset/100088)

#### 4. DMZ Server

- The DMZ ("Demilitarized Zone") server is a special part of the network that stands between the internal government network and the public internet. Its purpose is to securely connect and transfer data between internal systems and those accessible from outside.
- In Open Data Basel-Stadt, this server acts as a protected gateway, allowing safe movement of data to and from public web services.
- For example, the DMZ server hosts applications such as the [“Veranstaltungen im Raum St. Jakob” query tool](https://st-jakob-events.bs.ch/). The source code for this tool can be found [here](https://github.com/StataBS/st-jakob-events_abfragetool).
- The DMZ server also runs services like [Datasette](https://datasette.io/), which is used to make larger datasets (Big Data) easily explorable.

#### 5. Datasette

- [Datasette](https://datasette.io/) is an open-source tool for exploring and publishing data.
- In our setup, Datasette runs on the DMZ server at [https://datatools.bs.ch](https://datatools.bs.ch).
- The steps to set up Datasette are documented [here](https://github.com/opendatabs/datasette-bs).
- For any large dataset, the latest data is hosted both on Huwise and as a SQLite database file (created in the respective ETL job). Using Airflow, we automatically synchronize these database files from the Data Processing Server to the DMZ Server so Datasette can serve them.
- For example, you can compare the [Police Speed Measure Monitoring dataset on Huwise](https://data.bs.ch/explore/dataset/100097/) with the same dataset visualized in Datasette at [https://datatools.bs.ch/Geschwindigkeitsmonitoring](https://datatools.bs.ch/Geschwindigkeitsmonitoring).

### Data Harvesting Mechanisms

#### Into the Data Platform

##### Single Datasets

Single datasets are sourced via these mechanisms:

- **Direct HTTPS source**, e.g. [Parking Spots](https://data.bs.ch/explore/dataset/100329)
- **Huwise Real Time API**, e.g. [Current occupancy of public car parks in Basel](https://data.bs.ch/explore/dataset/100088)
- **FTP(S) sourcing of a directory**, e.g. [Smart Climate Schallpegelmessungen](https://data.bs.ch/explore/dataset/100087)

> About using an FTP(S) directory instead of a file as the source for a dataset: "Using a directory is often the preferred solution to automate incremental updates between a customer's information system and the platform. All the files in the directory need to have the same format and schema (e.g. CSV files with the same column titles). In case of automation, whenever the dataset is published, new and updated files are fetched from the remote location and processed and thanks to Huwise's native deduplication strategy". For more technical information how these mechanisms work see the [Huwise documentation](https://userguide.huwise.com/en/articles/2248706).

##### Dataset Catalogs

Catalogs of datasets are harvested via the [FTP with meta CSV harvester](https://userguide.huwise.com/en/articles/2022722). Currently these include:

1. **OGD datasets by Statistisches Amt Basel-Stadt**
   - Metadata of datasets to be harvested by the data portal are saved onto the web server in folder `/public_html/opendatasoft/harvesters/stata/ftp-csv/` by the (closed source) publishing process run by members of the Statistisches Amt

2. **Open Datasets by Grundbuch- und Vermessungsamt Basel-Stadt**
   - Data and metadata of datasets to be harvested by the data platform are daily created by the data processing job [gva_geodatenshop](https://github.com/opendatabs/data-processing/blob/main/gva_geodatenshop/etl.py) and uploaded to the web server into folder `/public_html/opendatasoft/harvesters/GVA/`. The geodata here is harvested by a shared folder
   - Data and metadata of datasets to be harvested by the data platform are daily created by the data processing job [fgi_geodatenshop](https://github.com/opendatabs/data-processing/blob/main/fgi_geodatenshop/etl.py) and uploaded to the web server into folder `/public_html/opendatasoft/harvesters/FGI/`. The geodata here is harvested via [WFS](https://www.bs.ch/bvd/grundbuch-und-vermessungsamt/geo/geodaten/geodienste#wfsbs)

#### Out of the Data Platform

The data platform can be harvested by other data platforms e.g. via the [DCAT-AP for Switzerland API](https://www.ech.ch/de/standards/39919) by using an URL in the form of [https://data.bs.ch/api/v2/catalog/exports/dcat_ap_ch](https://data.bs.ch/api/v2/catalog/exports/dcat_ap_ch) (see [here](https://help.opendatasoft.com/apis/ods-search-v2/#exporting-datasets) for further technical information).

To our knowledge, the only direct current consumer/harvester of our data platform metadata is https://opendata.swiss, which in turn is being harvested by the [European Data Portal](https://www.europeandataportal.eu/), and possibly others.

##### Example: Dataset Distribution Across Portals

As an example, see how this dataset is presented by different data portals:

- In the data portal Basel-Stadt (original): https://data.bs.ch/explore/dataset/100042
- In opendata.swiss (harvested from the above): https://opendata.swiss/de/dataset/statistische-raumeinheiten-wohnviertel
- In the European Data portal (harvested from the above): https://www.europeandataportal.eu/data/datasets/100042-statistisches-amt-kanton-basel-stadt
