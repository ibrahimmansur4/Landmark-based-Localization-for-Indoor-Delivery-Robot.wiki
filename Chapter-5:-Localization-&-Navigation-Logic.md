Welcome back! In our [previous chapter](04_ros_middleware_.md), we explored ROS and learned how different parts of our robot system communicate by sending **messages** over **topics**. We saw that nodes can publish information (like sensor data) and subscribe to information (like commands).

Now that we understand *how* the robot's components talk, we need to understand *what* they are saying to make the robot perform its main job: delivering things by moving from one place to another.

### The Problem: Getting the Robot from Here to There

Imagine you're standing in a building and someone asks you to go to "Room C-107". What do you do?
1.  You figure out *where you are* right now.
2.  You figure out *where Room C-107 is*.
3.  You figure out a *path* to get from here to there.
4.  You *move* your legs along that path, constantly adjusting if you bump into someone or something.

Our robot needs to do the same thing! It needs to know its current position (**Localization**), know the destination, plan a route, and control its movement while avoiding obstacles (**Navigation**). This entire process, the robot's "brain" for moving, is what we call the **Localization & Navigation Logic**.

### The Solution: Combining Sensors and Goals

The core idea is to combine information from different sensors to estimate the robot's location (Localization) and then use that location, plus the desired destination, to figure out how to move (Navigation).

This chapter will guide you through the key parts of this logic:
1.  How the robot figures out where it is (Localization).
2.  How the robot plans and executes movement towards a goal (Navigation).
3.  How obstacle avoidance fits in.
4.  How these pieces talk to each other using ROS.

### Key Concepts: Localization and Navigation

Let's break down the two main parts:

| Concept      | What it Does                                                                 | Main Inputs / Information Needed                       |
| :----------- | :--------------------------------------------------------------------------- | :----------------------------------------------------- |
| **Localization** | Estimates the robot's current position and orientation in the world.           | Odometry data (wheel movements), Landmark detections. |
| **Navigation** | Plans a path from the current location to a goal and controls the robot's motors. | Robot's current location (from Localization), Goal location, Obstacle sensor data (sonar). |

Think of it like this:
*   **Localization** is answering the question "Where am I?"
*   **Navigation** is answering the question "How do I get where I want to go from here?"

### Localization: Where Am I?

How does the robot know where it is? It uses two main sources of information:

1.  **Odometry:**
    *   This comes from sensors on the robot's wheels (or motors) that measure how far the wheels have turned.
    *   By tracking how much each wheel rotates, the robot can *estimate* how far it has moved and how much it has turned.
    *   This information is often published as ROS messages on a topic like `/RosAria/odom` (for the Pioneer robot base used in this project).
    *   *Analogy:* Like you keeping track of where you are by counting your steps and turns from a known starting point.
    *   *Limitation:* Odometry is noisy. Wheels can slip, sensors aren't perfect. Over time, small errors add up, and the robot's estimated position will "drift" away from its true position.

