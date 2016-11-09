### Input type supported on iOS device
Input control has some special value which is supported by Apple on iOS, refer to [link](https://developer.apple.com/library/safari/documentation/AppleApplications/Reference/SafariHTMLRef/Articles/InputTypes.html).  
Standard of input element, refer to [link](https://developers.whatwg.org/the-input-element.html)

### How to enable the port 80 on CentOS 7.x
`setcap CAP_NET_BIND_SERVICE+eip /usr/bin/node`  
to make node process listen port < 1024 for normal user on Linux, refer to  [link](http://stackoverflow.com/questions/413807/is-there-a-way-for-non-root-processes-to-bind-to-privileged-ports-1024-on-l/414258#414258)

### How to fix the 404 error of `GET /apple-touch-icon.png` on iOS
When adding a shortcut on home screen it may cause this error, more refer to [link](https://developer.apple.com/library/ios/documentation/AppleApplications/Reference/SafariWebContent/ConfiguringWebApplications/ConfiguringWebApplications.html)

### How to query documents where array size is greater than 1
In mongoDB, `$size` does not accept a range of value. See [link](http://docs.mongodb.org/manual/reference/operator/query/size/).  
Here is some work around, refer to [link](http://stackoverflow.com/questions/7811163/query-for-documents-where-array-size-is-greater-than-1)  
```
> db.test.save({})
> db.test.save({name: []})
> db.test.save({name: ['George']})
> db.test.save({name: ['George', 'Raymond']})
> db.test.save({name: ['George', 'Raymond', 'Richard']})
> db.test.save({name: ['George', 'Raymond', 'Richard', 'Martin']})
> db.test.find({$nor: [{name: {$exists: false}}, {name: {$size: 0}}, {name: {$size: 1}}]})
{ "_id" : ObjectId("511907e3fb13145a3d2e225b"), "name" : [ "George", "Raymond" ] }
{ "_id" : ObjectId("511907e3fb13145a3d2e225c"), "name" : [ "George", "Raymond", "Richard" ] }
{ "_id" : ObjectId("511907e3fb13145a3d2e225d"), "name" : [ "George", "Raymond", "Richard", "Martin" ] }
>
```

### How to backup MongoDB
`$mongodump -h <host> -d <database> -u <user> -p <password> -o <path> --authenticationDatabase admin`

### How to run mongostat
* [Create a Role to Run mongostat](https://docs.mongodb.com/manual/tutorial/manage-users-and-roles/#create-a-role-to-run-mongostat) as below
```
use admin
db.createRole(
   {
     role: "mongostatRole",
     privileges: [
       { resource: { cluster: true }, actions: [ "serverStatus" ] }
     ],
     roles: []
   }
)
```
* Grant a user with above role
```
use admin
db.grantRolesToUser(
    "dbUser",
    [
      { role: "mongostatRole", db: "admin" }
    ]
)
```
* Run `mongostat` with above user
`$mongostat -uh<host> -d <database> -u <user> -p <password> --authenticationDatabase admin`