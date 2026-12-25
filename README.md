![Tracko — Live bus tracking](screenshots/tracko.png)

<p align="center">
  <strong><a href="https://tracko-fleet.pages.dev/">Tracko website</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://tracko-fleet.pages.dev/download">Download for Android</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://tracko-fleet.pages.dev/driver">Driver web app</a></strong>
</p>

Tracko puts a fleet of buses on one live map. Drivers share their phone’s GPS during a trip. Managers can see who’s driving each bus, how fast it’s moving and when the last GPS update arrived.

![Tracko’s night map of Bengaluru with two moving buses, one idle bus and one offline bus](screenshots/fleet.png)

*Four demo buses in Bengaluru. All names, portraits, accounts, bus numbers and GPS readings in this tour are fictional or simulated. Select a screenshot to enlarge it.*

## Follow bus TR 102

### 1. Request a bus

Arav signs in with his own Google account, enters **TR 102** and adds his route from MG Road to Indiranagar. He can edit or withdraw the request while he waits. Location sharing stays off.

<table>
  <thead><tr>
    <th width="33%" align="center">Google sign-in</th>
    <th width="33%" align="center">Bus and route</th>
    <th width="33%" align="center">Awaiting approval</th>
  </tr></thead>
  <tbody><tr>
    <td align="center" valign="top"><a href="screenshots/sign-in.png"><img src="screenshots/sign-in.png" alt="Sign in with Google on Android"></a></td>
    <td align="center" valign="top"><a href="screenshots/request.png"><img src="screenshots/request.png" alt="TR 102 with both route stops entered"></a></td>
    <td align="center" valign="top"><a href="screenshots/waiting.png"><img src="screenshots/waiting.png" alt="Pending request with edit and withdraw actions"></a></td>
  </tr></tbody>
</table>

### 2. Approve the assignment

The manager checks the email, bus number and route under **Requests**. Approving a request adds the bus to the fleet and unlocks the driver’s profile. Tracko flags duplicate assignments. A driver can correct a declined request and send it again.

![Three pending requests with individual Approve and Decline buttons](screenshots/approvals.png)

### 3. Start and stop a trip

After approval, Arav adds his name, date of birth and an optional photo. While parked, he taps **Start sharing location** and allows precise GPS. On Android, sharing continues with the screen locked. He can stop from the app or the ongoing notification.

<table>
  <thead><tr>
    <th width="33%" align="center">Approved profile</th>
    <th width="33%" align="center">Before departure</th>
    <th width="33%" align="center">Sharing live</th>
  </tr></thead>
  <tbody><tr>
    <td align="center" valign="top"><a href="screenshots/profile.png"><img src="screenshots/profile.png" alt="Profile with an optional photo and the approved route"></a></td>
    <td align="center" valign="top"><a href="screenshots/ready.png"><img src="screenshots/ready.png" alt="Off-duty screen with Start sharing location"></a></td>
    <td align="center" valign="top"><a href="screenshots/trip.png"><img src="screenshots/trip.png" alt="Active trip showing GPS accuracy and Stop sharing"></a></td>
  </tr></tbody>
</table>

### 4. Follow the trip

Selecting **TR 102** zooms to the bus. The blue line shows recent positions received while the dashboard was open. Here, the driver’s phone reports **26 km/h** with **±5 m** GPS accuracy. The manager can open the coordinates in Google Maps.

![Daylight street view showing the recent path of TR 102 near Ulsoor Lake, its speed, driver and GPS accuracy](screenshots/street.png)

## Fleet dashboard

| Task | Available controls |
| --- | --- |
| Find a bus | Search by number, driver or route. Filter by status and sort by bus number, driver name or speed. |
| Check a location | Compare the update time and GPS accuracy. Fit all buses on screen or follow one bus in fullscreen. |
| Read the map | Switch between Auto, Streets, Night and Minimal. Zoom in for buildings, transit stops and nearby places where available. |
| Manage assignments | Review requests, add a bus manually, edit its route or reassign it to another driver. |
| Invite drivers | Share the Android download or web app using a link or QR code from **Driver app**. |

<details>
<summary><strong>View the bus and driver directories</strong></summary>

**Buses** pairs each vehicle with a driver, route and last update.

![Bus directory in Forest showing the four assignments and their statuses](screenshots/buses.png)

**Drivers** shows each driver’s photo, account, assigned bus and current status.

![Driver directory in Daylight showing fictional driver accounts](screenshots/drivers.png)

</details>

## Install and update

Start at the [Tracko homepage](https://tracko-fleet.pages.dev/). Explore three simulated buses, then choose **Log in** and continue with Google. Managers can open the dashboard. Drivers see their web app and the Android download. [Contact Tracko](https://tracko-fleet.pages.dev/#contact) for help.

Download [Tracko Driver 2.5 for Android 8 or later](https://tracko-fleet.pages.dev/download). The same page offers the Passenger 1.2 APK. Open the APK and choose **Install**. Drivers can also use the [web app](https://tracko-fleet.pages.dev/driver) with the tab open and the screen awake.

**Already installed?** Finish the trip and stop sharing. In Tracko 2.4 or later, tap **Check for updates**. When a new version appears, open the update page, download the APK and confirm **Update** in Android. For versions 2.0 through 2.3, [open the update page directly](https://tracko-fleet.pages.dev/download?update=1) once. Keep the existing app installed.

<details>
<summary><strong>View the download page, six themes and update check</strong></summary>

The dashboard and driver app remember the theme on each device. Choose Neon black, AMOLED, Dark blue, Daylight, Forest or Plum.

<table>
  <thead><tr>
    <th width="33%" align="center">Install</th>
    <th width="33%" align="center">Themes</th>
    <th width="33%" align="center">App updates</th>
  </tr></thead>
  <tbody><tr>
    <td align="center" valign="top"><a href="screenshots/install.png"><img src="screenshots/install.png" alt="Android download and installation steps"></a></td>
    <td align="center" valign="top"><a href="screenshots/appearance.png"><img src="screenshots/appearance.png" alt="Theme chooser with Forest selected"></a></td>
    <td align="center" valign="top"><a href="screenshots/updates.png"><img src="screenshots/updates.png" alt="Tracko 2.5 update check in Plum"></a></td>
  </tr></tbody>
</table>

</details>

## Access and location privacy

- **Who can see the fleet?** The manager account can view the fleet. Drivers can access their own request, assignment and profile. Downloading the app grants no fleet access.
- **What happens after a trip?** Stopping ends GPS collection. The manager can still see the last reported position and time. If updates stop arriving, the dashboard marks the bus offline after about a minute.
- **What does a profile require?** Drivers enter their name as it appears on Aadhaar and their date of birth. Tracko does not ask for an Aadhaar number or document. Drivers can change or remove a profile photo.

## Project

Tracko pairs a React and TypeScript dashboard with an Android app built in Java. Firebase handles Google sign-in and live updates. Cloudflare Pages hosts the dashboard and Android downloads. This repository contains the public product tour. The application source is private.

Map rendering by [MapLibre](https://maplibre.org/) and [Leaflet](https://leafletjs.com/). Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), via [OpenFreeMap](https://openfreemap.org/) and [OpenMapTiles](https://openmaptiles.org/).