2.  **Landmarks:**
    *   These are recognizable features in the environment at *known* locations (like signs, room numbers, or even specific colors at entrances).
    *   When the robot detects a landmark (using its camera and processing like OCR or color detection, which we'll cover in [Chapter 6](06_landmark_perception__camera___ocr_color__.md)), it knows it is *at* or *near* that landmark's known position.
    *   This provides a crucial correction to the drifting odometry estimate.
    *   *Analogy:* Like you seeing a familiar street sign and realizing your mental map was a bit off, so you correct your position.
    *   In this project, landmark detection might publish information like the detected room number or color on topics such as `/extracted_text` or `/color_detected`.

The localization logic often combines odometry (for continuous updates) with landmark detections (for periodic corrections) to get a more accurate estimate of the robot's position and orientation. While the provided code snippets might not use a full-blown complex localization algorithm (like a Kalman Filter or Particle Filter), they use landmark detection to confirm or reset the robot's assumed location before navigating to the next point. For instance, `main code.cpp` and `localisation_system.py` use the detected room's known coordinates as a starting point for calculating the path to the goal.

Let's look at how the robot gets odometry and potentially landmark info via ROS topics:

```cpp
// From main code.cpp or localisation_system.py (C++)
class RobotMover {
public:
    RobotMover(...) {
        // ... other initializations ...
        odom_subscriber_ = nh_.subscribe("/RosAria/odom", 1, &RobotMover::odomCallback, this);
        current_room_sub_ = nh_.subscribe("/current_room", 1, &RobotMover::currentRoomCallback, this); // Subscribes to landmark info
    }
private:
    nav_msgs::Odometry current_odom_;
    std::string current_room_name_; // Store detected room name

    void odomCallback(const nav_msgs::Odometry::ConstPtr& msg) {
        current_odom_ = *msg; // Update current odometry data
    }

    void currentRoomCallback(const std_msgs::String::ConstPtr& msg) {
        current_room_name_ = msg->data; // Store detected room name from landmark node
    }
    // ... rest of the class ...
};
```
*Explanation:* This C++ code snippet shows how the `RobotMover` node subscribes to the `/RosAria/odom` topic to receive odometry updates and to the `/current_room` topic to receive detected room names (likely published by a landmark processing node). The callback functions store this incoming data, making it available for the navigation logic.

```python
# From bug_algorithm.py (Python)
class Bug2Algorithm:
    def __init__(self):
        # ... other initializations ...
        self.odom_subscriber = rospy.Subscriber('/RosAria/odom', Odometry, self.odom_callback)
        self.color_sub = rospy.Subscriber('/color_detected', String, self.color_callback) # Subscribes to landmark info

    def odom_callback(self, msg):
        self.current_odom = msg # Update current odometry data

    def color_callback(self, msg):
        self.detected_color = msg.data # Store detected color from landmark node
    # ... rest of the class ...
```
*Explanation:* This Python code snippet shows a similar pattern: subscribing to `/RosAria/odom` for odometry and `/color_detected` for landmark information (in this case, a color).

These snippets demonstrate the ROS communication aspect of localization – receiving position estimates and landmark information via topics.

### Navigation: Getting to the Goal

Once the robot has an idea of where it is (Localization), it needs to figure out how to move towards the destination (Navigation).

This involves:

1.  **Knowing the Goal:** The destination is typically provided by the user via the UI ([Chapter 2](02_user_interface__qt_app__.md)). In the provided code, the goal might be passed as a parameter to the navigation node when it starts, or it could potentially be sent via a ROS message.
    ```cpp
    // From main code.cpp
    int main(int argc, char** argv) {
        ros::init(argc, argv, "robot_mover");
        ros::NodeHandle nh;

        std::string goal_room_name;
        // Get the goal room name from ROS parameters (set via launch file or another node)
        if (!nh.getParam("/goal_room_name", goal_room_name)) {
            ROS_ERROR("Failed to get goal room name parameter.");
            return 1;
        }

        RobotMover robot_mover(..., goal_room_name); // Pass goal to the robot mover
        // ... rest of main ...
    }
    ```
    *Explanation:* This shows the `main code.cpp` node getting the desired `goal_room_name` from a ROS parameter, which was likely set when the node was launched (perhaps by a script triggered by the UI).

2.  **Planning Movement:** The navigation logic calculates the direction and speed the robot needs to move to get closer to the goal. This often involves calculating the difference between the robot's current position/orientation and the goal's position.
    ```cpp
    // Simplified snippet from goToGoal in main code.cpp
    void goToGoal() {
        // ... get current_odom_ (current_x, current_y, current_yaw) ...
        // ... get goal_x, goal_y from goal_room_name ...

        // Calculate angle needed to turn towards the goal
        double goal_angle = std::atan2(goal_y - current_y, goal_x - current_x);
        double angle_difference = goal_angle - current_yaw;

        // Adjust angle_difference to be between -pi and pi

        geometry_msgs::Twist twist_msg;
        // If angle difference is large, rotate
        if (std::abs(angle_difference) > angular_tolerance_) {
            twist_msg.angular.z = (angle_difference > 0) ? angular_velocity_ : -angular_velocity_;
            twist_msg.linear.x = 0.0; // Don't move forward while turning
        }
        // If angle difference is small, move forward
        else {
             twist_msg.linear.x = linear_velocity_;
             twist_msg.angular.z = 0.0;
        }
        cmd_vel_pub_.publish(twist_msg); // Send the command
        // ... loop and update until goal is reached ...
    }
    ```
    *Explanation:* This snippet shows the core idea: calculate the angle towards the goal based on current position and goal position, compare it to the robot's current heading, and decide whether to rotate or move forward by setting the angular (`angular.z`) and linear (`linear.x`) velocities in a `Twist` message.

3.  **Obstacle Avoidance:** While moving towards the goal, the robot must avoid hitting things. Sonar sensors ([Chapter 7](07_sonar_perception_.md)) are used for this. The navigation logic constantly checks sonar readings. If an obstacle is too close, the planned movement is interrupted or modified to steer away from the obstacle.
    ```cpp
    // Simplified snippet from sonarCallback in main code.cpp
    void sonarCallback(const sensor_msgs::PointCloud::ConstPtr& sonar_data) {
        // ... process sonar_data to get distances (e.g., distToObstacle) ...

        // Check front sensors
        // Using a simplified check for front obstacle based on sonar index 4
        if (distToObstacle[4] < safe_distance_) {
            // Obstacle detected in front! Stop and turn.
            geometry_msgs::Twist twist_msg;
            twist_msg.linear.x = 0.0;
            twist_msg.angular.z = max_angular_speed_; // Turn left
            cmd_vel_pub_.publish(twist_msg);
            ROS_WARN("Obstacle detected, stopping and rotating!");
        } else {
            // No obstacle directly in front, continue planned movement (or wall follow)
            // ... navigation logic continues ...
        }
    }
    ```
    *Explanation:* This snippet shows the sonar callback receiving sensor data. It checks if a front sonar reading is less than a `safe_distance`. If so, it immediately overrides any current movement command by publishing a `Twist` message with zero linear velocity and a turning velocity to avoid the obstacle. The `bug_algorithm.py` snippet also shows extensive logic (`follow_the_wall`) triggered when obstacles are detected.

4.  **Motion Control:** The final step is sending the calculated velocities (from planning and obstacle avoidance) to the robot's base. This is done by publishing `geometry_msgs/Twist` messages to the appropriate topic, like `/RosAria/cmd_vel` ([Chapter 8](08_rosaria_interface_.md)).

    ```cpp
    // From RobotMover class in main code.cpp or localisation_system.py
    void publishTwistCommand(const geometry_msgs::Twist& twist_cmd) {
        cmd_vel_pub_.publish(twist_cmd); // Sends the velocity command
        ros::Duration(0.1).sleep();  // Publish rate (e.g., 10 Hz)
    }
    ```
    *Explanation:* This simple function shows the act of publishing the `Twist` message that contains the desired linear and angular velocities.

### The Overall Flow

Let's put it all together in a simplified flow:

```mermaid
sequenceDiagram
    participant User (via UI)
    participant Navigation Logic Node
    participant Localization Info (Odometry + Landmarks)
    participant Obstacle Sensors (Sonar)
    participant Robot Base (Motors)

    User (via UI)->>Navigation Logic Node: Set Goal (e.g., Room C-107)
    Navigation Logic Node->>Localization Info: Get Current Pose (Odometry update)
    Localization Info-->>Navigation Logic Node: Robot's estimated X, Y, Yaw

    loop While goal not reached
        Navigation Logic Node->>Obstacle Sensors (Sonar): Get Obstacle Data
        Obstacle Sensors (Sonar)-->>Navigation Logic Node: Distances to obstacles

        alt Obstacle detected nearby
            Navigation Logic Node->>Robot Base (Motors): Publish Twist (Stop/Turn away)
            Note over Navigation Logic Node: Override planned path for safety
        else No immediate obstacle
            Navigation Logic Node->>Localization Info: Get Current Pose (Odometry update)
            Localization Info-->>Navigation Logic Node: Updated X, Y, Yaw
            Note over Navigation Logic Node: Calculate needed direction to goal
            Navigation Logic Node->>Robot Base (Motors): Publish Twist (Move towards goal)
        end
    end

    Note over Navigation Logic Node: Periodically, maybe during stops or specific points...
    Navigation Logic Node->>Localization Info: Check for Landmark Detections
    Localization Info-->>Navigation Logic Node: Detected "Room C-107" at known map location
    Note over Navigation Logic Node: Use landmark info to correct estimated pose for next step

    Robot Base (Motors)-->>Navigation Logic Node: (Implicit) Moves based on Twist commands

    Navigation Logic Node->>User (via UI): (Could publish) Reached Goal / Status
```

This diagram shows the cycle: the navigation logic constantly reads sensor data (odometry, sonar) and its goal, calculates what the robot should do (move/turn/stop/avoid), and sends commands to the motors. Landmark data provides corrections to the localization estimate, improving the overall accuracy of the navigation.

The state machines (`wall_follow`, `go_to_goal`, etc.) you see in the code are just ways to structure this logic, defining different behaviors the robot adopts depending on whether it's trying to reach a point directly, avoid an obstacle, or look for a landmark.

### Conclusion

In this chapter, we delved into the heart of the robot's mobility: the Localization and Navigation Logic. We learned that Localization is about knowing "where am I?" using odometry (for continuous tracking) and landmarks (for corrections). Navigation is about "how do I get there?" involving goal knowledge, path planning (deciding how to move), motion control (sending commands), and crucial obstacle avoidance using sensors like sonar. We saw how these components interact and communicate using ROS topics, forming a feedback loop where sensor data informs movement decisions.

Now that we understand how the robot thinks about moving, we need to understand how it actually *sees* the world, particularly how it identifies those critical landmarks. In the next chapter, we will explore **Landmark Perception (Camera & OCR/Color)**.

[Landmark Perception (Camera & OCR/Color)](06_landmark_perception__camera___ocr_color__.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/Hardware Related/Scripts/landmark.py), [[2]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/Hardware Related/Scripts/main code.cpp), [[3]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/Hardware Related/Scripts/text_extract_pub.py), [[4]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/src/my_robot_control/scripts/bug_algorithm.py), [[5]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/src/my_robot_control/scripts/localisation_system.py), [[6]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/src/my_robot_control/scripts/movement_odom.py)</sup></sub>