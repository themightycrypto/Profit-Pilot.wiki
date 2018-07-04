## How to Install your ProfitPilot
1.	First buy ProfitPilot [here](http://www.digitaltradingsoftware.com).
2.	Create a new folder on your disk and download the files.
3.	Run the file “Start-Pilot”. You can click on it (or run it in a ‘command’ window).

![pic](http://www.digitaltradingsoftware.com/wp-content/uploads/2018/06/screenshot-directoryinstall.png)

4.	Copy the **Manager-ID** shown. Register the Manager-ID on the [website](http://www.digitaltradingsoftware.com). 

 ![pic](http://www.digitaltradingsoftware.com/wp-content/uploads/2018/06/screenshot-managerid.png)

5.	You will be activated and receive an **email** with your **Product-ID**. This is your activation key.

6.	Open the **User.json** file using notepad++. Paste your **Product-ID** in the “user.json” file.

![pic](http://www.digitaltradingsoftware.com/wp-content/uploads/2018/06/screenshot-userfile.png)

**Configure your user.json file:**
* “uploadSettings”: Do not change this. But if you do not want to enter your ProfitTrailer key you can turn off 
upload- _“uploadSettings”: “false”_ It will not save to your ProfitTrailer but can still save to Feeder.

* "manager_id": Do not change this. It comes with the file.

* "uploadAddress": enter your ProfitTrailer web browser address.  

* "product_id": Paste your product-id from your activation email.

* "PTrailerID": Enter your _ProfitTrailer key_. This is needed to upload settings to your ProfitTrailer.

* "FeederFilesPath": enter the location path of your **Feeder appsettings.json**. It is your Feeder\config folder. Skip this if you don't have Feeder installed.

* "port": Do not change this. You cannot run more than one copy on the same computer yet.


**Run ProfitPilot!**
You are now ready to run it. Click on the file _Start-Pilot.bat_
```diff
+ Please Note: 
You cannot run Pilot remotely on a different pc from ProfitTrailer for security reasons
```