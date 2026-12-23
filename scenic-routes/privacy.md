# Scenic Routes — Privacy Policy

Effective date: 23 December 2026

This policy covers the Scenic Routes app for iOS and Android ("the app"). The app is made by
Michal Kovařík, an individual developer, who is the data controller under the GDPR.

Contact: kenr.mk@gmail.com

## Summary

- There are no accounts and no sign-up.
- There is no analytics, advertising or crash-reporting software in the app.
- Your location and your visited places stay on your device.

## Data stored on your device

- Your settings: theme, map options and which map layers are shown.
- The routes and places you marked as visited.
- Points you added, on the Android Auto screen or in "My points" on your phone: their position, type and time, and for a point added on the Android Auto screen the accuracy of that position and the direction the car was travelling.
- Optional offline map downloads and their versions, including place details and one photo per
  place, and the most recently fetched webcam status and toll information.
- Place details (descriptions and photo lists) the app downloaded, kept so they read offline.

The app keeps these settings and records on your device. The Export button in Settings writes
your visited list to a file, and "Export captured points" does the same for the points you added;
you choose where to share either file. Uninstalling the app clears
these settings, records and downloads.

If you turned on your phone's own backup, it can save your visited list and the points you added to your
Google account (Android) or iCloud (iPhone), and copy them to a new phone. That backup is between you and
Google or Apple; the app's maker never receives it.

## Location

The app asks permission to use your location while the app is open. Your location is used only
on your device to show your position on the map (including on the Android Auto screen), to sort and
measure the places near you, and to find the closest point on a route when you choose that navigation
option. The app passes the chosen destination to your navigation app. The app stores your device
location only when you add a point with "Create point" on the Android Auto screen (that position,
the direction of travel, its type and the time) or in "My points" on your phone, where a new point
starts at your position until you move it. These points are saved on your phone and leave it only
when you export them. The app never uses your location in the background. You can withdraw the
permission at any time in your device settings.

## Servers the app contacts

The app bundles its base map, routes and many places. To show additional layers, live data and
media, it downloads public files directly from:

- **The Scenic Routes server**: road closures, nationwide weather observations, webcam status and
  toll information gathered from Statens vegvesen, webcam and toll-road map tiles, OpenStreetMap tiles for tunnels, toilets, water, dump stations,
  outdoor amenities, campsites and lighthouses, plus parking, picnic site and photo-spot tiles. A map layer you switch on
  is downloaded for all of Norway and kept on the device. While it downloads, the app streams its tiles, and
  streaming tile requests reveal the area of the map you are viewing. The layers with places on them, except
  photo spots, download by themselves on Wi-Fi, so that a place's page can list what is near it, also offline; they
  stay on the device. On Android, other layers enabled by default on the car map can download automatically on Wi-Fi
  too. A kept layer is updated only on Wi-Fi; any other layer than those that download by themselves is deleted after
  30 days of being off on both maps. The road closure list covers all of Norway, contains no device location, and
  the last one is kept on the device for use offline.
  Until those layers are on the device, opening a place requests the tiles around it (amenities, parking, webcams,
  campsites, lighthouses and similar), and Nearby's toilet filter requests them around the places near your location,
  so those requests reveal that area too. An offline
  download requests all of these tiles for the country you select. The app checks your network
  type on the device so existing downloads update only on Wi-Fi. Weather requests contain no
  station ID, viewed place or device location. Webcam status requests contain no camera ID or location.
  The toll snapshot request covers all routes and contains no route ID or location.
  It also serves place descriptions and photo lists for the kinds of places whose details the app
  does not bundle, and a list of one photo per place. These files are fetched one kind of place at
  a time, in the background on Wi-Fi or when you open a place whose details are missing. A request
  names only a kind of place, never the place you are viewing. An offline download includes these
  files and one photo per place, which the app then requests from the photo hosts listed below.
  While a ferry quay's page is open, the app requests that quay's departures (scheduled times and
  cancellations gathered from Statens vegvesen) every minute, and its ferry traffic messages when the road
  closure list says it has any; these requests name the quay you are viewing.
- **Statens vegvesen** (vegvesen.no): roadside webcam images and video streams. The app no longer
  requests road closures from Statens vegvesen; they come from the Scenic Routes server.
- **Nasjonale turistveger** (nasjonaleturistveger.no): photos
- **Norges nasjonalparker** (norgesnasjonalparker.no): photos of national parks, protected areas
  and visitor centres
- **Wikimedia** (wikimedia.org): photos
- **Norwegian tourism boards** (visitnorway.com, fjordnorway.com and regional boards): waterfall
  photos, served from their image hosts (cdn.sanity.io, res.cloudinary.com, newmindmedia.com,
  citybreak.com, visithelgeland.com, visitbodo.com)
- **Mapillary**, a Meta company (mapillary.com): street-level photos near the place or route
  you are viewing. The request contains the coordinates of that place, never your own location.
- **Entur** (api.entur.io): live ferry departure times, every minute while a ferry quay's page is
  open. The request contains that quay's stop ID, never your own location.
- **MET Norway** (api.met.no): the weather forecast for the place you are viewing. The request
  contains the coordinates of that place, never your own location.
- **Vimeo** (vimeo.com): films about a place, loaded in Vimeo's own player when you open one
- **stavechurch.com**: visitor information for stave churches
- **Esri** (arcgisonline.com): satellite imagery, only while that map option is on or a 3D
  route preview is playing
- **OpenFreeMap** (openfreemap.org): a more detailed online base map, while that map option is
  on, and on the Android Auto car screen whenever the phone has a connection
- **Amazon Web Services** (s3.amazonaws.com): public elevation data, only while 3D terrain or
  hillshading is on or a 3D route preview is playing
- **Expo** (expo.dev): a check for app updates at launch. The request contains the app
  version, your platform and a random identifier of this installation, which is not linked to
  you.

Like any internet request, these send your IP address and basic technical details (such as your
operating system) to those servers. Requests for map imagery and elevation data also show which
area of the map you are looking at. The app sends them nothing else about you. Their own privacy
policies apply.

## How long data is kept

The Scenic Routes server uses network request data to deliver the files described above.
Data on your device is kept until you delete it, uninstall the app or clear its data.

## Your rights

Under the GDPR and similar laws, you have the right to access, correct, delete, restrict or port
your personal data, to object to its processing, and to complain to your national data
protection authority. For any question or request, contact me at the address above.

## Children

The app is not directed at children under 13, or under 16 in countries where that is the age of
digital consent.

## Changes

If this policy changes, the new version will be posted on this page with a new effective date.
