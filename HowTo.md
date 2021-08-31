Welcome to the Moin Münster wiki!
Here you find tutorials on how to add or edit the content of the application.

## Updating Github Page

YOU HAVE TO DO THIS AFTER YOUR CHANGES TO GET THE CAHNGES INTO THE LIVE VIEWABLE GITHUB PAGE FOR THE STUDENTS!

Regarding the fact that the application currently runs on github pages it is easy for you to change your forked version of the application, push your changes into the repository and update the github page. If you ever would like to get your changes into your live github page you have to type following two npm commands after you have pushed your changes into the repository:

`npm run predeploy`

and then

`npm run deploy`

Then everything should be updated and you should see the webside at **https://YOUR_USERNAME.github.io/REPOSITORY_NAME_CASESENSITIVE/**

## Text Updating
If you would like to update a text you first need to find this text inside the source code. Rerarding the fact, that this is a react application, you will find all the source code under the following folder

`/src/components`

Here you can see some jsx files that have names related to the sections of the app. Now you just need to find the right file and inside this the text you would like to change. 

You will always find a statement like this

`{language==="german" ? DO_SOMETHING : DO_SOMETHING_ELSE}`

which means that the app is checking if the user is looking at the german page = the Bachelor page or else the english page = Master page. The statement is sometime turned around (asking for language === "englisch") and sometimes got a nested if else clause first checking for the one and then for the other language. I did that for future languages, which I then stopped because it is not necessary.