**WARNING: For Office 365 users: An Admin MUST EXIST in order to get authorization code!**

Since Microsoft's documentations are just...... not made for human beings, you probably want to follow this instruction.


# OneDrive Personal

This is quite easy.

1. Go to https://apps.dev.microsoft.com/ , login.

![Onedrive Apps Login](https://i.imgur.com/LEDJmlP.png)

2. Add an app, make a name and continue.

![](https://i.imgur.com/gX5rn2V.png)

3. The "Application Id" is the "client_id_normal" in static.py.

![](https://i.imgur.com/yUTqmzQ.png)

4. Create a password. This is the "client_secret_normal".


![](https://i.imgur.com/oXOpR4V.png)

5. Add web platform.

![](https://i.imgur.com/O7mwTk0.png)

Set the "redirect_uri" to the URL you like. You can still use https://od.cnbeining.com , or just fork  [https://github.com/cnbeining/onedrivecmd/tree/gh-pages](that branch) and make your own URL.

6. Add Application permissions.

![](https://i.imgur.com/IEMsK5T.png)

Now you are all set.

# Onedrive Business(Office 365)

This is f**king tricky, for I spent a whole day trying to squeeze a way between the documentations, 4 control panels, 4 API endpoints and 3 different SDKs. (One is not even importable!)

0. Make sure you have one of the following:

- An MSDN subscription
- An existing Office 365 subscription
- Free trial
- annual developer subscription for $99.00 per year

and you are the admin of the group.

1. Sign up a Azure account at https://account.windowsazure.com/SignUp . You do not need to have a credit card.

2. Login to the portal at https://portal.azure.com/ .

3. Fine Azure AD.

![](https://i.imgur.com/VHzwB8L.png)

4. Create an application.

![](https://i.imgur.com/k7hKzBy.png)

5. Add an application.

![](https://i.imgur.com/vyOWkld.png)

6. Add some permissions:

![](https://i.imgur.com/soUWL91.png)

![](https://i.imgur.com/W5jBOAJ.png)

![](https://i.imgur.com/TqVDFil.png)

7. Create secret key.

![](https://i.imgur.com/GXMeoNS.png)

Change the values in ```static.py``` .

Now you can login with Office 365 accounts.