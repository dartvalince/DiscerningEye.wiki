When determining what time it is currently in Eorzea, the appliction uses a formula based on [this post by Oliver Trenouth](http://olitee.com/2015/01/c-convert-current-time-ffxivs-eorzea-time/).  To use this in the applicaiton, the initial time is captured from your local PC and then used for the calculation.  However, if your local time is not correct, this leads to the time being out of sync from what the application shows to what is shown in game.

There are two methods to fix this as described below

## Method 1: Ensure Your Local Time Is Synced To An Internet Time Server

Most people have their date and time on their PC synced to an internet time server.  This is the default behavior in windows.  However, Windows only checks so often to see if it is out of sync and to resync it.  You can perform the following steps to ensure that (1) You do have it set to sync and (2) You are currently synced with an up-to-date time (these steps assumed Windows 7, 8, or 10)

1. Press the Windows Key + R on your keyboard to open the Run Command dialog
2. Type `timedate.cpl` and press enter

![](http://i.imgur.com/ll01nyL.png)

3.  Click the **Internet Time** tab at the top

![](http://i.imgur.com/e2IKHCe.png)

4. Click the **Change Settings** button

![](http://i.imgur.com/sGIcNao.png)

5. Ensure that the **Synchronize with an internet time server** option is checked, then click the **Update Now** button

![](http://i.imgur.com/NUu5iga.png)

6. Close out all the windows

This will ensure you are being synced and that you are up-to-date.  The time in the application should be accurate now.


## Method 2: Adjust The Clock Offset Manually Within The Application

If Method 1 doesn't work, of if you just don't want to play around with the settings, you can manually offest the eorzea clock from within the application.  To do so, just adjust the Hours, Minutes, and/or Seconds values in the settings on the right side of the application window under **Eorzea Clock Settings**

![](http://i.imgur.com/x9hcRUo.png)

