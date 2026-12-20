# Changelog

## 26-12-20.126

### Added

- **Launcher.** The New Year theme is available until January 15.
- **Display.** New Year theme settings are available in the 2027 section.
- **Launcher.** Easter eggs are here. Find them all!
- **Battery.** Traction battery charts show temperature, remaining energy and regenerative braking over the last 30 days. Hybrids also show energy supplied by the engine.
- **Navigation.** Route information can open automatically on the instrument cluster when a route starts. This option is off by default.
- **Launcher.** The default map panel size can be set to 1/3 or 2/3 of the screen.
- **Update.** Large updates are downloaded from the GeelyTune server using parallel connections.
- **Update.** Tips appear when a connection, download or installation fails.
- **Maintenance.** Extended diagnostics can be enabled for one section at a time for 24 hours.

### Fixed

- **Cameras.** Fixed a possible crash when starting the side cameras.
- **Panels.** Fixed display issues with the signal icons and tailgate button.
- **Launcher.** Pressing Back again on the first panel no longer reloads windows.
- **Launcher.** Climate controls retain their selected state when vehicle data arrives late.
- **History.** The current trip’s route updates faster.

### Privacy

GeelyTune encrypts trip history and routes when saving them on the device. As before, this data is not included in the diagnostic log.

- **Weather.** Forecasts, air quality and city lookup now use rounded coordinates.
- **Maintenance.** VIN checks for service campaigns have been removed.
- **About.** Installation statistics are no longer collected.
- **Instrument cluster.** Report submission has been removed. Fault codes are still available in notifications.

## 26-12-18.50

### Added

- **Battery.** The 12 V battery voltage is shown along with a 30-day history. The charts also show the DC/DC converter’s status and output current.
- **Controls.** “Expand storage” frees up space for dashcam recordings by deleting the built-in navigation system’s offline maps.
- **Buttons.** The “Home” action lets you return to the home screen by holding down a steering wheel button.
- **Display.** The theme can now switch automatically at sunrise and sunset. Each switch can be set up to 60 minutes earlier or later.
- **Status bar.** Your profile saves only the cruise control type (ACC or ICC) selected in the status bar. This choice is restored when the vehicle starts in Park (P).
- **Dock.** The “Tailgate” button opens and closes the power tailgate in Park (P).
- **Home screen.** Status bar settings are now available under “Display”.
- **Home screen.** The player window in the “Audio and video” panel can take up one third or two thirds of the screen.
- **Home screen.** The “Battery energy” tile shows how much energy remains in the battery in kWh.

### Fixed

- **Navigation.** When the map is set to appear only during route guidance, the instrument cluster and head-up display connect to Yandex Navigator only while guidance is active.
- **Controls.** If the vehicle wakes up while locked, climate ECO mode is restored only once you get in.
- **Sound.** The EX5 EV no longer prompts you to update the pedestrian warning sound again after a restart.
- **Dock.** The Yandex Maps shortcut stays in its selected position.
- **Home screen.** Fixed an issue with switching Auto Hold on and off. Requires an updated version of GeelyMediaBridge.
- **Home screen.** The map and player keep their size when the keyboard appears and stay on top of the feed while scrolling.
- **History.** The trip list opens faster. The loading indicator stays visible until the entries appear.
- **History.** Fixed route recording when location data comes from a phone or an external GPS receiver.
- **History.** The route line now breaks at long gaps or sudden jumps in location data.
- **History.** If the primary map is unavailable, OpenStreetMap takes over for the next 24 hours.
- **Update.** Turning off automatic update checks hides the status bar icon and stops new version alerts.

## 26-12-14.17

### Added

