# PROJECT JOURNAL

## PROJECT WEEK 1: 18/05/2020 - 24/05/2020 (COURSE WEEK 7)
### 18/05/2020, MONDAY
1. I started working on Training the Weights for YOLO Object Detector to detect the AR Tag, which is used to stop the Duckiebot when the AR Tag is detected.

2. I revisited the topics produced by the YOLO Object Detector.

3. I decided on using _**darknet_ros/found_object**_ or _**darknet_ros/detection_image**_ since these we the topics that gave an integer or an image as a value.

4. I was unable to use _**darknet_ros/detection_image**_ as there was an encoder mismatch while using it in the image_callback() function. So I proceeded by using _**darknet_ros/found_object**_ and stopping the Duckiebot when the ObjectCount was more than 0. This case was more comfortable in my case, as I was detecting only one object.

5. I made the necessary preparations, such as the presentation and the Weekly Plan for the project to progress further into completion. Also created a Git Repository with the Trained Weights for the lecturer's reference and grading.