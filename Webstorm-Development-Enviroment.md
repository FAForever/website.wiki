# Setting up Webstorm Live-Dev-Server

## Prerequisites

- The Latest LTS Version of Node.js which you can find [here](https://nodejs.org/en)

- WebStorm is free for 30 days but then does require a licence. If you are a student you can apply for a student licence which is free. The download for WebStorm is [here](https://www.jetbrains.com/webstorm/download/#section=windows)


## Setup Guide

1 - Open up Webstorm and click `Open from VCS` in the top right-hand side

![Imgur](https://imgur.com/cCEOMJO.png)

2 - In the Version Control Panel you want to have select Repository URL and version control is set to `Git`

![Imgur](https://imgur.com/ff9E0IV.png)

3 - To get the Repository URL you need to go [here](https://github.com/FAForever/website) and click on the Code button and select `HTTPS` and copy the URL it gives you

![Imgur](https://imgur.com/IfmYDh4.png)

4 - You want to Paste in the URL you just copied into the URL Field and the Directory can be set to where you want to store the Website files. Once you have done this and click the `Clone` button in the bottom right

![Imgur](https://imgur.com/8AZR8l0.png)

5 - Once the repository is cloned you should see an overview with various instructions, as shown in the image below.

![Imgur](https://imgur.com/aKcDbLc.png)

6 - On the first Initial load in the bottom right you should receive a popup about installing dependencies. Click `Run 'yarn install'`

![Imgur](https://imgur.com/nbxQPQq.png)

7 - You should now see the dependencies being installed and will tell you once it is done.

![Imgur](https://imgur.com/LMaasqi.png)

8 - In the Terminal which you can find along the bottom left of Webstorm you want to run the following command.

```
node_modules/.bin/grunt prod
```

This compiles the SASS and JavaScript files. This **must** be run every time you change any SASS or JS.

![Imgur](https://imgur.com/PmEf70r.png)

9 - When you run the command you should see the following and should go back to you being able to type in the terminal again once completed.

![Imgur](https://imgur.com/K0r0LWR.png)

10 - The Second Command you need to type into the Terminal is
```
cp .env.example .env
```
This file holds all the timing and links for APIs

![Imgur](https://imgur.com/zbyGnYo.png)

11 - When you run the command it will look like nothing has happened and will just go to the next line in the terminal. What has just happened is that we have just copied over all the settings for the APIs that were used to the default file. Otherwise, if we don't do this you will get a 403 error with the APIs requesting too often.

![Imgur](https://imgur.com/o9tJ8FV.png)

12 - Next we need to set up the Configuration for the Live-Server Part. In the top right, it should say `Add Configuration` click on this to open up the Configuration Panel.

![Imgur](https://imgur.com/hXNZr84.png)

13 - You should now be in the following Configuration panel. Now click the `+` in the top left of the panel.

![Imgur](https://imgur.com/1rPwgg4.png)

14 - Here we now have a long list of Configuration types we can use for the FAF Website we need the one called `Node.js`.

![Imgur](https://imgur.com/t0k4njh.png)

15 - When you have selected the Node.js Configuration we need to set the JavaScript File to `express.js`. Once you have done that hit 'Apply' and 'OK'

![Imgur](https://imgur.com/G13YFX0.png)

16 - Now that the configuration has been set hit the `Play` button next to where we set the server Configuration.

![Imgur](https://imgur.com/0Guco75.png)

17 - Once you have hit play, you should start to get some information like this in the log this is fine just means we don't have access to the developer API to get the information it's after.

![Imgur](https://imgur.com/vZ3Ec01.png)

18 - Now if you go to your browser and type in localhost:3000 this should now show the website running from Webstorm 

![Imgur](https://imgur.com/3jjgIH7.png)