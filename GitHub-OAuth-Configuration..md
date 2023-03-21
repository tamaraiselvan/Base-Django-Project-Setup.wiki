**Welcome to the Base Django project Setup wiki!**

In this wiki, we are going to see about the configuration needed to send out email in the project.

**Note:** To do this configuration, that GitHub account.

**Step 1:** Go to your GitHub Settings.<br>
**Step 2:** Go to Developer Settings.<br>
**Step 3:** Go to OAuth Application under Developer Settings
.<br>
**Step 4:** Click Create OAuth App.<br>
**Step 5:** Enter the following:<br><br>


**Enter Application Name:** < Application name ><br>
**Homepage URL:** < Home page URL ><br>
**Authorization callback URL:** http://localhost:8000/social-auth/complete/github/<br>

**Step 6:** Click **Register Application**.<br>
**Step 7:** Click Generate a new client secret.<br>
**Step 8:** Copy Client ID & Client secret.<br>
**Step 9:** Go to Settings.py and navigate to GitHub Authentication Keys. Type details as follows:<br>

``SOCIAL_AUTH_GITHUB_KEY = < Paste client ID >``
``SOCIAL_AUTH_GITHUB_SECRET = < Paste client Secret >``

Note: Once after completing these Steps, You will Able to log in to your account with GitHub account. Open website in http://localhost:8000/.