- **Status bar.** The Home screen button switches between the factory launcher and GeelyTune. Your choice is saved in the current profile.
- **Status bar.** The HUD button turns the head-up display on or off.
- **Status bar.** The ESC button displays the status of electronic stability control and lets you turn it on or off.
- **Home screen.** Drag any tile from a window to the space below the car or ADAS. The player or tile already there moves to the original spot.
- **Home screen.** New widgets let you switch lane keeping assist (LKA), emergency lane keeping assist (ELKA) and hill descent control (HDC) on or off.
- **Home screen.** Tap the air quality indicator to see what the air quality index means.
- **Home screen.** As on the head-up display, a plus sign indicates how many more litres of fuel the tank can hold.
- **History.** Records are grouped by day under Today, Yesterday and earlier dates without the year.
- **History.** Records show driver profile photos. If you switched profiles during a trip, all profiles used on that trip appear together.
- **History.** Filter records by driver profile in the date range menu. Clear all checkboxes to show every record for the period without profile photos.
- **History.** The summary for each tab shows the total cost of trips, charging sessions or refuelling for the selected period.
- **History.** History settings are grouped under Prices and Other. In Prices, choose a currency and set rates for daytime and night-time home charging, fast charging and petrol.
- **History.** Two scroll wheels replace the keyboard for numeric entry. One sets the whole number and the other sets the hundredths.
- **History.** Enter the fuel volume from your receipt in the refuelling record to the nearest 0.01 litre.
- **History.** You can edit the price per kWh or litre for a single charging or refuelling record. Prices in settings and other records stay the same.
- **History.** The refuelling cost is calculated automatically from the fuel volume and price per litre.
- **History.** Power graphs for new charging sessions use actual battery measurements.
- **History.** Street names get larger as you zoom in on the map.
- **History.** You can open records in any gear. They stay open when you change gears.

### Fixed

- **Sensors.** Coolant temperature now updates while driving on electric power. A dash replaces the previous reading when current data is unavailable.
- **Controls.** Fan speed and airflow direction are restored when you enter the vehicle, even in freezing weather. The system respects any changes you make manually.
- **Controls.** When you enter the vehicle and switch the climate control back on manually, restoring settings no longer turns it off again.
- **Controls.** You can switch ESC on or off while driving.
- **Status bar.** Icons return to their configured order when the status bar restarts.
- **Home screen.** In a player window, audio sources appear in rows of four. Scroll up or down to browse them without moving the panels.
- **Home screen.** The green stripe no longer appears on the body or windows while charging. The charging station and illuminated cable remain visible.
- **Home screen.** In the ADAS panel, high beams now illuminate the road ahead of the car.
- **Home screen.** A closed manual tailgate no longer appears open on the car model.
- **Home screen.** Switching profiles restores the selected driver’s panel positions and visibility settings.
- **Home screen.** When a window takes up two thirds of the screen, an unpinned ADAS panel scrolls with the other panels.
- **Home screen.** Taps and swipes respond immediately after a panel drag is interrupted.
- **Home screen.** Swipe next to the car to scroll through the panels. While parked, swipe on the car to rotate the 3D model.
- **Home screen.** Address search in the Yandex Auto panel stays open when the keyboard appears.
- **History.** Tap or swipe outside the filter to close it and interact with the underlying area in the same gesture. Selecting profiles keeps the filter open.
- **History.** The list waits until you finish a gesture before refreshing, so taps on records are no longer missed.
- **History.** The Refuelling tab is hidden on electric vehicles.
- **Media.** FM radio resumes playback when the head unit starts up. The Play button in the mini player starts the radio without opening its window. Both fixes require an update to GeelyMediaBridge.
- **Compatibility.** On the Geely E5 with firmware 2.3.0 (261312), the app once again calculates the energy added during charging and estimates the driving range.
- **Compatibility.** The GeelyTune web installer now works on the 2026 Starship with the DHU650G head unit running build 264442.

## 26-12-11.33

### Added

