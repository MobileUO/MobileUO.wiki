Currently, the only way to install the MobileUO app on your iOS device is to build it from the source code. The good news is that all the tools you’ll need are available for free. The bad news is you’ll need a Mac (or to somehow run Mac OS on your PC) because the build steps require XCode, which is only available on Mac OS. If you’re bold enough to try this, I’m happy to try and guide you through the steps.

* On your Mac, Download **Unity Hub** from [https://unity3d.com/get-unity/download](https://unity3d.com/get-unity/download)

* Once downloaded and installed, launch Unity Hub and go to the **Installs tab** on the left

* Click the **Add button** on the top right and select the **latest 2019.3 version** (it is 2019.3.9f1 as of April 08, 2020) and click Next.

* At this step, you need to select which modules should be installed with this Unity version. You will need the **iOS Build Support module** so go ahead and select that and then click Next. The download and installation should begin right away.

* Meanwhile, clone the Github repository for **MobileUO** (or download as zip) from [https://github.com/voxelboy/mobileuo](https://github.com/voxelboy/mobileuo)

* Once Unity is installed, from Unity Hub, open the MobileUO folder as a project. It might take a minute or two until the full Unity window appears, since it's the first time you're opening this project.

* Go to **File menu**, then **Build Settings**. Select the **iOS platform** and click the **Switch Platform** button. It might take a minute for this process to finish. Afterwards, click the **Build** button that has appeared in place of the **Switch Platform** button. This step can take a while (10–20 minutes). In the meanwhile, you could start the **installing XCode** from the Mac App store because we’ll be using it next.

* Once the build is done, Unity should have opened Finder to the XCode project folder that was built. If your XCode installation is complete, open the build folder and the **Unity-iPhone.xcodeproj** file inside it. This should launch XCode.

* Plug in your iOS device to your Mac via a USB cable. This should make XCode automatically recognize your device. If this is the first time you’ve connected your iOS device to XCode, it might take a while for XCode to set up your device for development and you might get a popup on your device to “**Trust this computer**”.

* Go to **XCode preferences** from the menu bar and make sure that your Apple ID shows up in the **Accounts tab**. If it doesn’t, go ahead and add it, then close the Preferences pane.

* Just in case you’re not already there, switch to the **Project navigator view **via the View -> Navigators -> **Show Project Navigator** menu item or **Cmd+1** shortcut and select the **Unity-iPhone project** item on the left sidebar; it should be the one at the top.

* Now, in the center of the XCode window, select the **Signing & Capabilities** tab and make sure “**Automatically manage signing**” is enabled.

* In the **Team dropdown**, find the Personal Team based on your Apple ID and select it.

* Change the “**Bundle Identifier**” to something random, like com.firstname-lastname.mobileuo because as far as I know, Apple won’t allow two different Apple IDs to use the same bundle identifier.

* Finally, use the **Product -> Run** menu item or **Cmd+R** shortcut to start building the project and installing it on your iOS Device.