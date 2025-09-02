Welcome back! In our [previous chapter](05_localization___navigation_logic_.md), we learned how the robot's "brain" combines information like wheel movements (odometry) and recognized landmarks to figure out where it is (Localization) and plan how to reach its destination while avoiding obstacles (Navigation).

But how does the robot actually *see* those landmarks it needs for localization? It doesn't have eyes like we do! It uses a camera.

### The Problem: The Robot Needs to See and Understand

Imagine walking into a building you've never been in before. You look for signs ("Room 101", "Exit", "Stairs") or perhaps color-coded areas to figure out where things are or confirm you're on the right track. Our robot needs to do something similar.

Its localization system relies on recognizing specific visual cues in the environment – things that mark known locations or help it orient itself. These visual cues are our **landmarks**. They could be text labels (like room numbers on doors) or distinctive colored markers. The robot needs a way to process the images from its camera to find and identify these specific landmarks.

### The Solution: Camera + OCR and Color Detection

This is where **Landmark Perception** comes in. This part of the system uses the robot's camera to capture images and then applies computer vision techniques to "understand" what's in those images, specifically looking for our defined landmarks.

In this project, we focus on two types of visual landmarks:

1.  **Text Labels:** We use **Optical Character Recognition (OCR)** to read text from signs or room numbers in the camera feed.
2.  **Colored Markers:** We use **Color Detection** algorithms to identify specific colors in the camera feed, which can serve as simple, recognizable markers.

By using the camera along with OCR and color detection, the robot can identify known landmarks, like "Room 3" or a "Blue Box," and use this information to help the localization system confirm its position, as we discussed in [Chapter 5](05_localization___navigation_logic_.md).

### Key Concepts: The Robot's "Eyes" and "Reading/Color-Seeing" Ability

Let's break down the essential concepts:

| Concept          | What it Is                                      | How it's Used for Landmarks                             |
| :--------------- | :---------------------------------------------- | :------------------------------------------------------ |
| **Camera**       | The robot's visual sensor. Captures images.       | Provides the raw image data of the environment.         |
| **Image Topic**  | A ROS topic where the camera publishes images.    | This is where other nodes get the camera feed.          |
| **OpenCV**       | A popular computer vision library.              | Used for image processing (converting formats, etc.).   |
| **CvBridge**     | A ROS tool to convert between ROS Image messages and OpenCV images. | Needed to use OpenCV with ROS camera data.              |
| **OCR (Tesseract)** | Software that reads text from images.           | Used to read room numbers or labels from signs.         |
| **Color Detection** | Algorithms to find specific colors in an image. | Used to identify colored marker boxes.                  |
| **ROI (Region of Interest)** | A specific rectangular area within an image. | We often focus OCR/Color detection on a small area where we expect a landmark. |

### How it Works (High-Level Flow)

Here’s the basic sequence of events for landmark perception:

1.  The robot's camera captures an image.
2.  The camera driver (or simulation plugin in Gazebo, see [Chapter 3](03_robot_model___simulation_.md)) publishes this image as a ROS message on a specific topic (like `/camera/image_raw` or `/p3dx/front_camera/image_raw`).
3.  Separate ROS nodes specializing in perception subscribe to this image topic.
4.  One node performs OCR on the image (or a specific area of it). If text is recognized (like "Room 3"), it publishes this text on a ROS topic (like `/extracted_text`).
5.  Another node performs color detection on the image (or a specific area). If a specific color is identified (like "Blue"), it publishes this color name on a ROS topic (like `/color_detected`).
6.  The Localization node ([Chapter 5](05_localization___navigation_logic_.md)) subscribes to these `/extracted_text` and `/color_detected` topics.
7.  When the Localization node receives a message like "Room 3" or "Blue" and knows the robot *should* be near where that landmark is located according to its odometry estimate, it uses this information to confirm or refine its position.

Here's a simple diagram of this communication flow via ROS:

```mermaid
sequenceDiagram
    participant Camera Driver Node
    participant Image Topic (/camera/image_raw)
    participant OCR Perception Node
    participant Color Perception Node
    participant Extracted Text Topic (/extracted_text)
    participant Color Detected Topic (/color_detected)
    participant Localization Node

    Camera Driver Node->>Image Topic: Publish Image Message
    OCR Perception Node->>Image Topic: Subscribe
    Color Perception Node->>Image Topic: Subscribe

    OCR Perception Node->>OCR Perception Node: Process Image (OCR)
    alt Text Recognized
        OCR Perception Node->>Extracted Text Topic: Publish Text Message
    end

    Color Perception Node->>Color Perception Node: Process Image (Color Detection)
    alt Color Recognized
         Color Perception Node->>Color Detected Topic: Publish Color Message
    end

    Localization Node->>Extracted Text Topic: Subscribe
    Localization Node->>Color Detected Topic: Subscribe
    Localization Node-->>Localization Node: Use text/color for position update
```

### Diving into the Code

Let's look at the Python code files provided that implement these perception nodes.

#### 1. OCR (Text Extraction)

