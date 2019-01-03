
***
Angular Version `angular-cli.json` vs `angular.json`

Angular CLI v1.x uses the .angular-cli.json or angular-cli.json file;
Angular CLI v6.x uses the .angular.json or angular.json file.


***
Running `yarn `by itself is similar to `npm install`. 
It’ll read your `package.json` file and add the packages to `node_modules` as needed.

For example, (PowerShell)

`PS C:\Users\myuser\MyProjects\angular>` `yarn`


***
Use Yarn Package Manager in your angualar CLI

# Initial Setup

Open your powershell in windows or terminal in your mac
`and type`
`yarn --version`

For eg. in powershell

`PS C:\Users\myuser\MyProjects\angular>` `yarn --version`

1.12.3

***

Few things to understand about yarn and npm cli commands:

npm: `run `command is mandatory to execute user defined scripts.
yarn: `run` command is not mandatory to execute user defined scripts.

start command is not a user defined script name, so you may not need to specify run command to execute it.

So, all the below commands work similar!

`npm start`

`npm run start`

`yarn start`


`yarn run start`

If you have a user defined script named 'app':

`npm app (Does not work!)`

`npm run app (Works!)`

`yarn app (Works!)`

`yarn run app (Works!)`

Note: By default start runs node server.js in case not explicitly defined.

For detail check it out [here](https://yarnpkg.com/lang/en/docs/cli/run/).
***
