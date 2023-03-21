**Welcome to the Base Django project Setup wiki!**

In this wiki, we are going to see about the configuration needed to Log in with Google in the project. I am using GCP (Google Cloud Platform), for the configuration.

**Note:** TO do this configuration that Gmail account should be having access to the GCP console

**Step 1:** Go to your [Manage Google account](https://console.cloud.google.com/) Google Cloud Console. <br>
**Step 2:** Press **/** in your keyboard and type create project in the search bar. Click **Create Project**. <br>
**Step 3:** Enter Project name and click create. <br>
**Step 4:** Navigate to **Api's & Services** Section. <br>
**Step 5:** Under **Api's & Services**, navigate to **OAuth Consent screen** in the sidebar. <br>
**Step 6:** Click External, and click create. Enter the details as follows:<br>


**Enter App Name:** < Your app name ><br>
**User Supported Email:** < Select the Email address ><br>
Fill **Email** under developer contact information : < your Email address ><br>

**Note:** Other fields are optional.<br>

**Step 7:** Click next ⇾ Next ⇾ After completion, click back to dashboard.<br>
**Step 8:** Under **Api's & Services**, navigate to **Credentials** in the sidebar. <br>
**Step 9:** Click on New **Credentials** and click on **OAuth Client ID**<br>
**Step 10:** Select **Application type** as: **Web Application**, and Enter the details as follows:<br><br>

Under authorized JavaScript Origins, add 2 request URL:<br>

**URIs 1:** http://localhost:8000<br>
**URIs 2:** http://127.0.0.1:8000<br><br>

Under authorized Redirect URIs, add 2 request URL:<br>

**URIs 1:** http://localhost:8000/social-auth/complete/google-oauth2/<br>
**URIs 2:** http://127.0.0.1:8000/social-auth/complete/google-oauth2/<br>

![image](https://user-images.githubusercontent.com/69187725/226495137-3b10f8ea-5db8-4469-b58d-d7aaed32debd.png)

**Step 11:** Click Save.<br>
**Step 12:** It will show a Client ID & Client Secret. Copy to your clipboard.<br>
**Step 13:** Go to Settings.py and navigate to Google Authentication Keys. Type details as follows: <br>

``SOCIAL_AUTH_GOOGLE_OAUTH2_KEY = < Paste your Client ID >``
``SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET = < Paste your Client secret >``

**Note:** Once after completing these Steps, You will Able to log in to your account with Gmail account. Open website in http://localhost:8000 (recommended).