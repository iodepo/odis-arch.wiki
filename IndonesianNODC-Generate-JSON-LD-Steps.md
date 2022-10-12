## Background

The following steps should be executed by the INA-NODC (BRIN) team.  GeoNode currently does not generate JSON-LD for the catalogue layers, so these steps generate JSON-LD for each record the catalogue (https://geonode.nodc.id).

## Requirements

- Python 3.x
  - install [Python](https://www.python.org/downloads/) (3.9.12 is recommended)
- pip
  - [install pip](https://pip.pypa.io/en/stable/installation/#get-pip-py)
- install necessary Python modules
  - `python -m pip install json, pyld, owslib, ssl, pandas, kglab, logging`

## Step 1: Generate the JSON-LD for each layer

- use Python script named [ina-nodc-harvest.py](https://github.com/iodepo/odis-arch/blob/schema-dev-jm/code/notebooks/Exploration/ina-nodc-harvest.py) (make sure to use the one in the `schema-dev-jm` branch)
  - git clone https://github.com/iodepo/odis-arch.git odis-arch-git
  - cd odis-arch-git
  - git checkout **schema-dev-jm**
  - cd code/notebooks/Exploration
- make sure you create a new folder named `data-ina-nodc` in the same directory as where you have the script
- change the path for `ID_URL_BASE` (line #32 in script) to "https://geonode.nodc.id"
- execute the script: `python ina-nodc-harvest.py`
- when complete, you should see a message such as:
  ```
    ************************
    Parsed 48 records
      33 exported to JSON-LD
      15 were invalid records
    ************************
  ```
- verify that the folder `data-ina-nodc` contains several `.json` files

## Step 2: Validate the generated JSON-LD

- use the [schema.org validator](https://validator.schema.org/) and paste the contents of one of the generated `.json` files into the validator (click on 'Code Snippet` and paste there)

## Step 3: Generate a sitemap.xml file that points to each JSON-LD file

- possibly place the data folder (containing the `.json` files) at the root of https://geonode.nodc.id
- make sure that your sitemap (https://geonode.nodc.id/sitemap.xml) points to each of those `.json` files
  - see Google's sitemap [guidelines](https://developers.google.com/search/docs/advanced/sitemaps/build-sitemap)
  - optionally use the `generate-sitemap.php` [script](https://github.com/iodepo/odis-arch/blob/schema-dev-jm/code/notebooks/Exploration/generate_sitemap.php)

## Step 4: Make sure that the INA-NODC catalogue is in ODISCat
- https://catalogue.odis.org
- if there is no entry yet, login and click "Add"
- in the `Basic Description` section, paste the url to your sitemap in the field named `Startpoint URL for ODIS-Arch`, and for `Type of the ODIS-Arch URL` select `Sitemap`