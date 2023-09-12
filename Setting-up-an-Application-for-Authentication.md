Entra ID requires that an application be created to permit authentication.

1. To configure this application, go to your portal and choose _App registrations_ from the left hand pane.
2. Click _Add registration_ to create a new app.
3. Give the app a name, such as 'SUSE login'.
4. Set the _Redirect URI_ to _Public client/native_ and the url to `http://localhost`.
5. Click _Register_

Next you need to permit authentication.

1. Open the new registered app, by going to _App registrations_ and selecting the app you just created.
2. In the left pane under _Manage_ select _Authentication_.
3. Set _Allow public client flows_ to _Yes_.