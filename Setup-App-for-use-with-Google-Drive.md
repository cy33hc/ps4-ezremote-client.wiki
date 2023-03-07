## In order to access your Google Drive files from this application, you need to generate a Google client_id that will be used by ezRemote client to call the Google Drive API's. This wiki will give you the steps on how to create this client_id.


## Steps to create your own Google client_id.
**1.** Go to Google's API Console. [https://console.cloud.google.com/apis/dashboard](https://console.cloud.google.com/apis/dashboard). Then select the “OAuth consent screen” and then select “CREATE PROJECT” link.

![image](https://user-images.githubusercontent.com/4947747/222130757-ab0aed20-f7e1-4cdf-b3dd-2abd54136abb.png)

**2.** In the Project creation screen give a name to identify the application. You can give “ezremote-client” if that’s what you want to appear on the consent screen. And then select “Create”.

![image](https://user-images.githubusercontent.com/4947747/222131084-e92efe91-9a5b-4b70-a59e-7c2b85e642ff.png)

**3.** On the next screen select “External” and then select “Create”.

![image](https://user-images.githubusercontent.com/4947747/222131572-daaa8ca7-aa14-4e1c-9e16-48548e0b94f2.png)

**4.** On the next screen, You just need to fill out the **“App Name”, “User support email”** and **“Developer contact email”**. For “App Name” use “ezremote-client” and your personal email for both email address fields.

![image](https://user-images.githubusercontent.com/4947747/222132454-b0ad456d-db6c-4ca9-aebe-ecc62ae96a60.png)
![image](https://user-images.githubusercontent.com/4947747/222132616-7c7b566f-ae13-4979-a580-f94abda34892.png)

**5.** On next page, select “ADD OR REMOVE SCOPES”.

![image](https://user-images.githubusercontent.com/4947747/222132918-6bcdeb0d-511b-40c3-9e54-19adb18a98d9.png)

**6.** In the popup dialog, Note that in the List of scopes, there isn’t any option for **“Google Drive Api”**. If you don’t have those options, select the **“Google API Library”** Link at the top of the page. This will take you to a separate page.

![image](https://user-images.githubusercontent.com/4947747/222133219-ece43048-60a1-472f-bfea-1f078e5785f1.png)

**7.** In the popup page, search for “Drive” and then select the “Google Drive Api”. 

![image](https://user-images.githubusercontent.com/4947747/222133445-e313eabc-b9eb-4433-992d-1873b10be784.png)

**8.** Then in the next page, Select “Enable”. 

![image](https://user-images.githubusercontent.com/4947747/222133666-46f2c21b-77fe-4249-8a81-9b1117b2c9c6.png)

**9.** Back in the page at **step 6**, refresh the list of scopes and you should now have the Drive Apis in the list. Select the scopes related to drive files and then scroll to the bottom of the page and select the “Update” button.

![image](https://user-images.githubusercontent.com/4947747/222134026-4eed4473-4ca7-4155-adf3-25986347d2db.png)
![image](https://user-images.githubusercontent.com/4947747/222134164-afea3fc5-bc8c-4b95-b23e-1fa6ec24ad3e.png)

**10.** **IMPORTANT:** In the next screen, select “ADD USERS”. **These are the users that you want the ezremote-client app that will be allowed to access in Google Drive.** After adding the Users, select “SAVE AND CONTINUE”.

![image](https://user-images.githubusercontent.com/4947747/222135078-ce32dfdb-2142-4f20-81ef-401a98d8b12c.png)

**11.** After previous step. This completes the “OAuth consent screen” configuration.

**12.** Next, we need to create a “OAuth client Id”. After completion of this config, you will need the client_id and client_secret values updated in the “ezRemote Client” app.

![image](https://user-images.githubusercontent.com/4947747/222135891-6ad301c0-de0b-42ce-8891-f2bdec5acb7d.png)

**13.**	On next screen select “Desktop Application” for the “Application Type” and “ezRemote Client” for the “Application Name”. And then select “CREATE”. 

![image](https://user-images.githubusercontent.com/4947747/222136162-64130dda-c8e0-448e-bb45-5502c0dd9d08.png)

**14.** Next page should generate a “client_id” and a “client_secret”. Copy those value somewhere or download the json file which contains the information. You will need those 2 field updated in the PS4 ezRemote Client application.

![image](https://user-images.githubusercontent.com/4947747/222136634-4b19ee80-1f52-4f8d-9210-850c8dd57194.png)

**15.** In the ezRemote client app. Go to the settings and update the client_id and secret. And in any of the Sites. Enter "https://drive.google.com" in the Server field and your Google email address in the username.

![image](https://user-images.githubusercontent.com/4947747/222139260-63d14eb9-9fa5-436b-9f9c-7c5a7e9d44cf.png)

**16.** If everything is setup correctly, you will be taking to the PS4 browser to login to your Drive and grant permission to the application.

![image](https://user-images.githubusercontent.com/4947747/222338127-6939196a-7281-4181-8a2b-afa14b04ae8b.png)
![image](https://user-images.githubusercontent.com/4947747/222338370-e6337158-b652-402b-a5c4-babfef5ef6bd.png)

**17.** For this warning screen it is safe to continue, reason is that I'm running an internal https server that is using a self signed certificate and not a public signing certificate. Also the https server is bound to the localhost or "127.0.0.1" IP which is only accessible from within the PS4 only. It can't be reached even from your PC/laptop in the same network. **This is required so that ezRemote Client is able to receive the "Authentication Token" sent by Google**.
![image](https://user-images.githubusercontent.com/4947747/222880705-81d208d9-dfc8-4f2d-808c-9cc434c24f3b.png)
**18.** If successfully logged in, you should see the following screen with the message **"Login Success. You may close the browser and return to the application"**
![image](https://user-images.githubusercontent.com/4947747/222881088-62b62f9b-29db-409f-a1bf-d1da6d1a46d7.png)





