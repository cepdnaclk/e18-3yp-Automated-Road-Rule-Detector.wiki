# Data flow

The overview of the data flow in our system would be, sensed and processed information sent from the hardware to the backend server and from there, as per the requests of the frontend users, data sent from the server to the application.  

The data that flows across nodes, as well as the data stored at each node is confidential. From the hardware we get the location of the driver and also the vehicle's credentials. These are sent and stored in the backend. Therefore, the communication between the hardware and the backend must definitely be encrypted. In addition to the data set from the hardware, the server stores a lot of private data of each driver. Data such as their NIC number. Therefore, the server too must be secured in order to provide user's with privacy.

The following image describes, how and what type of data flows through our system.

![Screenshot (2190)](https://user-images.githubusercontent.com/73426961/206884495-34cb3ba0-763d-4b71-ad81-ceff2b5342dc.png)

# Control Flow

The measurements we take, when the measurements should be taken and how long they should be measured for depend on certain factors. These factors together form the control flow of our system. 

In order to detect, very accurately, the crossing of road lines by a vehicle, we will be processing video footage of the road in real time on the micro processor. However, video footage will not be captured (recorded) and stored until a vehicle crosses a line. Thus, apart from processing the video, all other actions taken by the system will be done after a line cross is detected. 

Once a line cross is detected, the location, video footage and the distance to an incoming vehicle on the other lane will be measured. Using required parameters, a p factor as defined below will be calculated on the hardware itself. We then will send all information to the backend for permanent storing. 

**P = (w1 * type of line crossed) + (w2 * distance to an incoming vehicle)**

The communication between the backend and the frontend will happen based on the application user's requests. 

The following image describes the from of control in the system.

![Screenshot (2191)](https://user-images.githubusercontent.com/73426961/206884919-3b284042-9195-4a9a-8790-7f6b31a89666.png)

