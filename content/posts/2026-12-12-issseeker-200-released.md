+++
date = '2026-12-12T14:00:00+01:00'
images = ['/images/issseeker-social-preview.png']
draft = false
title = 'ISSSeeker 2.0.0: an ISS tracker for iPhone and iPad'
description = "ISSSeeker 2.0.0, rebuilt in SwiftUI, tracks the International Space Station live on iPhone and iPad: ground track, Earth in 4K, orbital day and night."
slug = "issseeker-200-released"
authors = ["Calogero Sanfilippo"]
tags = ["swift", "swiftui", "apps", "release", "issseeker", "swift-sgp4", "satellite"]
+++

[ISSSeeker](/apps/issseeker) **2.0.0** is out on the [App Store](https://apps.apple.com/it/app/issseeker/id1438288330). ISSSeeker is my free app to track the International Space Station (ISS) in real time.

The last update, 1.6.0, dates back to July 2022. This version is a full rebuild: SwiftUI throughout, Swift 6 concurrency, and a new design that adopts Liquid Glass on iOS 26 and later. It also comes with a new icon.

<div class="screenshots">
<img src="/images/issseeker_screen.png" alt="The ISS ground track on the map" width="250" height="544">
<img src="/images/issseeker_telemetry.png" alt="Latitude, longitude, altitude and speed of the ISS over the map" width="250" height="544">
</div>

### The map
The map draws the ground track of the Space Station, the stretch it has just flown over and the one it is heading to. The info button shows its latitude, longitude, altitude and speed, with units that follow your locale.

### Live
The Live tab streams Earth from the ISS in 4K, with video by [Sen](https://www.sen.com). Below the stream, the app tells you whether the Station is in orbital day or in Earth's shadow, and counts down to the next orbital sunrise or sunset. The stream goes dark during orbital night, so now you know when the view comes back.

### Powered by swift-sgp4
The position is not fetched from a server: ISSSeeker computes it on device with [swift-sgp4](/libs/swift-spg4), my Swift implementation of the SGP4 orbit propagator. On every tick, the app propagates the ISS orbital elements (a TLE) to get the current position, speed and altitude, and the ground track before and after it. The same propagation tells whether the Station is sunlit or in Earth's shadow, which drives the orbital day and night countdown.

The TLE comes from CelesTrak, mirrored every two hours to a public repository, [csanfilippo/iss-tle](https://github.com/csanfilippo/iss-tle). The app downloads it from there, caches it, and falls back to the cached copy when the network is not available.

### iPad and ten languages
ISSSeeker now runs on iPad, in every orientation. It is available in English, Italian, Spanish, French, German, Portuguese, Danish, Swedish, Finnish and Norwegian.

{{< appStoreBadge "issseeker/id1438288330" >}}
