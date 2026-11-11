# SondeHub frequency import

The configuration in the QRG tab can be automatically modified with information from SondeHub.
This feature works only if the configuration of static receiver position (in General configuration) or a valid GPS position from the TTGO-internal GPS are available.
It also requires available slots in the QRG table. A slot is treated as free when the launchsite comment is empty or a single space. An existing frequency whose launchsite is empty, a space, or starts with `@` can be updated in place by the importer.

## SondeHub frequency import active (0=disabled, 1=active)
0=disabled, 1=active

## Import frequency (minutes, ≥ 5)
Interval, in minutes, how often a request is sent to SondeHub. Values below 5 are raised to 5.

## Import maximum distance (km, ≤ 700)
Distance passed to SondeHub in the request, in order to query the data base for information. Values above 700 are limited to 700. A value of 0 is replaced by the default of 150 km.

## Import maximum age (hours, ≤ 48)
Time parameter passed to SondeHub in the request, in order to query data from the data base not older than this maximum value. Values above 48 are limited to 48 hours. A value of 0 is replaced by the default of 2 hours.
