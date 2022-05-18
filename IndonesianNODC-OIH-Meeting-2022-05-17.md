# Meeting time
* 2022-05-17 @ [14:00 UTC](https://www.timeanddate.com/worldclock/fixedtime.html?year=2022&month=05&day=17&hour=14&min=0&sec=0&msg=OIH+IndonesianNODC+Meeting)
* 60 minutes in length

# Meeting Location

* Jitsi meeting (audio or optional video)
  * connect directly in your browser: https://meet.jit.si/OceanInfoHub
  * or use the "Jitsi Meet" app on Android or iOS
    * room name: OceanInfoHub

# Meeting Agenda

* Agenda1: introductions
* Agenda2: next steps for connecting Ina-NODC GeoNode catalogue with ODIS
  * review status of JSON-LD and sitemap
* Agenda3: actions for next meeting
* Agenda4: schedule next meeting

# Action Items

  | Action Item                                                                                            | Assigned to   |        
  | ------------------------------------------------------------------------------------------------------ |-------------- |


# Log

* Attendance: Marina (BRIN), Taufik (BRIN), Sumargana (BRIN), Yudi (BRIN), Doug (OIH), Jeff (OIH)
* Agenda2: next steps for connecting Ina-NODC GeoNode catalogue with ODIS
  * Jeff:
    * this GeoNode catalogue instance does not automatically generate JSON-LD for its catalogue layers
    * JSON-LD is required to expose the catalogue as a node in ODIS
    * as a workaround, you can locally run this Python script to generate JSON-LD for all of your catalogue layers:
      * Python script: https://github.com/iodepo/odis-arch/blob/schema-dev-jm/code/notebooks/Exploration/ina-nodc-harvest.py
      * JSON-LD files generated from script: https://github.com/iodepo/odis-arch/tree/schema-dev-jm/code/notebooks/Exploration/data-ina-nodc
