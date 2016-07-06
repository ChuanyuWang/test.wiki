# test 1
app.js with invalid grammar  

`forever start -o logs/out.log -e logs/err.log app.js`  
* err.log is created automatically after delete
* err.log is overwriten every time
* `~\.forever\moFa.log` has the same content with `err.log`
* `out.log` is empty and created automatically after delete
* If logs folder is not created, then neither `err.og` nor `out.log` is generated. And no warn or error about missing logs folder