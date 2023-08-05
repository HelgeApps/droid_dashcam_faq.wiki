# Droid Dashcam FAQ (answers to frequent questions):

### Q: Video Stabilization (EIS, Electronic stabilization) is not available in the app.

**A:** It's not supported by your current selected camera in the app settings (not all cameras support stabilization) or it's restricted by your device manufacture. Manufacturers often restrict its use and it's available only for standard Camera app. You can read more about limitations for other apps here https://stackoverflow.com/a/66234509/7767664
It's known that Samsung S23 Ultra supports it for all apps now. So there mb some other newest phones which allow it as well. So for most older phones it won't be available.


### Q: Multiple cameras / ultra wide lens camera not available in the app.

**A:** Access to all cameras can be restricted by your device manufacture, they may not have exposed all cameras to be used by other apps. In such case it will be available only for standard Camera app. Usually all cameras available for any apps on Samsung and Pixel devices. For Pixel please use zoom out on the main screen to switch to ultra wide lens camera, for Samsung you can also change the camera in the settings. Most brand Chinese devices hides ultra wide lens camera for third party apps (from Google Play), though app still tries to find hidden cameras you may not be able to use it (there will be an error, so in this case you can only use default back or front cameras)


### Q: Battery usage is high, battery drains fast, device becomes hot.

**A:** Well.. let's figure it out. First it's not just another social app which usually just needs only Internet from your device, it's a dashcam app which needs quite a lot of modules of your device:
   - GPS module (to get speed and coordinates to draw them all as labels on video frames)
   - Network cellular module (GPS module can use it and app needs it to get current address from GPS coordinates)
   - Camera (video recording)
   - Microphone (audio recording)
   - Android native media recorder module (which uses CPU and GPU of device to encode video and to draw subtitles on each camera frame)

Looks much difficult than a social app, doesn't? :)

So basically it's not issue of the app, all these modules will may drain your battery.

