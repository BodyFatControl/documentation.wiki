**Body Fat Control** is a pair of free and OpenSource Android app and Garmin Connect IQ app, to help users daily control their calories consumed and calories spent. By controlling the balance of calories consumed VS calories spent, is possible to manage the amount of fat store on the body in the form of fat.

Body Fat Control have a strong focus on calories balance and heart rate values (for instance, no steps values are used). Calories spent are calculated only based on the user heart rate, weight, height and age, using well know scientific formulas. The calculated values are near the ones calculated from Garmin.

The Garmin Connect IQ app shows in real time the calories balance and also the heart rate value for when the user is doing sports. This means the user can go swimming, run, walking, etc and don't need to use the phone during the sports.

The calories spent are automatically tracked 24h over 24h. This values are automatically synchronized with the Android app, where the user can log his meals and see the calories balance with a historic graph.

Garmin app: https://github.com/BodyFatControl/garmin_watchface/releases/download/v0.8.1/body_fat_control.prg

![](https://cloud.githubusercontent.com/assets/147128/23651135/76d1e862-031c-11e7-9c5f-a82e50f9be66.png)

![](https://cloud.githubusercontent.com/assets/147128/23651134/76d0f952-031c-11e7-9f74-01d221cab49a.png)

**Motivation**

I started this app after getting at a value of about 28% body fat, which I felt my health and visual were really bad at that point. This is not the first time I were able to loose body fat and weight counting the calories, but this time I decided to build my own app as OpenSource that I can improve and share with others, and make it with focus on calories counting.

![](https://cloud.githubusercontent.com/assets/147128/22374464/32e1954a-e49e-11e6-88a6-7b91a8c842e5.png)

![](https://cloud.githubusercontent.com/assets/147128/22374366/d536e42c-e49d-11e6-83c7-3e4b42a8f618.png)

![](https://cloud.githubusercontent.com/assets/147128/22374364/d53666aa-e49d-11e6-8458-6ed7c15517cb.png)

# How to install
* download the apps here: https://github.com/DailyFatControl/documentation/releases
* copy the Android app APK file to SDCard and install it
* copy the Garmin watchapp PRG file to Garmin device on the folder apps

# How to use it
* start the Body Fat Control Garmin watchapp and make sure the Garmin app is running and there is connection to Garmin VivoActive HR
* start the Body Fat Control Android app and on menu select "Connect to device". There you should see your Garmin VivoActive HR (you will need to make this step only once)
* start by logging some food
* your calories spent calories will automatically be logged by the Garmin watchapp (you should see the little bluetooth icon when the device is connect and the time from last synchronization - every 2 minutes). You can also start manually the synchronization by clicking long press on menu button of Garmin VivoActive HR.

# Help / support
I will be happy to help users, please post your message on [this Garmin forum thread](https://forums.garmin.com/showthread.php?369174-Daily-Fat-Control-app-help-thread).

# Notes
* Your data like meals log and heart rate used to calculate the spent calories, are stored on sqlite files on your Android folder /sdcard/daily_fat_control. This way you can easily backup them and simple synchronize with services like Dropbox. You can edit the files as you wish using many free apps to manage sqlite files, like _DB Browser for SQLite_ on Linux Ubuntu.
* The app reads the UserProfile info from your Garmin device and store this info on the database. There you will find the information like your weight, registered daily. If you own like me an Withings wifi scale, you can connect it to MyFitnessPal and then connect MyFitnessPal to Garmin, this way your weight will be automatically updated when you weight yourself.

# Thanks to
The devs at Garmin forum like:
* [TRAVIS-VITEK](https://forums.garmin.com/member.php?111821-TRAVIS-VITEK)
* [jim_m_58](https://forums.garmin.com/member.php?313012-jim_m_58)