- **Profiles.** Each driver can choose a home screen, home screen settings and a navigation app. When the embedded map is unavailable, the selected app can open full screen.
- **Climate.** The climate card supports 3×3, 3×4 and 4×4 grids. Button positions are saved when changing grids. Tap the fan speed reading to open the factory climate controls.
- **Widgets.** Added ESC and Auto Hold buttons, driver profile widgets and seat position widgets. The 3×3 grid shows sensor readings next to their icons. Tap the coolant temperature to turn polling on or off.
- **Vehicle and ADAS.** A charging station appears beside the vehicle while it is parked and charging by cable. The ADAS lane shows the selected cruise following distance when the vehicle reports it.
- **Player.** The player can swap places with the panel below the vehicle or ADAS view. Each profile remembers the choice of cover art or playlist.
- **Status bar.** Tap the ESC pill to toggle stability control. Blue ESC means on, orange ESC OFF means off. When the state is unknown, the pill shows ESC on a neutral background.
- **Driver assistance.** The driver monitoring setting is saved in the driver profile.
- **Comfort parking.** A P with a fan icon now identifies comfort parking on the home screen and in the shade.
- **History.** Added Kazakhstani tenge (₸) for prices and trip costs.

### Fixed

- **Climate.** The factory reset on entry no longer overwrites saved fan speed or airflow direction. In freezing weather, GeelyTune restores the saved direction even if the car switched to the windshield before the head unit started. The driver's manual selection takes priority.
- **ADAS panel.** When navigation occupies two thirds of the screen, an unpinned left panel scrolls with the other cards all the way to the last one. A pinned panel stays in place.
- **Profiles.** Navigation stays on screen when switching profiles. Service mode opens the factory home screen and restores the driver's home screen on exit.
- **Navigation.** Route guidance works when maps on the instrument cluster and head-up display are off. Buttons in Yandex Auto resize correctly when the window changes size.
- **Home screen.** The compact climate grid has wider spacing, larger touch targets and larger AUTO and ECO labels. The Auto Hold button checks the vehicle's response. Regeneration and trip statistics buttons are available again on return to the home screen.
- **Vehicle and ADAS.** Corrected lane markings and nearby vehicle display. When ADAS display is off, using the turn signal preserves the selected view.
- **Player.** Increased text size in the play queue. Fixed likes in Yandex Music Lite and pausing while a track loads.
- **Media bridge 26-12-08.1.** When the first player is paused, the bottom bar switches to the second player as it starts playing.
- **Icons.** Status bar icons retain their contrast in dark mode. The rear fog lamp indicator also works while driving. Updated the trunk and ventilation icons.
- **Ventilation.** The button is available again after a command. Moving the shade manually cancels delayed closing.
- **EX5.** Fixed an issue applying the pedestrian warning sound. On EX5 with plugin 6235.OTA4, the GeelyTune bottom bar can update even when the local factory copy is missing.
- **History.** New trips use the speed reported by the vehicle. Distance is calculated from the odometer, including for older trips with saved readings. Fixed false refuelling events after sleep and recognition of refuelling from an empty tank.

## 26-12-06.45

### Added

- **Instrument cluster.** With a route active, you can switch from tyre pressures to route guidance in the Vehicle section, even when the map is open only on the centre display.
- **Controls.** Music can now stay muted during a remote start until the vehicle is unlocked. Unlocking restores the configured startup volume or the volume before the remote start.
- **Sound.** Choose the music volume at system startup. Moving the slider changes the volume immediately.
- **Sound.** You can turn off last-track memory. After startup, the bottom bar and the home screen player show a track title only when playback starts.
- **Status bar.** The steering wheel and driver seat heating buttons can each cycle through all levels or switch maximum heat on and off.
- **Bottom bar.** Added support for the standard Monjaro bottom bar, version 5290.SOP.
- **Home screen.** The GeelyTune launcher offers 12 panels. You can choose which panels to show, arrange them in any order and customise three widget sets.
- **Home screen.** Navigator can fill two thirds of the screen while you scroll through other panels alongside the map. The one-third map offers standard and large scales.
- **Home screen.** In the GeelyTune launcher, the Back button on the bottom bar scrolls the panels back to the start.
- **History.** History records trips with their routes and statistics, parking stops, charging sessions and refuelling stops. Trip summaries also show the weather and how long the wipers ran when those details are available.
- **History.** You can keep records in vehicle storage when GeelyTune is uninstalled or back them up to a USB drive for restoration on the same head unit.

