Follow the below steps to start development on this project

## Prerequisite
* [Nodejs](https://nodejs.org/) 10.x with npm - latest
* [MongoDB](https://www.mongodb.com/) Community Server version - 3.6.x - latest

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
npm install --registry=https://registry.npm.taobao.org
bower install
npm run dev
```

## Production model
npm run build

## Route hierarchy
```
index
|-- /
|-- /login
|-- /logout
|-- /api
|-- /admin
|-- /bqsq
|-- /mygirl
|-- /t/:tenant
    |-- /booking
    |-- /course
        |-- /
        |-- /:courseID
    |-- base
        |-- /home
        |-- /class/:classID
        |-- /member
        |-- /member/:memberID
        |-- /opportunity
        |-- /statistics
        |-- /setting
        |-- /mybooking
        |-- /myreadbooks
        |-- /trial
```