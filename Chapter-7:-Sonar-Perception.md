

Welcome back, intrepid robot explorer! In our [previous chapter](06_landmark_perception__camera___ocr_color__.md), we learned how the robot uses its camera and clever tricks like OCR and color detection to recognize important landmarks in the environment, helping it figure out where it is.

Camera vision is fantastic for identifying known signs or markers far away, but what about things that pop up unexpectedly right in front of the robot? What if it's dark? What if an object is too plain or doesn't have a landmark on it? The robot still needs to avoid bumping into walls, people, or stray boxes!

### The Problem: Avoiding Immediate Collisions

Imagine the robot is happily navigating towards a destination using its map and landmark knowledge. Suddenly, someone walks in front of it, or an unexpected obstacle appears. The camera might see them, but processing that image to understand it's an *obstacle* requiring immediate stopping or turning can take time. The robot needs a fast, reliable way to detect if something is *very close* and take immediate action to avoid a collision.

### The Solution: Sonar Perception

This is where **Sonar Perception** comes in. Think of sonar sensors as the robot's version of **echolocation**, like bats or dolphins use.

Here's the core idea:

1.  A sonar sensor emits a pulse of **sound waves** in a specific direction.
2.  These sound waves travel until they hit an object (like a wall or an obstacle).
3.  The sound waves bounce off the object and return as an **echo**.
4.  The sonar sensor listens for this echo and measures the **time** it takes for the sound to return.
5.  Knowing the speed of sound, the sensor can calculate the **distance** to the object based on the travel time.

By placing multiple sonar sensors around the robot (pointing forwards, sides, etc.), the robot gets a set of distance measurements to nearby objects in different directions. This provides a simple but very effective way to detect obstacles and prevent collisions.

For our robot, sonar perception is crucial for implementing basic **obstacle avoidance** behaviors – stopping or steering away when something gets too close.

### Key Concepts: Echolocation for Robots

Let's break down the main ideas:

| Concept         | What it Is                                       | How it's Used in the Project                               |
| :-------------- | :----------------------------------------------- | :--------------------------------------------------------- |
| **Sonar Sensor** | A device that emits sound pulses and listens for echoes. | Provides raw distance data to nearby objects.              |
| **Echolocation** | The principle of using sound to sense the environment. | The basic working principle of sonar sensors.              |
| **Distance Measurement** | The calculated distance to an object based on echo time. | The key output used by the robot's logic.                  |
| **Multiple Sonars** | Using several sensors covering different angles. | Gives the robot a 360-degree (or partial) awareness of nearby objects. |
| **Obstacle Detection** | Identifying that something is too close based on sonar readings. | The direct outcome of processing sonar data.              |
| **ROS Topic**   | The channel used to publish sonar data in ROS.   | How the sonar readings are shared with other nodes (like navigation). |
| **Message Type** | The format of the sonar data (e.g., `PointCloud`, `Range`). | How the distance and position information is structured.     |

### How it Works (High-Level Flow)

Here’s the basic sequence involving sonar data and the robot's behavior:

1.  The sonar hardware continuously takes readings (emitting sound and listening).
2.  A robot driver or simulation plugin publishes the sonar data as ROS messages on a topic (often `/RosAria/sonar` for the Pioneer robot used, or individual topics like `/sonar_scan_0`, `/sonar_scan_1`, etc.).
3.  The robot's navigation or a dedicated obstacle avoidance node subscribes to the sonar topic(s).
4.  When a new sonar message arrives, the node processes it to get the individual distance readings from each sensor.
5.  The node checks these distances, particularly the ones pointing forward.
6.  If a distance is less than a predefined "safe distance," the node determines there's an obstacle too close.
7.  The node immediately publishes a movement command (`geometry_msgs/Twist` message) to the `/RosAria/cmd_vel` topic ([Chapter 8](08_rosaria_interface_.md)) instructing the robot to stop or turn away from the obstacle.
8.  If no obstacle is detected in the danger zone, the robot can continue with its planned navigation movement.

Here's a simple diagram of this process:

```mermaid
sequenceDiagram
    participant Sonar Hardware
    participant Sonar Driver Node
    participant Sonar Topic
    participant Obstacle Avoidance Node
    participant Cmd_vel Topic
    participant Robot Base (Motors)

    Sonar Hardware->>Sonar Driver Node: Provides raw readings
    Sonar Driver Node->>Sonar Topic: Publish Sonar Message (Distances)
    Obstacle Avoidance Node->>Sonar Topic: Subscribe
    Obstacle Avoidance Node->>Obstacle Avoidance Node: Check distances (especially front)
    alt Obstacle too close
        Obstacle Avoidance Node->>Cmd_vel Topic: Publish Twist (Stop/Turn)
        Cmd_vel Topic->>Robot Base (Motors): Receive Command
        Robot Base (Motors)-->>Obstacle Avoidance Node: (Implicit) Robot stops/turns
    else Path clear
        Note over Obstacle Avoidance Node: Continue with Navigation Logic
    end
```

This flow shows how sonar provides rapid feedback for immediate reactive behavior.

### Diving into the Code

Let's look at the provided code snippets that interact with sonar data.

#### 1. Reading and Printing Sonar Data

The `read_sonar.py` script is a simple ROS node that subscribes to the `/RosAria/sonar` topic and prints the distance readings from each sonar sensor.

```python
#!/usr/bin/env python3

import rospy
from sensor_msgs.msg import PointCloud # Sonar data can be in this format
import math

SONAR_NUM = 8
offset = [160, 220, 240, 240, 240, 240, 220, 160] # Calibration offsets
distToObstacle = [0] * SONAR_NUM

def get_sonarData_Callback(sonarScanedData):
    # This function is called every time a new sonar message arrives
    print("Frame[{}]: ".format(sonarScanedData.header.seq)) # Print message sequence number

    for i in range(SONAR_NUM):
        # Get the 3D point for each sonar beam
        tmpX = sonarScanedData.points[i].x
        tmpY = sonarScanedData.points[i].y
        # Calculate distance from origin (robot center) and apply offset
        distToObstacle[i] = int(math.sqrt(tmpX*tmpX + tmpY*tmpY) * 1000 - offset[i])
        print("{}\t".format(distToObstacle[i]), end='') # Print distance for each sonar
    print("\n")

def main():
    rospy.init_node("p3_sonar") # Initialize this script as a ROS node
    # Subscribe to the sonar topic provided by RosAria (for Pioneer robot)
    rospy.Subscriber("/RosAria/sonar", PointCloud, get_sonarData_Callback)
    print("\n********** Sonar Readings (mm): **********\n")

    rospy.spin() # Keep the node running and listening for messages

if __name__ == "__main__":
    main()
```
*Explanation:*
*   `rospy.init_node`: Initializes the ROS node.
*   `rospy.Subscriber("/RosAria/sonar", PointCloud, get_sonarData_Callback)`: This is the core line. It tells ROS to call the `get_sonarData_Callback` function whenever a new `PointCloud` message is published on the `/RosAria/sonar` topic.
*   `get_sonarData_Callback`: This function receives the sonar data. It loops through the 8 sonar points provided in the `PointCloud` message, calculates the distance from the robot's center using the X and Y coordinates, applies a calibration `offset`, and stores/prints the distance in millimeters (`* 1000`).
*   `rospy.spin()`: Keeps the script alive and listening for incoming messages.

The `callback.py` script shows a similar concept but subscribes to 8 *separate* topics (`/sonar_scan`, `/sonar_scan_1`, etc.), each potentially publishing a `Range` message (which directly contains a single distance value) for a specific sonar sensor.

```python
#!/usr/bin/env python3

import rospy
from sensor_msgs.msg import Range # Sonar data can also be in this format

class SonarScanner:
    def __init__(self):
        rospy.init_node('sonar_scanner')
        # Dictionary to store the latest reading for each sonar region
        self.regions = {
            'right': 0, 'fright': 0, 'front_right': 0, 'front': 0,
            'front_left': 0, 'fleft': 0, 'left': 0, 'fleft_2': 0
        }
        # Subscribe to each individual sonar topic
        self.scan_subs = [
            rospy.Subscriber('/sonar_scan', Range, self.scan_callback), # Index 0 (Right)
            rospy.Subscriber('/sonar_scan_1', Range, self.scan_callback_1), # Index 1 (Front-Right)
            # ... Subscribers for scan_2 to scan_7 ...
             rospy.Subscriber('/sonar_scan_7', Range, self.scan_callback_7) # Index 7 (Far Left)
        ]

    def update_region(self, region, value):
        # Update the distance for a specific region, limiting to 10 meters (as an example)
        self.regions[region] = min(value, 10)

    def scan_callback(self, data): # Callback for /sonar_scan (Right)
        self.update_region('right', data.range) # data.range is the distance
        self.print_regions() # Print all regions when any sensor updates

    # scan_callback_1, scan_callback_2, etc. are similar functions for other topics

    def print_regions(self):
        # Print the current distances from all sonars
        rospy.loginfo("Sonar Regions: {}".format(self.regions))
        # ... loop and print individual regions ...

    def run(self):
        rospy.spin() # Keep the node running

if __name__ == '__main__':
    try:
        scanner = SonarScanner()
        scanner.run()
    except rospy.ROSInterruptException:
        pass

```
*Explanation:*
*   This node subscribes to 8 distinct topics, assuming each sonar publishes its data separately.
*   `rospy.Subscriber('/sonar_scan', Range, self.scan_callback)`: Subscribes to `/sonar_scan` and calls `scan_callback` when a `Range` message arrives.
*   `scan_callback(self, data)`: Receives the `Range` message. `data.range` directly contains the measured distance. It updates the `self.regions` dictionary.
*   The other `scan_callback_X` functions do the same for their respective topics/regions.
*   `self.regions` stores the latest distance from each sonar, providing a snapshot of the nearby environment.