The files `text_ocr.py`, `text_ocr_processed_image.py`, and `text_ocr_image_overlays.py` demonstrate different ways to implement the OCR functionality as a ROS node. `text_ocr_processed_image.py` is a good example as it publishes both the detected text and the image with the text overlay (useful for debugging). `text_extractor.py` is a simplified version that also uses `cv2.VideoCapture(0)` directly for a local webcam, while the others subscribe to a ROS topic (`/p3dx/front_camera/image_raw`).

Let's focus on the ROS node structure using parts of `text_ocr_processed_image.py` and `text_extractor.py`.

```python
#!/usr/bin/env python3

import rospy
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2
import pytesseract
from std_msgs.msg import String

class ImageProcessingNode:
    def __init__(self):
        rospy.init_node('image_processing_node', anonymous=True)
        self.bridge = CvBridge() # Helps convert ROS Image to OpenCV Image
        self.image_subscriber = rospy.Subscriber('/p3dx/front_camera/image_raw', Image, self.image_callback)
        self.text_publisher = rospy.Publisher('/image_processing/extracted_text', String, queue_size=10)
        # Publisher for the image with text overlay (optional but helpful for debug)
        # self.image_publisher = rospy.Publisher('/image_processing/processed_image', Image, queue_size=10)

    def image_callback(self, msg):
        try:
            # Convert ROS Image to OpenCV image
            cv_image = self.bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')

            # --- This is where the OCR happens ---
            text = self.perform_ocr(cv_image)
            print("Extracted text: " , text) # Print to terminal for checking

            # Publish the extracted text
            self.text_publisher.publish(text)

            # Optional: Add text overlay and publish processed image
            # cv2.putText(...)
            # processed_image_msg = self.bridge.cv2_to_imgmsg(...)
            # self.image_publisher.publish(processed_image_msg)

        except Exception as e:
            rospy.logerr("Error processing image: %s", str(e))

    def perform_ocr(self, image):
        # Use Tesseract to extract text
        text = pytesseract.image_to_string(image, config='--psm 6')
        return text.strip() # Clean up whitespace

    def run(self):
        rospy.spin() # Keep the node running

if __name__ == '__main__':
    try:
        node = ImageProcessingNode()
        node.run()
    except rospy.ROSInterruptException:
        pass
```
*Explanation:*
*   `rospy.init_node`: Standard ROS node initialization.
*   `CvBridge()`: Creates an instance to easily convert image types.
*   `rospy.Subscriber`: Sets up the node to listen for `Image` messages on the `/p3dx/front_camera/image_raw` topic. When a message arrives, `image_callback` is called.
*   `rospy.Publisher`: Sets up the node to send `String` messages on the `/image_processing/extracted_text` topic.
*   `image_callback`: This function is triggered by new camera images. It uses `self.bridge.imgmsg_to_cv2` to turn the ROS `Image` message into an OpenCV image (`cv_image`).
*   `perform_ocr(cv_image)`: This function (shown separately here for clarity) is where the actual OCR work happens using `pytesseract.image_to_string()`. The `config='--psm 6'` is a Tesseract setting that tells it to assume the image is a single uniform block of text.
*   `self.text_publisher.publish(text)`: Sends the recognized text as a `String` message on the designated topic.
*   `rospy.spin()`: A loop that prevents the node from exiting until you stop it (e.g., by pressing Ctrl+C in the terminal).

The `cam.py` and `modifiying.py` scripts provide standalone examples of using `cv2.VideoCapture(0)` to get images from a *local* webcam directly and applying OCR with optional image processing (`modifiying.py` adds grayscale and thresholding) to a hardcoded Region of Interest (ROI). They print the text to the console and show a live window using `cv2.imshow`. While useful for testing camera and OCR basics, the ROS nodes (`text_ocr_*.py`, `text_extractor.py`) are the ones integrated into the robot's communication system.

#### 2. Color Detection

The `color_detection.py` file implements the color detection part as a ROS node.

