# Meeting time
* 2022-04-19 @ [12:00 UTC](https://www.timeanddate.com/worldclock/fixedtime.html?year=2022&month=04&day=19&hour=12&min=0&sec=0&msg=OIH+MASPAWIO+Meeting)
* 60 minutes in length

# Meeting Location

* Jitsi meeting (audio or optional video)
  * connect directly in your browser by clicking here (no installation required) : https://meet.jit.si/OceanInfoHub
  * or use the "Jitsi Meet" app on Android or iOS
    * room name: OceanInfoHub

# Meeting Agenda

* review action items from [last meeting](MASPAWIO-OIH-Meeting-2022-03-17)
* review standalone scripts to generate JSON-LD / review provided CSV
* actions for next meeting
* set next meeting date

# Action Items

  | Action Item                               | Assigned to   |        
  | ----------------------------------------- |-------------- |
  | Investigate how to handle private layers  |Jeff           |
  | Test the Python process locally           |CORDIO team    |

# Log

* Attendance: James (CORDIO), Abigail (CORDIO), Pier Luigi (OIH), Jeff (OIH)
* reviewed list of catalogue layers provided by James/Abigail in [CSV format](https://github.com/iodepo/odis-arch/blob/schema-dev-jm/code/notebooks/Exploration/data/MASPAWIO_Layers_OIH.xlsx)
  * James: it is manually generated
* reviewed the standalone process to generate JSON-LD from all catalogue layers ([Python script](https://github.com/iodepo/odis-arch/blob/schema-dev-jm/code/notebooks/Exploration/maspawio-harvest.py))
  * reviewed the [JSON-LD output](https://github.com/iodepo/odis-arch/tree/schema-dev-jm/code/notebooks/Exploration/data-maspawio)
  * reviewed the generated [sitemap.xml](https://github.com/iodepo/odis-arch/blob/schema-dev-jm/code/notebooks/Exploration/data-maspawio/sitemap.xml)
  * review the process to [submit the sitemap to Google](https://github.com/iodepo/odis-arch/wiki/Generate-sitemap.xml-for-JSON-LD)
  * James: how does the process handle private layers?
    * for example, notice the no 'download data' button for the ["Fishing intensity Kipini" layer](http://maspawio.net/layers/geonode%3Akipini_fishing_intensity)
  * Jeff: unknown at the moment how private layers are handled, must investigate
  * PL: important that ODIS-Arch also handles private layers through a possible new pattern/flag/keyword
* Jeff: request for CORDIO team to try to run the process locally and report errors or feedback/enhancements
* PL: should use GitHub to track action items etc.