### Fixed

- **Navigation.** The instrument cluster keeps the route map visible during brief interruptions in the Yandex Auto video feed.
- **Controls.** After rapid cabin heating, the next trip restores the previously selected front seat heating levels.
- **Sound.** After startup, the media bridge switches to the selected player even if the previous trip’s track is still on screen. Playback can be started from the steering wheel.
- **Update.** Switching profiles no longer triggers a false instrument cluster update notification. If the new settings require a restart, the “Apply instrument cluster settings” button appears.
- **Update.** After media bridge installation, the results show whether the component was installed and whether its permissions were granted.

## 26-12-01.8

### Added

- **Sensors.** Buttons can be arranged along the bottom or in two side columns. The editor highlights the selected layout and shows the edit icon in light mode.
- **Sensors.** Tap the fuel tile to switch between litres remaining and space in the tank.
- **Sensors.** The ESC control is available when the vehicle is stationary and the selected regeneration mode supports it.
- **Controls.** Climate settings show the saved values. Turning off restoration clears them.
- **Remote access.** The phone can reconnect over Bluetooth when the vehicle is opened after a remote start.
- **Lights.** Cabin ambient lighting can be set to come on with the headlights and go out when they are switched off.
- **Service.** After a short press of the star button, the log records the 360° camera request, the factory system’s response and any reason it gives for a refusal.

### Fixed

- **Display.** The front light option on the vehicle graphic is called “Front light bar” on hybrids and “Front light whiskers” on electric vehicles.
- **Remote access.** Remote start is recognised after locking the vehicle from outside, even after recent screen use.
- **Remote access.** The timer can turn off a locked vehicle in Park with climate control or the engine running if the doors stayed closed and the screen was untouched.
- **Climate.** Driving settings return when entering after remote warm-up. Steering wheel and seat heating follow the selected remote settings.
- **Climate.** Manual settings are retained when leaving AUTO with climate control running.
- **Climate.** The driver’s manually selected seat heating level is saved.
- **Lights.** Headlights switched off manually on a locked vehicle in Park stay off until the next unlock and lock cycle.
- **Cameras.** Selecting “None” for reverse closes an open camera view on the instrument cluster.
- **Lower panel.** On EX5 EM-i firmware 260551, the installer keeps the factory panel.
- **Instrument cluster.** At 10% charge and below, the number and gauge show the actual charge level.
- **Instrument cluster.** Cabin temperature uses the factory sensor with a warm-up correction.
- **Head-up display.** In Snow mode, neutral vehicle icons change colour together with speed and lane markings. Colour packs can be reapplied.
- **Sound.** The log captures audio system status when sound is lost. The amplifier restart message has been clarified.

## 26-11-22.49

### Added

- **HUD.** Added remaining fuel and free tank capacity tiles for hybrids.
- **Controls.** With “Close windows and sunroof” enabled, open windows and the sunroof close when the vehicle is locked from outside. The panoramic sunshade stays in its current position.
- **Status bar.** Added a driver seat heating button. The seat and steering wheel heating buttons show the current level and cycle through the available levels.
- **Update.** The Radio component displays station names on compatible EX5 EM-i and EX5 EV vehicles.

### Fixed

- **Sensors.** Coolant temperature polling pauses when the vehicle is locked from outside or goes to sleep.
- **HUD.** Fixed color changes in Snow mode.
- **Lights.** The position lights or low beam switch to Auto when “Lights when parked” is turned off. After a GeelyTune update, lights set by the app while parked still return to Auto when the vehicle is locked.
- **Status bar.** The green charging and HOLD tiles are easier to read in both themes.

## 26-11-22.5

