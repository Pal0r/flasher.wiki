## Install dependencies
`npm i`  

Note: Flasher also requires nodemon and foreman. I'd recommend their use globally.  
`npm install -g nodemon foreman`  

## Create an MLab mongodb  
Go to [their site](https://mlab.com). Create an account. Then add your db user and db pass as MONGODB_USER and MONGODB_PASSWORD to a .env file at the project root.  This can also be run locally if you have mongod installed and running. For that method, change the `database` entry at config.main to whatever you have mongo running on.  

## Running Flasher
`npm run start-dev`

## Testing 
`npm run test`  
With coverage:  
`npm run testc`  
With coverage and watch:  
`npm run testwc`  
With watch:  
`npm run testw`