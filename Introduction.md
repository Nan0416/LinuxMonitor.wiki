# LinuxMonitor
LinuxMonitor is a web based linux monitoring application. (_This application is developed as Gatech CS6235 class project._)
* Multi-target monitoring. Allow monitoring multiple targets at the same time. Good at today's cloud environments.
* Real-time monitoring. Utilize `WebSocket` as the communication bridge between the frontend and backend. It allows a real-time monitoring with less network traffic and other performance cost.


## How to use
LinuxMonitor involves three parts
* Frontend User Interface
* Central Server
* Backend Metrics Report

The `Frontend User Interface`, which can be accessed at `http://monitor.sousys.com`, is a web application that allows user to manage and monitor target machines. Go to `http://monitor.sousys.com`, you will need to register an account in order to use this application. Currently, the website is hosted without HTTPS enabled, so your browser may warn you about this issue. If you worry about security, I provide a public account `username: public`, `password: Hello12345` for you to explore this application. Once login, go to the `Target` page to add your targets.

The `Central Server` is the server that stores all user's information and manages websocket. As a user, you don't need to care about this part.

You will need to download and run the `Backend Metrics Report` at the Linux machine that you want to monitor. The backend is developed with Node.js so make sure Node.js is installed before doing the following.

    git clone https://github.com/Nan0416/LinuxMonitor.git
    cd backend
    npm install -s
    node index.js -n TARGET_NAME -p PORT_NUMBER

The `TARGET_NAME` and `PORT_NUMBER` must be same as you specify at the web panel.