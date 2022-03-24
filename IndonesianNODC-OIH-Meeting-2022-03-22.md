# Meeting time
* 2022-03-22 @ [14:00 UTC](https://www.timeanddate.com/worldclock/fixedtime.html?year=2022&month=03&day=22&hour=14&min=0&sec=0&msg=OIH+IndonesianNODC+Meeting)
* 30 minutes in length

# Meeting Location

* Zoom meeting:
  * https://us06web.zoom.us/j/88606444376?pwd=czNtZlB0M2F3ZTBTazJaYlJWcVhiQT09
  * Meeting ID: 886 0644 4376
  * Passcode: 074471
* backup method: Jitsi meeting (audio or optional video)
  * connect directly in your browser: https://meet.jit.si/OceanInfoHub
  * or use the "Jitsi Meet" app on Android or Apple
    * room name: OceanInfoHub

# Meeting Agenda

* Agenda1: introductions
* Agenda2: review notes from initial meeting on 2022-02-09
  * Ocean InfoHub documentation: https://book.oceaninfohub.org/
  * Another resource we have is on the Ocean Teacher Global Academy - walk-throughs of our documentation as well as video resources: https://classroom.oceanteacher.org/course/view.php?id=722
  * GitHub: https://github.com/iodepo/odis-arch
  * please join the Slack `region-indonesia` channel for discussions
* Agenda3: potential steps for connecting Ina-NODC GeoNode instance with ODIS
* Agenda4: actions for next meeting
* Agenda5: schedule next meeting

# Action Items

  | Action Item                                   | Assigned to   |        
  | --------------------------------------------- |-------------- |
  | Provide example JSON-LD <script> tag          |   Jeff        |
  | Review ODIS-Arch examples to-be-provided      |   Robby       |
  | Examine GeoNode service downtime with partner |   Marina      |

# Log

* Attendance: Marina (BRIN), Robby (BRIN), Sumargana (BRIN), Doug (OIH), Jeff (OIH)
* Agenda1: introductions
  * intros from Robby, Doug
* Agenda2: review notes from initial meeting on 2022-02-09
* Agenda3: potential steps for connecting Ina-NODC GeoNode instance with ODIS
  * jeff mentioned that the GeoNode endpoint was currently down (https://geonode.nodc.id/)
  * marina explained that a partner is working on the transfer/connection for GeoNode service
  * doug asked if other page is the same endpoint: https://nodc.id/search?
  * doug outlined 2 options to connect InaNODC catalogue into ODIS network
   * 1. BRIN team could add JSON-LD tag to page (possibly inside `<script>` tag)
   * 2. OIH tech team could parse the existing GeoNode JSON response (but Option1 is preferred way)
  * robby asked if OIH team could share examples of JSON-LD or script tag
  * doug pointed to example where the ODIS-Arch graph is pulling JSON from another partner's GeoNode service
    * https://github.com/iodepo/odis-arch/blob/master/book/tooling/notebooks/Exploration/maspawio.ipynb
  * jeff mentioned the goals of OIH and the 'why'
  * marina reinforced that InaNODC team have same goals, to connect their data into OIH network, and share
   * InaNODC portal has been planned since 2018, with major development last year
* Agenda4: actions for next meeting
  * see above
* Agenda5: schedule next meeting
  * polite request from BRIN team to move the meeting time from 9pm Jakarta to 9am Jakarta, for the next 2 meetings, to respect Ramadan
  * next meeting: 5 April @ 9am Jakarta