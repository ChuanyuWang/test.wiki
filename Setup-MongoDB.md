### How to install MongoDB on Windows
Download Community version

Install MongoDB as service on Windows, refer to [Start MongoDB Community Edition as a Windows Service](https://docs.mongodb.com/v3.6/tutorial/install-mongodb-on-windows/#start-mdb-edition-as-a-windows-service)

Enable authorization in `mongod.cfg` file
```
systemLog:
  destination: "file"
  path: "c:\\data\\log\\mongod.log"
storage:
  dbPath: "c:\\data\\db"
security:
  authorization: "enabled"
```
execute `mongo` to create admin user. It's better to create another user to read and write database
```
use admin
db.createUser(
  {
    user: "admin",
    pwd: "pass",
    roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
  }
)
exit
```
**Remember to exit** and re-login with `admin` again before next operations.
```
use admin
db.auth("admin", "pass")
db.grantRolesToUser(
    "admin",
    [
      { role: "readWrite", db: "config" },
      { role: "readWriteAnyDatabase", db: "admin" }
    ]
)
```
### How to backup MongoDB
$mongodump -h <host> -d <database> -u <user> -p <password> -o <path> --authenticationDatabase admin