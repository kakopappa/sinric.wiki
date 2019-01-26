How to use Google Home

**Zoom if you cannot read 👓 **

1. Create a Sinric.com account if you do not have one already

2. Go to [https://console.actions.google.com/](https://console.actions.google.com/)

![Sinric Google Home Step 1](https://github.com/kakopappa/sinric/blob/master/google_home_images/step1.png)

3. Click Add

4. Name the project **Sinric**

![Sinric Step 4](https://github.com/kakopappa/sinric/blob/master/google_home_images/step2.png)

5. Takes few seconds to create the project

![Sinric Step 5](https://github.com/kakopappa/sinric/blob/master/google_home_images/step3.png)

6. Now you are on the home screen. Click **Home Control**

![Sinric Step 6](https://github.com/kakopappa/sinric/blob/master/google_home_images/step4.png)

7. Click **Home Control**

![Sinric Step 6](https://github.com/kakopappa/sinric/blob/master/google_home_images/step5.png)

8. Click **Name your Smart Home Action**

![Sinric Step 6](https://github.com/kakopappa/sinric/blob/master/google_home_images/step6-1.png)

9. Name it **Sinric**. (or whatever you want to call it) Click Save (upper right)
![Sinric Step 6](https://github.com/kakopappa/sinric/blob/master/google_home_images/step7.png)

10. Click "Setup Account Linking"
![Sinric Step 6](https://github.com/kakopappa/sinric/blob/master/google_home_images/step6-2.png)

11. Select **No**
![Sinric Step 6](https://github.com/kakopappa/sinric/blob/master/google_home_images/step8.png)

12. Select **OAuth** and **Autherization Code**
![Sinric Step 6](https://github.com/kakopappa/sinric/blob/master/google_home_images/step9.png)

13. Copy **Client ID** and **Client Secret** from Sinric website
![Sinric Step 6](https://github.com/kakopappa/sinric/blob/master/google_home_images/step13.png)

14. Paste it accordingly and click next
Note: If you have not generated keys already, click Generate button to generate keys
![Sinric Step 6](https://github.com/kakopappa/sinric/blob/master/google_home_images/step10.png)

Authorization URL: https://google.sinric.com/oauth

Token URL: https://google.sinric.com/token

15. Enter **user**. Click next
![Sinric Step 6](https://github.com/kakopappa/sinric/blob/master/google_home_images/step11.png)

16. Enter **test**. Click Save
![Sinric Step 16](https://github.com/kakopappa/sinric/blob/master/google_home_images/step12.png)

17. Select **Actions** under **Build** from left hand menu. Click **Add your first action**
![Sinric Step 17](https://github.com/kakopappa/sinric/blob/master/google_home_images/step14.png)

18. Enter: https://sinric.com/api/v1/googlehome/event
![Sinric Step 18](https://github.com/kakopappa/sinric/blob/master/google_home_images/step15.png)

Click Done.

19. Click Test
![Sinric Step 19](https://github.com/kakopappa/sinric/blob/master/google_home_images/step16.png)

This will deploy and now you can start testing 

20. Open your **Google Home** mobile app. If you do not have it you must install it. Click **Profile** icon. Click **More Settings** in **Assistant** tab and select  **Home Control**
![Sinric Step 20](https://github.com/kakopappa/sinric/blob/master/google_home_images/step17.png)

22. Now you should see **Sinric** (or the name of the action you entered earlier)
![Sinric Step 22](https://github.com/kakopappa/sinric/blob/master/google_home_images/step18.png)

23. Click on **Sinric**. Use your sinric.com credentials to log in.
![Sinric Step 23](https://github.com/kakopappa/sinric/blob/master/google_home_images/step19.png)

24. Click Login. Now you should be presented with link successful message.

**If you receive redirect error.** Click Done. 

"401. That’s an error. 
Your client does not have permission to the requested URL /services/auth/handoffs/auth/complete?state=[removed for security reasons]&code=GkVB27sY&return_url=comgoogleopa://settings/handoff. That’s all we know. "

Solution 1. Link again then you will see success message.

Solution 2. iOS Home Screen -> Settings -> Safari -> Tap "Clear History and Website Data" and try again.


25. Here is how to connect and control example for ESP devices.
https://github.com/kakopappa/sinric/blob/master/arduino_examples/google_home_switch_example.ino

24. **Google Home Graph.**
Every time when you add a new device or remove an existing device in Sinric, Sinric must notify the Google about the change via "Request Sync" command. For Sinric to contact Google it requires an API key from Google. 

https://developers.google.com/actions/smarthome/create-app#agentUserId go to "Request Sync" section. Complete the steps mentioned there and update Sinric's Google HomeGraph API section that is available on the homepage.

**Without this when you add or remove a device you must sync in order to see the change you made in the Google Home app** to do that

1. You must unlink the account and relink the account. 

2. You can ask Google Home to sync eg: "hey, google sync my devices"