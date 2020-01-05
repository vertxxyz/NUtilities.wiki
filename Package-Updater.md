Package Updater is a Scriptable Object you can add to your project via _Create/Vertx/Package Updater_. 
It will update packages that are added to its list at regular intervals (Startup and every 30 minutes.)

![The Package Updater Inspector UI.](http://vertx.xyz/Images/NUtilities/packageUpdater.png)

### Updating
When updating there is a dialog that will confirm to the user that an update is desired.  
Updates can be either performed, ignored once, or skipped.

**Ignoring** once will skip the update until the next interval occurs.

**Skipping** the update will add an ignore to the Updater, which will inform it that this latest version is to be skipped. 
If a newer version arrives, or the ignore is removed through the inspector it will inform the user of new updates again.

As it stands git packages are not supported.
Packages will also be updated to the latest Verified, and not the latest compatible. There exists an unexposed enum to toggle this per package if you want this before I've added the functionality.