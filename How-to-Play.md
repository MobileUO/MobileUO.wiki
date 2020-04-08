Ok, so you want UO on your mobile device and you want it NOW! Currently, the app is **not **available on the iOS App Store or Google Play. I am looking into publishing the app on these stores although I’m not sure if it will be allowed. Regardless, you can still install the app on your mobile device with the following steps.

The steps for **installing **the app differ between iOS and Android due to the way 3rd party app installation works on these platforms. Once you’ve installed the app, however, the remaining **configuration** steps are the same. So that’s how we will divide up these steps, **installation** and **configuration**.

One important detail is that the MobileUO app does not distribute **any** UO client files as that could lead to legal issues. Therefore, you need a **PC or Mac** to download the specific files for the shard you want to play on and transfer them to the client on your mobile device. The MobileUO app has the functionality to download the files from a webserver and below you will find the steps for setting up a simple web server on your PC or Mac to transfer the files.

[Installation Instructions for Android](https://github.com/VoxelBoy/MobileUO/wiki/Android-Install)

[Installation Instructions for iOS]()

[Configuration Instructions]()

After the app is installed and  launched, you will be at this screen:

![Not the prettiest looking UI but it will get the job done for now](https://cdn-images-1.medium.com/max/2000/1*UIrgAuM42VJDSnc4ws1j8g.png)*Not the prettiest looking UI but it will get the job done for now*

Go ahead and click the button that says “New Configuration”. The app has the functionality for you to set up multiple configurations, one for each of the Ultima Online shards you play on. You will come to this screen:

![](https://cdn-images-1.medium.com/max/2000/1*SVShNd-djhnot132LjMTVg.png)

The four fields, Name, UO Server Address, File Download Server Address, and Client Version, all have to be filled to correctly configure MobileUO for the shard you want to play on. I will use example data for the UO Renaissance shard. Take a look at the filled out configuration and afterwards I will explain how to fill each field for any shard out there:

![](https://cdn-images-1.medium.com/max/2000/1*NcSCR_ZVi5v5pn9CUpekHA.png)

**Name **field can be filled with whatever text you want; the name of the shard you want to play on would be a good example.

**UO Server Address** field needs to be filled with the exact server address for the specific shard you want to play on with this configuration. Usually UO shard websites have a section on “How to Connect” to their servers and the server address will be listed there. As an example, here’s UO Renaissance’s How to Connect page: [http://www.uorenaissance.com/connecting](http://www.uorenaissance.com/connecting)

**File Download Server Address** is the IP address of the PC or Mac on which you will need to set up the web server and the UO files for the shard you want to play on. More on this in a second.

**Client Version** is the version number of the client.exe that is used to connect to your shard on PC. This is necessary for enabling/disabling features appropriate to each of the different versions of UO. On Windows, you can find this out by right-clicking on the client.exe, going to Properties, then to the Details tab, and looking for a Product Version entry. Or you could ask on the community forums or chat servers of the shard you want to play on.

[Setting up the web server]()

As mentioned before, the MobileUO application does not distribute UO game files. Therefore, you need to have the game files for your shard on your PC or Mac and set up a simple web server to transfer the files to your mobile device.

First, make sure to download the files for your shard to your computer and install/extract them if necessary.

Then, as a simple web server, I would recommend that you download the Free Edition of Mongoose web server at [https://www.cesanta.com/binary.html,](https://www.cesanta.com/binary.html) which is available for both Mac and Windows. The reason I’m recommending this web server is because it’s the one I found to be the easiest to get running without any configuration necessary and it’s a single executable file instead of an installation.

After downloading the web server executable, copy it to your UO shard directory, next to all the other UO files and run it. Mac OS might prevent you from launching the application by double clicking. In that case, right click the application file and select Open. The dialog that pops up should have a button that says Open, which when clicked will finally convince Mac OS to run the application. Depending on the location of your UO files, Mac OS might pop up another dialog asking you to give permission to the web server application to read a user folder such as Desktop or Downloads. Go ahead and allow it.

At this point, the web server should have automatically opened a tab in your browser showing you the directory listing of the UO folder. And in the address bar of the browser, you should see the local IP address of your PC or Mac on the network. Use this IP address (without the 8080 port at the end) for the **File Download Server Address** field of the server configuration on your mobile device.

And now the configuration is done! Click Save and then click on the newly created button for the configuration to start the download of the UO files. The download might take a few minutes and at times it might look like it’s stuck but it’s most likely downloading large files. At the moment, 4 web requests are made in parallel in hopes that it speeds up downloads. Once all the files have been downloaded, MobileUO should take you straight to the UO login screen. At that point, you can enter your credentials and login to your shard as usual.

I really hope that after all this work you will be pleased to see your UO character running around the world of your shard on your mobile device! Of course, since this is an initial release and there are known bugs and missing features, do expect that many things won’t work perfectly (or at all) right away but if you join the MobileUO community and reports issues as you see them, I promise that I will do my best to fix them ASAP.