### Added
- **Navigation.** 2GIS maps on the HUD and instrument cluster (2GIS 7.31+). On firmware 2.2.0, the Yandex Maps icon is a separate shortcut.
- **HUD.** Four Snow mode card colors with a preview. The same color can be enabled separately for the map and route information, and for labels in compatible versions of HUD Speed. Added a speed limiter indicator and cards for average electricity use and, on hybrids, fuel consumption.
- **Instrument cluster.** The Vehicle page shows tire pressure when there is no route. Route information opens when a route appears. The steering wheel arrows cycle through the Vehicle and Average energy consumption pages.
- **Controls.** The voice assistant and print service can be turned off. On hybrids with firmware 2.2.0 or later, the steering wheel speed limiter step can be set from 1 to 20 km/h. Remote access settings are grouped. Remotely activated heating can stop when the car is unlocked or when the timer ends. Central locking and Comfort parking have separate shortcuts. Use Uninstall GeelyTune to remove the app.
- **Buttons.** Hold current charge on hybrids sets the hold level just above the current charge.
- **Status bar.** The HOLD button turns charge hold on or off at the set level. Added separate windshield and rear window heating buttons.
- **Maintenance.** Logs now include the system-reported reason when GeelyTune closes unexpectedly.
### Fixed
- **Sensors.** The range forecast accounts for outside temperature.
- **Navigation.** If the navigation app fails to respond, the reason is shown. The map reconnects after switching navigation apps.
- **HUD.** Map and route information widths are independent. Route information appears only when there is a route. The turn-signal camera window fully hides the map and cruise control icons. The Snow mode color is restored after a restart.
- **Instrument cluster.** The map stays visible when switching from route information to tire pressure. Switching also works on EVs with four menu items. Large album art no longer restarts the status bar or apps. On supported firmware, album art is sharper with the cover art fix enabled. Radio, USB and Bluetooth keep priority. Third-party tracks return immediately after radio playback and clear when a factory source starts or the player is uninstalled. Clarified the accelerator warning while cruise control is active.
- **Controls.** If the head unit wakes while the car is locked, the sunroof shade opens automatically when the car is unlocked from outside. GeelyTune retries turning on Wi‑Fi if the system rejects the first request. Climate and heating are restored once after parking, and manual changes are saved. Remote access accounts for driver presence, open doors and charging. The navigation audio channel fix installs on Flyme Auto 2.5.0.
- **Driving.** After charging, the selected Electric mode returns if low charge caused the car to switch to Hybrid.
- **Lights.** Lights set through GeelyTune return to Auto when the car is locked from outside. The factory setting is preserved.
- **Status bar.** Removed the power-off countdown after remote wake-up.
- **Update.** What’s New appears immediately after an over-the-air update.
- **Maintenance.** Large logs are compressed and trip records stay in the car. Turning off microphone access no longer triggers the general permissions prompt.

## 26-11-22.1

### Added

- **Navigation.** 2GIS maps on the HUD and instrument cluster (2GIS 7.31+). On firmware 2.2.0, the Yandex Maps icon is a separate shortcut.
- **HUD.** Four Snow mode card colors with a preview. The same color can be enabled separately for the map and route information, and for labels in compatible versions of HUD Speed. Added a speed limiter indicator and cards for average electricity use and, on hybrids, fuel consumption.
- **Instrument cluster.** The Vehicle page shows tire pressure when there is no route. Route information opens when a route appears. The steering wheel arrows cycle through the Vehicle and Average energy consumption pages.
- **Controls.** The voice assistant and print service can be turned off. On hybrids with firmware 2.2.0 or later, the steering wheel speed limiter step can be set from 1 to 20 km/h. Remote access settings are grouped. Remotely activated heating can stop when the car is unlocked or when the timer ends. Central locking and Comfort parking have separate shortcuts. Use Uninstall GeelyTune to remove the app.
- **Buttons.** Hold current charge on hybrids sets the hold level just above the current charge.
- **Status bar.** The HOLD button turns charge hold on or off at the set level. Added separate windshield and rear window heating buttons.
- **Maintenance.** Logs now include the system-reported reason when GeelyTune closes unexpectedly.

