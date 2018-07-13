## How to Install your PT Co-Pilot
1.	First buy Co-Pilot [here](http://www.digitaltradingsoftware.com).
2.	Create a new folder on your disk and download the files.
3.	Make sure your ProfitTrailer is running. Run the file “Start-Pilot”. (Similar to running PT)<br />
_Windows:_ You can click on it or type it in your Command window.<br />
_Linux  :_ You can't click it, so open it and copy the commands inside. Then paste or type it in your terminal.<br />
_Mac    :_ You can't click it, so open it and copy the commands inside. Then paste or type it in your terminal.<br />

![pic](http://www.digitaltradingsoftware.com/wp-content/uploads/2018/06/screenshot-directoryinstall.png)

4.	Copy the **Manager-ID** shown. Get it from your command terminal or copy it from user.json<br />
Register the Manager-ID on the [website](http://www.digitaltradingsoftware.com). 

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


**Run Co-Pilot!**
You are now ready to run it. Run the file _Start-Pilot_ as in step 3.
```diff
+ Please Note: 
You cannot run Co-Pilot remotely on a different computer from ProfitTrailer for security reasons.
```