But to save battery you can lower values of some settings or disable them, for example:

   - set lower video resolution at "Settings/Video Settings/Video resolution" (usually it's 1920x1080 by default, set it 1280x720 or lower)
   - set lower values of FPS range at "Settings/Video Settings/Max frames per second"
   - disable address subtitles at "Settings/Subtitles Settings/Subtitles Address Overlay" (because app uses your network data to get it on GPS coordinates updates) or make updates less frequent, you can do it at "Settings/Subtitles Settings/Update Address Frequency"
   - disable audio recording at "Settings/Audio Settings/Audio recording" (uses your device microphone)
   - record videos with screen turned off or lower brightness of you your device screen at system settings

And you have to use a good charger for your device in the car. You should no use the app without charger.


### Q: Recording from two cameras (back and front) at the same time.

**A:** Not all phones support capture from two cameras at the same time (there are seem to be very few devices which support it).
   Only in Android 11+ was added the ability to check if a device supports the use of two cameras at the same time or not.
   The performance will be greatly affected (and battery), because frames need to be processed from two cameras, drawing subtitles on each frame from two cameras and video encoding into two video files.
   So for now low priority, when there will be many devices on Android 11+, more powerfull and which supports the use of two cameras then it such feature may be implemented. 
   You can try our other app "Dual Camera Video Recorder" which supports dual camera recording, though it doesn't have dashcam features (GPS, subtitles and autostart recording options). Also your device may not support dual camera recording (Samsung A series), it works for Android 12+ on Samsung S series, Pixel and some other devices - https://play.google.com/store/apps/details?id=com.helge.dualcameravideorecorder

### Q: Problems with the memory card (microSD) - does not delete files / there are no files on the card, but the memory is full

**О:** The only problem here is in the card itself and the application has nothing to do with it... (for app it doesn't matter where to write video files), it should normally record and write to the memory of phone (the logic is the same as with microSD card). Cards do not last long with constant writing to them.
Solutions: try to format it, limit the maximum volume for video recording on the card (Settings/Other settings/Max. volume of all videos), do not allow it to fill all the space of the card, otherwise there will be glitches, buy another card, of a higher quality class, a desirable small volume, record to the phone memory instead of an external microSD card.

### Q: 4K/8K resolutions, 60 FPS (frames per second) not available in the app.

**A:** Many phone manufactures don't allow high resolutions (4k/8K) for third-party apps (installed from Goodge Play), so it will be available only for their native camera app, also 60 FPS is usually available only to for native camera app. So developers don't restrict anything, we just getting list of resolutions and fps by the system may filter it for us.

### Q: The App, Camera or GPS does not work in the background, after a while the camera/app in the background turns off, error happens.

**A:** It only depends on user's phone, because it's a system error and the application cannot control it in any way. Often such problems happen with Huawei and also with other Chinese devices. On Samsung (at least with S series) and Pixel should work without problems in the background.
Possible solutions: it's important to exclude the app from batter optimization (energy battery saving) and other background restrictions (if available on your phone) so that the app can run in the background without interruption. Also please read about your phone at https://dontkillmyapp.com/
For the GPS there is also background location permission, please grant it for the app if you didn't do it before.

### Q: GPS - bad speed values, GPS accuracy

**A:** First: Please test GPS and Speed detection only outside! The app only takes speed values ​​from the GPS module of your device. You need to make sure that a phone has a good signal to satellites, do not test in closed buildings, there are cases that when a phone is connected to the car outlet (charger) the GPS error increases or other interference in the car can cause it.
You can check GPS accuracy (error in meters) using the following application https://play.google.com/store/apps/details?id=com.eclipsim.gpsstatus2 (test it in a car with a charger and just on the street - on foot, without charger, and compare GPS error/accuracy).
There are also two methods for getting location in Android. In Droid Dashcam, you can change the method in Settings/Other settings.
If the speed values ​​are bad, then try the old "Location Manager" method. If the values ​​are zero or are rarely updated, then try the new "Fused Location Provider API" method.
To get the most accurate speed you can go to "Settings/Other Settings/Location (GPS) provider method" and set it to "Location Manager", also enable "Update location using GPS only".

### Q: HEAD UNIT, CAR RADIO (it works/doesn't work?)

**A:** This app was made for smartphones and should be stable only for them.
It may not work for most car head units because usually all of them are brand-Chinese and made differently, not following official Android specifications.
Some users report that it works on their head unit device and some report it doesn't, so it's 50/50.
If you already have such device then you can just try it. But if are just going to buy it then it may not work with this app (taking a risk)

### Q: BACKUP / RESTORE A VIDEO FILE

**A:** Videos are saved locally but please use Google Drive / OneDrive apps to backup your videos or any other cloud apps. If you had them installed before, please check those apps (they may haved sync your videos already, if not then add the folder of DroidDashcam videos folder to the cloud app)

### Q: Start/stop recording from another application (Tasker, Automate)

**A:** You can start/stop recording from another application by starting the background recording service of the Droid Dashcam using the `Intent`:

_Action_ - `com.helge.droiddashcam.START_RECORDING` or `com.helge.droiddashcam.STOP_RECORDING`,

_Package_ - `com.helge.droiddashcam`

An example of starting recording with **Automate**:

![Automate start Droid Dashcam recording service](https://github.com/HelgeApps/droid_dashcam_faq/raw/main/Automate_1.png)

An example of starting recording with **Tasker**:

![Tasker start Droid Dashcam recording service](https://github.com/HelgeApps/droid_dashcam_faq/raw/main/Tasker%201_1.png)
![Tasker start Droid Dashcam recording service](https://github.com/HelgeApps/droid_dashcam_faq/raw/main/Tasker%202-3_1.png)

p.s. on Android 11 the first start of recording from another application should occur when the screen is unlocked, because in the background you cannot start the service and use the camera right away, you need to make the application visible at least once (new restriction) - if the screen is unlocked, then on the start recording command the application will be opened (it will be visible to you) and recording will start, subsequent commands after that can be executed in the background when device is locked and screen is turned off, if you do not close the service manually. Therefore, it is better that the service constantly available in notifications so that you can execute the start recording command at any time when the screen is locked.