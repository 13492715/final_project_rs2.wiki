## PROJECT WEEK 1: 18/05/2020 - 24/05/2020 (COURSE WEEK 7)
### 18/05/2020, MONDAY
1. I started working on Training the Weights for YOLO Object Detector to detect the AR Tag, which is used to stop the Duckiebot when the AR Tag is detected.

2. I revisited the topics produced by the YOLO Object Detector.

3. I decided on using _**darknet_ros/found_object**_ or _**darknet_ros/detection_image**_ since these we the topics that gave an integer or an image as a value.

4. I was unable to use _**darknet_ros/detection_image**_ as there was an encoder mismatch while using it in the image_callback() function. So I proceeded by using _**darknet_ros/found_object**_ and stopping the Duckiebot when the ObjectCount was more than 0. This case was more comfortable in my case, as I was detecting only one object.

5. Stopping the Duckiebot was successful by setting the /cmd_vel to '0' when it detects the AR Tag. This specific task fulfils the 50% assessment criteria of the entire project as per the Learning Contract.

6. I made the necessary preparations, such as the presentation and the Weekly Plan for the project to progress further into completion. Also created a Git Repository with the Trained Weights for the lecturer's reference and grading.

### 19/05/2020, TUESDAY
1. The Project Sprint presentation was completed successfully.

2. The suggested changes were made to the Presentation.

3. The weights were retrained to decrease the average loss for better detection.

4. Duckietown Mats were collected to create the Custom Duckietown.

### 20/05/2020, WEDNESDAY
1. Changes to the new _**duckeibot_lane_follower**_ were made to detect the blue tape.

2. A few changes to the threshold were made to reduce the lag between the Duckiebot Camera and my system.

3. Experimenting with the Duckiebot still goes on to figure out the necessary action that may be implemented to the project.

### 21/05/2020, THURSDAY
1. A Project Help session was conducted to aid us in the hindrances that we have faced so far in the project.

2. I was suggested to use _**ar_tracker_alvar**_ package for the AR Tag detection as this package uses AR Tracking and Pose Determination while simultaneously detecting the tag.

3. I tried using this package by changing the subscriber topic to _**/duckiebot/camera_node/image/rect**_ in the _**ar_tracker_alvar**_ launch file **pr2_indiv.launch**.