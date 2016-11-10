Follow the below steps to start development on this project

## Prerequisite
* [Nodejs](https://nodejs.org/) 4.x with npm - latest
* [MongoDB](https://www.mongodb.com/) Community Server version - 3.2.x - latest

## Clone the code
* Create file `config.db.js` under Git root folder with your local MongoDB connect URL as below
```
module.exports = {
    // this file is supposed to be overwritten in production environment
    host : "localhost",
    user : "admin",
    pass : "pass"
};
```
* Run below commands under the Git root folder
```
npm install
bower install
grunt
```

## Production model
TODO