#### 2. Using Sonar for Obstacle Avoidance (Wall Follower Example)

The `wall_follower.cpp` script demonstrates a simple behavior that heavily relies on sonar: following a wall while avoiding obstacles. The core obstacle avoidance logic is found in the `sonarCallback` function.

```cpp
#include <ros/ros.h>
#include <geometry_msgs/Twist.h> // To publish movement commands
#include <sensor_msgs/PointCloud.h> // To receive sonar data
#include <cmath>
#include <vector>
#include <algorithm> // For min_element

#define SONAR_NUM 8
int offset[SONAR_NUM] = {160, 220, 240, 240, 240, 240, 220, 160}; // Calibration
int distToObstacle[SONAR_NUM] = {0}; // Array to store distances

class WallFollower {
public:
    WallFollower() : nh_(""), linear_speed_(0.05), angular_speed_(0.1), safe_distance_(500) // Initialize speeds and safe distance (mm)
    {
        // Publisher for sending velocity commands
        cmd_vel_pub_ = nh_.advertise<geometry_msgs::Twist>("/RosAria/cmd_vel", 10);
        // Subscriber for receiving sonar data
        sonar_sub_ = nh_.subscribe("/RosAria/sonar", 10, &WallFollower::sonarCallback, this);
    }

    void sonarCallback(const sensor_msgs::PointCloud::ConstPtr& sonar_data)
    {
        // This function runs every time a new sonar message is received

        // Process PointCloud data into distances (same logic as read_sonar.py)
        for (int i = 0; i < SONAR_NUM; ++i) {
            double tmpX = sonar_data->points[i].x;
            double tmpY = sonar_data->points[i].y;
            distToObstacle[i] = static_cast<int>(std::sqrt(tmpX * tmpX + tmpY * tmpY) * 1000 - offset[i]);
        }

        // Select distances from the "front" sensors (indices 3, 4, 5, 6 in this robot's config)
        std::vector<int> front_distances(distToObstacle + 3, distToObstacle + 7);

        // Check if there is an obstacle in the front sensors within the safe distance
        if (*std::min_element(front_distances.begin(), front_distances.end()) < safe_distance_) {
            // If the closest obstacle in the front is too near, stop and rotate!
            stopAndRotateLeft();
        } else {
            // If no front obstacle, proceed with wall following logic (not shown here)
             ROS_INFO("Path clear in front, proceeding.");
        }
    }

    void stopAndRotateLeft()
    {
        // Create a Twist message to command movement
        geometry_msgs::Twist twist_msg;

        // Command linear velocity (forward/backward) to 0.0 (stop)
        twist_msg.linear.x = 0.0;
        // Command angular velocity (turning) to 0.0 (stop turning)
        twist_msg.angular.z = 0.0;
        // Publish the stop command
        cmd_vel_pub_.publish(twist_msg);
        ROS_WARN("Obstacle detected! Stopping.");

        // Now, command a left turn to get away from the obstacle
        twist_msg.angular.z = angular_speed_; // Use the predefined angular speed
        // Publish the turn command
        cmd_vel_pub_.publish(twist_msg);
        ROS_WARN("Rotating left.");
        // Note: A real wall follower would need more complex logic here (e.g., turn for a duration, then check again)
    }

    void run()
    {
        ros::spin(); // Keep the node running and processing callbacks
    }

private:
    ros::NodeHandle nh_;
    ros::Publisher cmd_vel_pub_; // To send velocity commands
    ros::Subscriber sonar_sub_; // To receive sonar data
    double linear_speed_;
    double angular_speed_;
    int safe_distance_; // Threshold for obstacle detection (in mm)
    // ... wall following specific variables and functions ...
};

int main(int argc, char** argv)
{
    ros::init(argc, argv, "wall_follower");
    WallFollower wall_follower;
    wall_follower.run();
    return 0;
}
```
*Explanation:*
*   `ros::Subscriber sonar_sub_ = nh_.subscribe("/RosAria/sonar", 10, &WallFollower::sonarCallback, this);`: Subscribes to the sonar topic, just like the Python example, but using C++.
*   `sonarCallback(...)`: This function is triggered by new sonar data. It calculates distances from the `PointCloud` data.
*   `std::vector<int> front_distances(...)`: Creates a smaller list containing only the readings from the sonar sensors pointing mostly forward (indices 3, 4, 5, 6).
*   `*std::min_element(...) < safe_distance_`: This is the core obstacle check. It finds the *smallest* (closest) distance among the front sensors. If this closest distance is less than `safe_distance_` (500mm or 0.5 meters in this code), it means there's something too close in front.
*   `stopAndRotateLeft()`: This function is called when an obstacle is detected. It publishes a `Twist` message with `linear.x = 0.0` to stop, and then publishes *another* `Twist` message with `angular.z = angular_speed_` to make the robot turn left.
*   `cmd_vel_pub_`: This is the ROS publisher for sending `geometry_msgs::Twist` messages to the robot's base (`/RosAria/cmd_vel`), which translates these commands into motor movements ([Chapter 8](08_rosaria_interface_.md)).

