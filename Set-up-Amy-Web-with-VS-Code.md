# Prerequisites

1. [Install node.js in Windows](https://nodejs.org/en/) - just run the installer and restart your computer   
   1.1 For Linux users its strongly recommended to use the [nvm install script](https://github.com/creationix/nvm)
2. [Install](https://code.visualstudio.com/download) and open Visual Studio Code
3. [Install @angular/cli](https://cli.angular.io/) `npm i -g @angular/cli` OR `yarn global add @angular/cli`  

# Run the project  
1. Clone this project in your desired directory and add the folder to your VS Code workspace
2. Run `npm install`
3. Run the projekt with `ng serve ` inside the directory containing the Amy-Web project
4. Open `http://localhost:4200/` inside the Browser of your choice and your good to go!

# Set up communication with [amy](https://github.com/AmyAssist/Amy)
`!!deprecated!!`
Change the allowed origin [here](https://github.com/AmyAssist/Amy/blob/dev/http-server/src/main/java/de/unistuttgart/iaas/amyassist/amy/httpserver/cors/CORSFilter.java#L52) to `http://localhost:4200`
