## PROJECT WEEK 2: 25/05/2020 - 31/05/2020 (COURSE WEEK 8)
### 25/05/2020, MONDAY
1. Received an announcement on Peer Teaching on 26/05/2020.

2. Continued to work on the _**ar_tracker_alvar**_. There is an issue with the package subscribing to the Duckiebot Camera and been trying to rectify this issue.

3. Tried integrating my OV7606 Camera Module with the _**ar_tracker_alvar**_ to check if the package is functioning correctly. This method proved that the package was working correctly and there is an issue with it subscribing to the Duckiebot camera.

4. Necessary preparations for the Peer Teaching were made, such as making a presentation and providing a tutorial of the project that have similar ideologies as my project.

5. The following projects were considered as an inspiration to proceed further into my project:

* ROBOTIS 3 33 – Parking using Reflective tape.
 Git Repository: https://github.com/ROBOTIS-GIT/turtlebot3_applications.git/

* Zhicheng Yu – Lane Following and Parking.
 Git Repository: https://github.com/dekucheng/turtlebot3-self-parking.git/ 

* ROBOTIS 3 44 – Parking using Raspberry Pi Camera.
Git Repository: https://github.com/ROBOTIS-GIT/turtlebot3_applications.git/

### 26/05/2020, TUESDAY
1. The Peer Teaching was completed by noon, and I decided to proceed further into working on the lane_follower code while subscribing to the _**darknet_ros/BoundingBoxes**_.

2. The feedback given regarding the Peer Teaching were kept in mind while proceeding towards the completion of the project. All suggestions were taken into consideration.

3. I tried subscribing to  _**darknet_ros/BoundingBoxes**_ and access the message "Class" to differentiate between the classes to perform the actions accordingly. But there was an encoder mismatch as it said there was no message called Class.

4. I created a roadmap from the start to the finish of the project in terms of what to subscribe and matched the results with each other to identify the suitable path for project completion.

ROADMAP:

Duckiebot Camera (duckiebot/camera_node/image/rect) ------> YOLO Object Detector (darknet_ros/BoundingBoxes) ------> Lane Follower (lane_follower.py)

### 27/05/2020, WEDNESDAY
1. I started working with Aman Sangram Singh and Yash Bhambhani as we were sort on space and resources. This also helped me to brainstorm ideas that could solve certain issues with the project.

2. We tried to figure out the issue with unable to extract the message Class. Aman requested help from our Lecturer, and we got a solution that helped in solving this issue.

3. By calling the first array of the _**darknet_ros/BoundingBoxes**_, we were able to access the Class message of this topic.

4. Received an announcement regarding a 15 minute Project Help session for 28/05/2020.

### 28/05/2020, THURSDAY
1. During the Project Help session, I told Brenton (our Tutor) regarding the problems I faced with using _**ar_tracker_alvar**_ and the persisting lag issue. He recommended that we use a standalone WiFi Router if possible to check if the lag was due to the Network COnnection or with the Duckiebot image topic.

2. I ordered a standalone WiFi Router for reducing the lag and to make sure that the Duckiebot performs lane following and object detection without any problems.

3. Proceeded to make a loop that would detect the AR Tag and turn to detect the Duck and recognise it as an available/occupied parking space.

### 29/05/2020, FRIDAY
1. Received the WiFi Router nad connected the DUckiebot to it and inspected the lag issues which were identified.

2. Upon checking the Duckiebot, the lag was reduced, and the Duckiebot performed the lane following and object detection with a 2-second delay which was better than the existent 5-8 second delay.

3. Preceded further to work on the **lane_following** code.