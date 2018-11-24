# LinuxMonitor
LinuxMonitor is a web based linux monitoring application. 
* Multi-target monitoring: 
* Real-time monitoring:


## How to use
LinuxMonitor involves three parts
* Frontend User Interface
* Central Server
* Backend Metrics Report

The `Frontend User Interface`, which can be accessed at `http://monitor.sousys.com`, is a web application that allows user to manage and monitor target machines. Go to `http://monitor.sousys.com`, you will need to register an account in order to use this application. Currently, the website is hosted without HTTPS enabled, so your browser may warn you about this issue. If you worry about security, I provide a public account `username: public`, `password: Hello12345` for you to explore this application. 

The `Central Server` is the server that stores all user's information and manages websocket. As a user, you don't need to care about this part.

You will need to download and run the `Backend Metrics Report` at the Linux machine that you want to monitor. 

`git clone https://github.com/Nan0416/LinuxMonitor.git
 cd backend
 npm install -s
 node index.js -n YOUR_TARGET_NAME -p PORT_NUMBER
`