### Fixed

- **Sensors.** The range forecast accounts for outside temperature.
- **Navigation.** If the navigation app fails to respond, the reason is shown. The map reconnects after switching navigation apps.
- **HUD.** Map and route information widths are independent. Route information appears only when there is a route. The turn-signal camera window fully hides the map and cruise control icons. The Snow mode color is restored after a restart.
- **Instrument cluster.** The map stays visible when switching from route information to tire pressure. Switching also works on EVs with four menu items. Large album art no longer restarts the status bar or apps. On supported firmware, album art is sharper with the cover art fix enabled. Radio, USB and Bluetooth keep priority. Third-party tracks return immediately after radio playback and clear when a factory source starts or the player is uninstalled. Clarified the accelerator warning while cruise control is active.
- **Controls.** If the head unit wakes while the car is locked, the sunroof shade opens automatically when the car is unlocked from outside. GeelyTune retries turning on Wi‑Fi if the system rejects the first request. Climate and heating are restored once after parking, and manual changes are saved. Remote access accounts for driver presence, open doors and charging. The navigation audio channel fix installs on Flyme Auto 2.5.0.
- **Driving.** After charging, the selected Electric mode returns if low charge caused the car to switch to Hybrid.
- **Lights.** Lights set through GeelyTune return to Auto when the car is locked from outside. The factory setting is preserved.
- **Status bar.** Removed the power-off countdown after remote wake-up.
- **Update.** What’s New appears immediately after an over-the-air update.
- **Maintenance.** Large logs are compressed and trip records stay in the car. Turning off microphone access no longer triggers the general permissions prompt.

## 26-11-13.57

**Sensors**
- Fixed: “Range, forecast” no longer shows 0 with charge hold on

**Navigation**
- “Yandex Auto settings” are now called “Navigator settings”; the switches are “Remove 3D buildings” and “Remove 3D landmarks”

**Cameras**
- Reversing: “None” option — no reversing cameras, the front camera after reversing and on the button still works
- Fixed: on the instrument cluster, the turn camera no longer interrupts the front camera and the reversing cameras

**HUD**
- Front camera from a steering wheel button: the OK button switches between it and “Mirror cameras forward”, as after “R”; the chosen view is remembered
- Fixed: the HUD Speed window stays where its plate is in the layout and no longer shifts when cameras are shown
- Fixed: the speed next to the wide turn camera is cyan in “Snow mode”

**Instrument cluster**
- Fixed: “Автомобиль впереди начал движение” (“Vehicle ahead has started moving”) instead of the factory Russian text with a typo
- Fixed: a third-party player that was closed and opened again shows the track and cover on the instrument cluster and the dock right away and responds to the steering wheel buttons even before “Play”; “Play” on the steering wheel starts the last third-party player. Requires the GeelyMediaBridge 26-11-14.1 system copy (14.11 — over-the-air update)

**Controls**
- “Climate”: “Restore climate” — the climate, seat and steering wheel heating and ventilation, and window heating return to how they were left
- “Remote access”: an engine start by a security system (for example, StarLine) on a locked car is recognized at once; while the engine or climate it started is running, the power-off timer does not cut the warm-up
- “Remote access”: after the relay wakes the car, the status bar shows how many minutes are left until the car goes to sleep; the power-off timer counts from when the infotainment system started
- “Remote access”: climate now includes automatic heating of the driver and passenger seats and the seat and steering wheel heating time
- Fixed: “Remote access” — the screen no longer lights up on the locked vehicle when it switches off after a remote start
- Fixed: car wash mode no longer turns itself off if the car is on and locked from inside — for example, by itself when shifting to “D”

**Driver assistance**
- “Automatic emergency braking (AEB)” and “Forward collision warning (FCW)”; the choice is restored every time the car is switched on. As in the standard settings, AEB can only be turned off below 10 km/h

