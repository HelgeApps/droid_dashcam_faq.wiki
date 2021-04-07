# Droid Dashcam FAQ (answers to frequent questions, feature requests, also for some other annoying stuff from some users):

**Q: Video Stabilization (EIS, Electronic stabilization) is not available in the app.**

**A:** It's not supported by your current selected camera in the app settings (not all cameras support stabilization) or it's restricted by your device manufacture. Manufacturers often restrict its use and it's available only for standard Camera app. You can read more about limitations for other apps here https://stackoverflow.com/a/66234509/7767664


**Q: Multiple cameras / wide lens camera not available in the app.**

**A:** Access to all cameras can be restricted by your device manufacture, they may not have exposed all cameras to be used by other apps. In such case it will be available only for standard Camera app. Usually all cameras available for any apps on Samsung devices. Xiaomi always restricts access to all cameras. From Android 10+ wide lens camera can not be activated on Pixel devices - read here https://stackoverflow.com/q/59806590/7767664


**Q: Battery usage is high, battery drains fast, device becomes hot.**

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


**Q: Recording from two cameras (back and front) at the same time.**

**A:** Not all phones support capture from two cameras at the same time (there are seem to be very few devices which support it).
   Only in Android 11+ was added the ability to check if a device supports the use of two cameras at the same time or not.
   The performance will be greatly affected (and battery), because frames need to be processed from two cameras, drawing subtitles on each frame from two cameras and video encoding into two video files.
   So for now low priority, when there will be many devices on Android 11+, more powerfull and which supports the use of two cameras then it such feature may be implemented.