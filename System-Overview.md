# Data flow

The overview of the data flow in our system would be, sensed and processed information sent from the hardware to the backend server and from there, as per the requests of the frontend users, data sent from the server to the application.  

The data that flows across nodes, as well as the data stored at each node is confidential. From the hardware we get the location of the driver and also the vehicle's credentials. These are sent and stored in the backend. Therefore, the communication between the hardware and the backend must definitely be encrypted. In addition to the data set from the hardware, the server stores a lot of private data of each driver. Data such as their NIC number. Therefore, the server too must be secured in order to provide user's with privacy.

The following image describes, how and what type of data flows through our system.

![Screenshot (2190)](https://user-images.githubusercontent.com/73426961/206884495-34cb3ba0-763d-4b71-ad81-ceff2b5342dc.png)