**Buttons**
- On firmware 2.2.0 and later — “Speed limiter”: holding any steering wheel button or a short press of the star button switches the cruise button between cruise control and the speed limiter
- On firmware 2.2.0 and later, a short press of the star button no longer offers the front camera and “Sport”: the standard button would also switch the speed limiter along with them

**Sound**
- “External speaker”: your voice through the speaker outside the car — for example, to warn a pedestrian. Talk by holding the button in the window or an assigned steering wheel button, or by tapping the status bar button (it turns off by itself after 30 seconds). The window also has volume with “Boost”, your own phrase up to 10 seconds, your own sound from a USB drive and a test with the “Space” melody. Volume needs the GeelyMediaBridge 26-11-12.5 system copy
- Volume of the speeding chime for the Navigator sign: “Quiet”, “Normal” or “Loud”; “Normal” is as loud as the assistant chime — the chime used to be half as loud
- “Amplifier restart” is now in Sound, as the last item; if the amplifier does not accept a restart, the window suggests opening the driver’s door
- “Experimental”: “Loudness” and, on hybrids, “Engine noise cancellation (EOC)” — hidden settings from the engineering menu
- Fixed: custom pedestrian warning sound on EX5 EV — plays forward and in reverse

**Status bar**
- “HDC” button: one tap turns hill descent control on or off; the button is orange while HDC is on

## 26-11-10.67

**Sensors**
- (EX5 EM-i) the car in the background takes the color from "Display" → "Vehicle color"

**Navigation**
- On firmware 2.2.0 GeelyTune works with the factory Yandex Navigator if Yandex Auto is not installed: the map on the HUD and instrument cluster, map settings; the Navigator icon in the app menu is "Yandex Maps"
- "Instrument cluster": the navigator for the cluster map — Yandex Auto or an Android Auto navigator (for example, Navitel)
- "Yandex Auto settings": without 3D buildings and landmarks the CPU load is about a quarter lower; "Don’t write navigation data to the log"; "No Yandex metrics" — up to 1.5 GB more free memory and faster startup

**Cameras**
- "Turn signals": "Show wide camera view" — on the HUD the camera takes half of the strip, with the speed next to it
- "Mirror cameras forward": after "R", the OK button on the steering wheel switches between the front camera and the mirror cameras aimed at the front wheels
- Fixed: on EX5 EV with early firmware the rear camera turns on in "R", the front one after reversing

**HUD**
- HUD Speed plate — size and transparency, warnings through the headrest speakers
- The magnet in the layout turns plate snapping on and off; while the map and route card are dragged, they move on the HUD right away
- Android Auto navigator map — maneuver hints and lanes, the route already driven
- Navigator speed limit sign has no fill
- Fixed: cameras, especially the side ones, are shown more smoothly
- Fixed: while the turn signal camera is at the side, speed limit signs and plates in the speed area are not shown
- Fixed: the outside temperature comes from the car sensor, no −1° after a restart
- Fixed (models with an engine): the petrol part of the range forecast was 2–2.5 times too low; fuel consumption "since last refuel" was too high — it is counted anew
- Fixed: without the permission to draw over other apps, a hint shows where to grant it
- Fixed: with driving assistants hidden, no piece of the lane line is left above the speed
- Fixed: the "Route" plate no longer jumps around

**HUD and instrument cluster**
- With the Navigator sign, "Allowed excess speed" and a speed limit warning: the sign flashes, with sound if selected
- Cameras fade in and out smoothly
- Fixed: the map is not drawn under the camera — lower load
- Fixed: the map shows the car position right away, even if the Navigator is not open

**Instrument cluster**
- Fixed: after parking, the add-ons come back by themselves when the car is switched on, without opening GeelyTune
- Fixed: the add-ons no longer stay off after "Service mode" if the instrument cluster did not respond when the mode was turned off
- Fixed: the turn signal camera appears right after the car wakes up
- Fixed: no black screen instead of the map when the Navigator is not running; the speed limit sign no longer starts an unloaded Navigator
- Fixed: for third-party players the track time keeps running after pauses and seeking, and the artwork appears right away
- Fixed: "Battery status" no longer shifts up; on EX5 EV the battery percentage is correct right after startup
- Fixed: on firmware 2.2.0 the RPM in place of the second speed no longer flickers while driving; there is no "Second speed" plate in "Layout" — this cluster version does not have it

