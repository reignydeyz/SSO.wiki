# Use case

![alt text](assets/USECASE.jpg "Use case")

### Root user
- System-generated application named `root` and **should be untouched**
- The application wherein assigned users will become **Administrator**

### Root user 
- Administrator

### App
- The **application** created by the **Admininistrator**
- The client that will be using the SSO

# Workflow

![alt text](assets/WORKFLOW.jpg "Use case")

Here’s how the process looks like:

**Step 1**: The user navigates to the website they want access to

**Step 2**: As part of a request to verify the user, the app provides the SSO system a token containing some user information, such as the email address.

**Step 3**: Before granting access to the app, the SSO determines whether the user has already been authenticated. If not, a log-in screen will be launched.

**Step 4**: When the SSO confirms the provided credentials, it returns a token to the app, indicating that the authentication was successful.

**Step 5**: The app receives this token through the user’s browser.

**Step 6**: The token received by the app is validated based on the trust relationship established during the initial configuration between the app and SSO.

**Step 7**: The user gets access to the app.

# Screens

![alt text](assets/SCREEN01.jpg "Screen 01")
![alt text](assets/SCREEN02.jpg "Screen 02")
![alt text](assets/SCREEN03.jpg "Screen 03")
![alt text](assets/SCREEN04.jpg "Screen 04")
![alt text](assets/SCREEN05.jpg "Screen 05")