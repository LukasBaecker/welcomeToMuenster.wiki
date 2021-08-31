Welcome to the Moin Münster wiki!
Here you find tutorials on how to add or edit the content of the application.

## Updating the github page
Regarding the fact that the application currently runs on github pages it is easy for you to change your forked version of the application, push your changes into the repository and update the github page. If you ever would like to get your changes into your live github page you have to type following two npm commands after you have pushed your changes into the repository:

`npm run predeploy`

and then

`npm run deploy`

Then everything should be updated and you should see the webside at **https://YOUR_USERNAME.github.io/REPOSITORY_NAME_CASESENSITIVE/**