**Battery**
- Fixed: on the hybrid the "Actual consumption" range forecast no longer overstates the electric range; the electric forecast goes down to 25% charge, as in the factory one
- Fixed: EX5 EV with firmware 253612 — the energy left in the battery and the range forecast are calculated from the charge level

**Controls**
- "Remote access": while the locked car is woken remotely (for example, by an installed device) — ADB over Wi-Fi, headlights and screens off, the selected climate on, power off after 5, 10, 20 or 30 minutes; everything returns when the car is disarmed
- "Connection": "USB port" — "Debugging" or "Storage", the selected mode is set at every start; the port is open for debugging from the first seconds of boot
- "Apps": remove and restore the built-in Spotify; on firmware 2.2.0 — turn the built-in Yandex Auto off and on
- "Safety": what failure protection does, and a switch for it
- "Reset to factory settings": everything GeelyTune has changed in the car and on the instrument cluster, each marked "Modified" or "Factory", and a "Reset" button
- Fixed: "Connection" → "ADB over Wi-Fi" — with a network selected, the port opens right after the car starts
- Fixed: during boot the USB port is in debugging mode right away — the computer sees the car over the cable from the first seconds

**Lights**
- Fixed: after turning the headlights off with a button, the approach light no longer goes off the moment the car unlocks; the central lock button in the cabin no longer changes the headlights while you are in the car

**Buttons**
- The "Screen saver" hold function
- Fixed: on firmware 2.2.0 a short press of the selector with "Drive mode" chosen opens the drive mode switch, not the wallpaper
- Fixed: steering wheel buttons switch tracks in the "Volny Zvuka" player

**Sound**
- "Virtual venue": studio, concert hall, opera, vocal concert
- "Headrest speakers": each profile has its own mode
- "Lock sound": "Standard" or "Custom" with volume, "Off"; on EX5 EM-r — through the external speaker instead of the horn
- Fixed: the factory "Virtual venue" screen no longer restarts car services

**Display**
- "Vehicle color": new green, closer to the real one; on EX5 EV — "White" on the instrument cluster

**Status bar**
- "Heated steering wheel" button
- "Headlights" outside "P" work like the steering wheel button: up to 20 km/h the headlights switch to position lights and back
- Fixed: screenshots report "Screenshot saved" or "Could not take a screenshot"; the "CPU" plate updates at least every 10 seconds; the GeelyTune icon opens GeelyTune

**Bottom bar**
- Fixed: the button in the fuel door position no longer disappears when the theme changes

**Update**
- A section of its own; "Components": the version of each part, "Reinstall", "Remove" and "Install" — including GeelyMediaBridge missing from the car and the factory Yandex Navigator on firmware 2.2.0
- Firmware 2.2.0: the factory Yandex Navigator, bottom bar and audio service missing from the car are downloaded from the update server — including after a factory reset
- Fixed: "Update available" names what will actually be updated; if GeelyMediaBridge cannot install an update, GeelyTune installs it itself; right after the car is switched on, it waits for the instrument cluster to boot
- Fixed: GeelyMediaBridge without system rights (after a firmware update or unlock) — a window with an "Install" button when GeelyTune opens; the media bridge installs into the system on firmware without a separate write layer too

**Maintenance**
- "Language" — Russian, English, Chinese, Thai
- "Grant missing permissions"; with some permissions missing, a window with a "Grant" button appears at start in "P"
- The bottom bar installs on EX5 EV with firmware 264133
- Fixed: "Save settings to USB drive" — shade tiles are saved too

**Other**
- Search in the app: pull the menu down from the very top
- Fixed: GeelyTune starts faster; occasionally, after the car was switched on, some functions did not start until a reboot