```python
#!/usr/bin/env python3

import rospy
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2
import numpy as np
from std_msgs.msg import String

class ColorDetector:
    def __init__(self):
        rospy.init_node('color_detector_node', anonymous=True)
        self.bridge = CvBridge()
        # Subscribe to the camera image topic
        self.image_sub = rospy.Subscriber('/camera/image_raw', Image, self.image_callback)
        # Publisher for the detected color
        self.color_pub = rospy.Publisher('/color_detected', String, queue_size=10)

        # Define ROI (Region of Interest) - where we expect the color marker
        self.roi_x = 370
        self.roi_y = 380
        self.roi_width = 50
        self.roi_height = 60


    def image_callback(self, data):
        try:
            cv_image = self.bridge.imgmsg_to_cv2(data, "bgr8") # Convert ROS Image to OpenCV image
        except Exception as e:
            print(e)
            return

        # --- This is where the color detection happens ---

        # Define the ROI
        roi = cv_image[self.roi_y:self.roi_y+self.roi_height, self.roi_x:self.roi_x+self.roi_width]

        # Convert ROI from BGR to HSV color space
        hsv_roi = cv2.cvtColor(roi, cv2.COLOR_BGR2HSV)

        # Define color ranges in HSV (e.g., Red)
        lower_red = np.array([0, 100, 100])
        upper_red = np.array([10, 255, 255])
        # ... define other color ranges (Green, Blue, Yellow, Purple, Black) ...

        # Create masks for each color within the ROI
        mask_red = cv2.inRange(hsv_roi, lower_red, upper_red)
        # ... create masks for other colors ...

        # Find contours (connected regions) for each color mask
        contours_red, _ = cv2.findContours(mask_red, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
        # ... find contours for other colors ...

        # Determine detected color based on if contours were found
        detected_color = ""
        if len(contours_red) > 0:
            detected_color = "Red"
        elif len(contours_light_green) > 0:
            detected_color = "Light Green"
        # ... check other colors ...

        # Publish the detected color
        rospy.loginfo("Detected color: {}".format(detected_color))
        self.color_pub.publish(detected_color)

        # Optional: Draw contours and show image for debug
        # cv2.drawContours(...)
        # cv2.imshow('Color Detection', cv_image)
        # cv2.waitKey(1)


    def run(self):
         rospy.spin() # Keep the node running

def main():
    detector = ColorDetector()
    detector.run()

if __name__ == '__main__':
    main()
```
*Explanation:*
*   Similar ROS node setup, subscribing to an image topic (here `/camera/image_raw`) and publishing a `String` message (`/color_detected`).
*   `self.roi_x` etc.: Defines a Region of Interest. The code will only check for colors *within* this box in the image. This is useful because color markers might only appear in a specific part of the camera view when the robot is near.
*   `cv2.cvtColor(roi, cv2.COLOR_BGR2HSV)`: Converts the image (specifically the ROI) from BGR (Blue, Green, Red - standard for OpenCV) to HSV (Hue, Saturation, Value). HSV is generally better for color detection because lighting changes affect the Value channel more than Hue and Saturation, making color identification more robust.
*   `cv2.inRange(hsv_roi, lower_red, upper_red)`: This is the core color detection step. It creates a "mask" image where pixels within the `hsv_roi` that fall within the `lower_red` and `upper_red` HSV values become white (255), and others become black (0).
*   `cv2.findContours(...)`: Finds connected regions of white pixels in the mask. If contours are found (`len(contours_red) > 0`), it means a significant area of the detected color was present in the ROI.
*   The code then checks the contour count for each defined color range to decide which color (if any) was detected.
*   `self.color_pub.publish(detected_color)`: Publishes the name of the detected color as a `String` message.

### Running the Perception Nodes

To run these perception nodes (assuming you are inside your Docker container from [Chapter 1](01_docker_environment_.md) and have sourced the ROS environment), you would typically launch them using `rosrun` or include them in a `roslaunch` file.

For example, to run the text OCR node that publishes to a ROS topic:

```bash
# Make sure your ROS workspace is sourced first (usually done automatically in Docker)
# cd /root/catkin_ws
# source devel/setup.bash

# Run the node executable
rosrun my_robot_control text_ocr_processed_image.py
```

And to run the color detection node:

```bash
rosrun my_robot_control color_detection.py
```

You would likely run these alongside the simulation ([Chapter 3](03_robot_model___simulation_.md)) and the localization/navigation nodes ([Chapter 5](05_localization___navigation_logic_.md)) using a main launch file. When the simulation runs, it publishes camera images, and these nodes will receive those images and start publishing detected text or colors.

You can use `rostopic echo /image_processing/extracted_text` and `rostopic echo /color_detected` in separate terminals (inside the Docker container) to see the text and color messages being published in real-time as the robot (or simulation) moves and sees landmarks.

### Conclusion

In this chapter, we explored how our robot "sees" and identifies landmarks using its camera, **OCR** for reading text, and **Color Detection** for identifying colored markers. We learned that these functionalities are implemented as ROS nodes that subscribe to the camera's image topic, process the images using libraries like OpenCV and Pytesseract, and publish the results (detected text or color) on dedicated ROS topics. These messages are then used by the Localization and Navigation logic ([Chapter 5](05_localization___navigation_logic_.md)) to help the robot figure out where it is and reach its goal.

Camera and visual perception are powerful, but they aren't the only way a robot senses its environment. Obstacle avoidance often relies on different sensors that can work even in the dark or detect things that are hard to see visually. In the next chapter, we'll look at **Sonar Perception**.

[Sonar Perception](07_sonar_perception_.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/Hardware Related/Scripts/cam.py), [[2]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/Hardware Related/Scripts/modifiying.py), [[3]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/Hardware Related/Scripts/text_extractor.py), [[4]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/src/my_robot_control/scripts/color_detection.py), [[5]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/src/my_robot_control/scripts/text_ocr.py), [[6]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/src/my_robot_control/scripts/text_ocr_image_overlays.py), [[7]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/src/my_robot_control/scripts/text_ocr_processed_image.py)</sup></sub>