This C++ wall follower code clearly shows how sonar data (the distance measurements) is directly used to trigger a reactive behavior (stop and turn) to avoid collisions.

### Running the Sonar Perception

Assuming you have the simulation running ([Chapter 3](03_robot_model___simulation_.md)) or the real robot connected with ROSARIA ([Chapter 8](08_rosaria_interface_.md)), the robot base driver or simulation plugin will automatically publish sonar data on the designated topics (`/RosAria/sonar` or `/sonar_scan_X`).

To see this data flow, open a new terminal *inside your Docker container* (refer to [Chapter 1](01_docker_environment_.md) on how to do this) and run:

```bash
rostopic echo /RosAria/sonar
```
*(If your setup uses the individual Range topics from `callback.py`, you might need to echo `/sonar_scan` or another specific topic)*

You will see the raw `PointCloud` messages being published periodically, showing the X, Y, and Z coordinates of the detected points for each sonar beam.

To run the `read_sonar.py` node that processes and prints the distances:

```bash
rosrun my_robot_control read_sonar.py
```
*(Make sure your ROS workspace is sourced first if needed, though the Docker setup usually handles this)*

You should see the processed distance readings (in millimeters) for each of the 8 sonars printing to the terminal as the robot moves around the environment (or as obstacles move in the simulation).

To run the `wall_follower.cpp` node (assuming it's compiled and executable in your ROS workspace):

```bash
rosrun my_robot_control wall_follower
```

Now, if you manually move the simulated robot towards a wall or obstacle, you should see the `wall_follower` node receive the sonar data, detect the close obstacle, and publish commands to stop and turn the robot away. The `ROS_WARN` messages in the `stopAndRotateLeft` function will appear in the terminal where you ran `rosrun`.

### Conclusion

In this chapter, we focused on **Sonar Perception**, understanding how sonar sensors act as the robot's short-range obstacle detection system using sound waves. We learned that they provide crucial distance measurements that are published as ROS messages. We saw how simple nodes can subscribe to these topics to read the data and how a behavioral node like the `wall_follower` uses this information to react quickly, stopping or turning the robot to avoid imminent collisions. Sonar perception is a vital complement to camera-based landmark perception, providing essential safety capabilities.

Now that we've seen how the robot senses its immediate surroundings with sonar, and how it receives commands from nodes like the wall follower (via `cmd_vel`), the final piece is understanding the software interface that translates these ROS commands into actual movements of the *physical* robot base. In the next chapter, we will explore the **ROSARIA Interface**.

[ROSARIA Interface](08_rosaria_interface_.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/Hardware Related/Scripts/read_sonar.py), [[2]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/Hardware Related/Scripts/wall_follower.cpp), [[3]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/src/my_robot_control/scripts/callback.py)</sup></sub>