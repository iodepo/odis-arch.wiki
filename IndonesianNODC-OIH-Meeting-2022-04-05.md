# Meeting time
* 2022-04-05 @ [02:00 UTC](https://www.timeanddate.com/worldclock/fixedtime.html?year=2022&month=04&day=05&hour=2&min=0&sec=0&msg=OIH+IndonesianNODC+Meeting)
* 30 minutes in length

# Meeting Location

* Jitsi meeting (audio or optional video)
  * connect directly in your browser: https://meet.jit.si/OceanInfoHub
  * or use the "Jitsi Meet" app on Android or iOS
    * room name: OceanInfoHub

# Meeting Agenda

* Agenda1: introductions
* Agenda2: review previous [meeting minutes](IndonesianNODC-OIH-Meeting-2022-03-22)
* Agenda3: next steps for connecting Ina-NODC GeoNode instance with ODIS
* Agenda4: actions for next meeting
* Agenda5: schedule next meeting

# Action Items

  | Action Item                                                                                            | Assigned to   |        
  | ------------------------------------------------------------------------------------------------------ |-------------- |
  | provide working CSW harvest script for GeoNode/CSW endpoint                                            | Jeff          |
  | Verify that required metadata are set for each record/dataset (title, description/abstract, keywords)  | BRIN team     |
  | examine which sitemap must contain the JSON-LD files                                                   | Jeff          |

# Log

* Attendance: Marina (BRIN), Robby (BRIN), Sumargana (BRIN), Augustan (BRIN), Yudi (BRIN), Swas (BRIN), Doug (BRIN), Jeff (BRIN)
* Agenda3: next steps for connecting Ina-NODC GeoNode instance with ODIS:
  * Jeff explained the ODIS-Architecture process where the ODIS graph looks for JSON-LD links exposed through Ina-NODC's sitemap file
    and that the JSON-LD files or one master RDF document for the catalogue, can be used from the sitemap
  * Robby asked if each GeoNode layer page must be edited to include a script tag for the JSON-LD file
  * Jeff explained that a workaround exists, where we can harvest the records through the OGC:CSW endpoint, and then the BRIN team can add   the urls to each JSON-LD file in the sitemap
  * Robby asked if the sitemap must be edited for each domain and subdomain ( https://nodc.id & https://geonode.nodc.id/ )
  * Jeff to research that and report back to group
  * Jeff to provide working script to harvest the GeoNode endpoint & generate the JSON-LD files, and report to group
* Agenda5: schedule next meeting
  * 18 April @9am Jakarta
