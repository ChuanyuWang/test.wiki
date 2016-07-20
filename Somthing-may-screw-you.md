### Input type supported on iOS device
Input control has some special value which is supported by Apple on iOS, refer to [link](https://developer.apple.com/library/safari/documentation/AppleApplications/Reference/SafariHTMLRef/Articles/InputTypes.html).  
Standard of input element, refer to [link](https://developers.whatwg.org/the-input-element.html)

### How to enable the port 80 on CentOS 7.x
`setcap CAP_NET_BIND_SERVICE+eip /usr/bin/node`  
to make node process listen port < 1024 for normal user on Linux, refer to  [link](http://stackoverflow.com/questions/413807/is-there-a-way-for-non-root-processes-to-bind-to-privileged-ports-1024-on-l/414258#414258)

### How to fix the 404 error of `GET /apple-touch-icon.png` on iOS
When adding a shortcut on home screen it may cause this error, more refer to [link](https://developer.apple.com/library/ios/documentation/AppleApplications/Reference/SafariWebContent/ConfiguringWebApplications/ConfiguringWebApplications.html)