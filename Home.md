**Body Fat Control** is a free and OpenSource Android app and Garmin app, to help users daily control their balance of calories consumed versus calories spent. By controlling this balance is possible to manage the amount of fat stored on the body.<br>
From my experience, is important to control the balance/quantity of calories and also the "quality of food" - for instance, eating 400kcals of a whole wheat bread is preferable than eating the same amount of 400kcals of sweet cake. Resuming: control the calories consumed versus calories spent and also prefer health food.

**How it works**
* The Body Fat Control app running on [Garmin vívoactive HR](https://buy.garmin.com/en-US/US/p/538374) measures automatically the calories spent by the user and syncs this information with the Android app
* The user logs his meals on the Android Body Fat Control app and will see the historic graph of the day with the consumed calories and the spent calories
* On the app running on Garmin vívoactive HR, the user can also see in real time the heart rate including the heart rate zones

To verify the results/close the loop is recommended the users to measure theirs body fat. I recommend using the [Skulpt Scanner](https://www.skulpt.me/) - I measure everyday my muscles (mainly the ABS) using Skulpt Scanner.

**How to install the apps**
* For the Android app, please install the app from the [Google Play Store here](https://play.google.com/store/apps/details?id=combodyfatcontrol.httpsgithub.bodyfatcontrol.release&hl=en)
* The Body Fat Control app running on Garmin vívoactive HR should be installed manually (in future will be from the app store). Connect your Garmin vívoactive HR to PC; download and copy the [Garmin app file](https://github.com/BodyFatControl/garmin_watchface/releases/download/v0.8.1/body_fat_control.prg) to your Garmin vívoactive folder "APPS"; unmount/eject and the app should be ready to use

**More information about Body Fat Control**

Body Fat Control have a strong focus on calories balance and heart rate values (for instance, no steps values are used). Calories spent are calculated only based on the user heart rate, weight, height and age, using well know scientific formulas. The calculated values are near the ones calculated from Garmin.

The Garmin Connect IQ app shows in real time the calories balance and also the heart rate value for when the user is doing sports. This means the user can go swimming, run, walking, etc and don't need to use the phone during the sports.

The calories spent are automatically tracked 24h over 24h. This values are automatically synchronized with the Android app, where the user can log his meals and see the calories balance with a historic graph.

Garmin vívoactive HR app screenshots:

![](https://cloud.githubusercontent.com/assets/147128/23651135/76d1e862-031c-11e7-9c5f-a82e50f9be66.png)

![](https://cloud.githubusercontent.com/assets/147128/23651134/76d0f952-031c-11e7-9f74-01d221cab49a.png)

Android app screenshots:

![](https://cloud.githubusercontent.com/assets/147128/22374464/32e1954a-e49e-11e6-88a6-7b91a8c842e5.png)

![](https://cloud.githubusercontent.com/assets/147128/22374366/d536e42c-e49d-11e6-83c7-3e4b42a8f618.png)

![](https://cloud.githubusercontent.com/assets/147128/22374364/d53666aa-e49d-11e6-8458-6ed7c15517cb.png)

**Motivation**

I started this app after getting at a value of about 28% body fat, which I felt my health and visual were really bad at that point. This is not the first time I were able to loose body fat and weight counting the calories, but this time I decided to build my own app as OpenSource that I can improve and share with others, and make it with focus on calories counting.

# Help / support
I will be happy to help users, please post your message on [this Garmin forum thread](https://forums.garmin.com/showthread.php?369174-Daily-Fat-Control-app-help-thread).

# Notes
* Your data like meals log and heart rate used to calculate the spent calories, are stored on sqlite files on your Android folder /sdcard/body_fat_control. This way you can easily backup them and simple synchronize with services like Dropbox. You can edit the files as you wish using many free apps to manage sqlite files, like _DB Browser for SQLite_ on Linux Ubuntu.
* The app reads the UserProfile info from your Garmin device and store this info on the database. There you will find the information like your weight, registered daily. If you own like me an Withings wifi scale, you can connect it to MyFitnessPal and then connect MyFitnessPal to Garmin, this way your weight will be automatically updated when you weight yourself.

# Thanks to
The devs at Garmin forum like:
* [TRAVIS-VITEK](https://forums.garmin.com/member.php?111821-TRAVIS-VITEK)
* [jim_m_58](https://forums.garmin.com/member.php?313012-jim_m_58)