
Welcome back! In the [previous chapter](01_docker_environment_.md), we successfully set up our project environment using Docker. We learned how containers bundle everything our project needs, making setup easy and consistent. Now that we have the environment ready, let's look at the part of the project a human operator will actually interact with: the User Interface.

### The Problem: How Do We Tell the Robot Where to Go?

Imagine you have a delivery robot. It's running, it's ready, but... how do you tell it where to deliver something? You can't just shout commands at it (well, maybe eventually!). You need a way to clearly and easily specify the robot's task, specifically its destination.

For our project, a core task is telling the robot to go to a specific room or location. We need a simple interface for a person to say, "Robot, please go to Room 3."

### The Solution: A Graphical User Interface (GUI)

This is where a **Graphical User Interface (GUI)** comes in. A GUI is a visual way for humans to interact with a computer program using things like windows, buttons, menus, and text boxes, instead of just typing commands in a terminal.

Our project uses a GUI built with a popular toolkit called **QT**. Think of QT as a set of building blocks and tools that make it easier for developers to create these visual applications that can run on different computers (like Windows, macOS, Linux, and in our case, inside our Linux Docker container!).

The **QT App** in this project serves as the **command center**. It's a simple window where you can select the robot's destination.

### Key Concepts: What the UI Does

The User Interface (QT App) has a few key jobs:

1.  **Display Options:** It shows the user the possible destinations the robot can go to (like different rooms).
2.  **Receive Input:** It allows the user to select one of these destinations, usually by clicking a button.
3.  **Send Command:** Once a destination is selected, the UI needs to communicate this choice to the robot's control system so the robot knows where to navigate.

Think of it like using a remote control for a TV. The remote (the UI) shows you options (channel numbers), you press a button (select a channel), and the remote sends a signal (the command) to the TV (the robot system).

### Using the User Interface

Now, let's see how you would actually use this QT App based on the project's code. Assuming you have followed Chapter 1 and are inside your running Docker container's terminal:

1.  **Run the App:** The QT App is an executable program compiled from the project's source code. You would typically run it from the terminal inside the Docker container. The exact command might vary, but let's assume for now it's an executable located somewhere like `/root/catkin_ws/devel/lib/ros_interface/ros_interface`.

    ```bash
    /root/catkin_ws/devel/lib/ros_interface/ros_interface
    ```
    *(Note: The actual path might be slightly different depending on the build process, but this is a common structure in ROS workspaces. This command runs the compiled QT program.)*

2.  **The Main Window Appears:** If the Docker setup for graphical access worked correctly (as we discussed in Chapter 1!), a window should pop up on your computer's screen. This window is our main UI.

    *High-level description of the main window:* It has a title and a central button. There might be a welcome message next to it.

3.  **Click the Start Button:** You'll see a button, perhaps labeled something like "Start" or "Open Goal Selection". Click it.

4.  **The Destination Window Pops Up:** Clicking the main button will open a *new* window, usually on top of the first one. This new window is where you choose the destination.

    *High-level description of the destination window:* It lists the available rooms or destinations, each with its own button (e.g., "Control System Lab", "EMS Lab").

5.  **Select a Destination:** Click the button corresponding to the room you want the robot to go to.

6.  **Command is Sent (or Initiated):** When you click a room button, the UI program does something to signal that destination choice. In this specific project's current code, this action is configured to run a specific shell script associated with that room.

That's the basic user flow: Start the app, initiate the goal selection, and pick a destination.

### Under the Hood: How it Works

Let's peek at how the QT App is structured and what happens when you click those buttons, looking at the code provided, specifically `QT App/ROS_Interface/main.cpp`.

The application is written in C++ using the QT framework.

1.  **Starting Point (`main` function):** The `main` function is where every C++ program starts. In a QT app, it initializes the QT application and creates the main window.

    ```cpp
    int main(int argc, char *argv[]) {
        QApplication app(argc, argv); // Initialize the QT application
        CentralButtonApp centralButtonApp; // Create our main window
        centralButtonApp.show(); // Show the main window
        return app.exec(); // Start the QT event loop (keeps the app running)
    }
    ```
    *Explanation:* This code sets up the basic QT application structure and displays the initial window. The `app.exec()` line is important – it starts the application's "event loop," which makes the window interactive (waiting for clicks, etc.).

2.  **The Main Window (`CentralButtonApp`):** This class defines the first window you see. It sets up the window's title and size, adds a welcome label, and creates the central button.

    ```cpp
    class CentralButtonApp : public QWidget {
        // ... (constructor sets up the window, label, button, and layout)
    private slots:
        void openRoomSelectionWindow() {
            // This is called when the centralButton is clicked
            RoomSelectionWindow roomSelectionWindow; // Create the room selection window
            roomSelectionWindow.exec(); // Show it as a pop-up dialog
        }
    private:
        QPushButton *centralButton;
    };
    ```
    *Explanation:* This window waits for the `centralButton` to be clicked. When it is, the `openRoomSelectionWindow` function (called a 'slot' in QT terminology) is executed. This function then creates and displays the `RoomSelectionWindow`.

3.  **The Destination Window (`RoomSelectionWindow`):** This class defines the second window that appears. It creates a button for each potential destination room and connects the `clicked` signal of each button to a function that handles sending the destination command.

    ```cpp
    class RoomSelectionWindow : public QDialog {
    public:
        RoomSelectionWindow(QWidget *parent = nullptr) : QDialog(parent) {
            // ... (constructor sets up window title, size, layout)
            for (int i = 1; i <= 4; ++i) {
                // ... (logic to determine room name and script path)
                QPushButton *roomButton = new QPushButton(roomLabel, this); // Create a button for the room
                layout->addWidget(roomButton); // Add the button to the layout

                // Connect the button click to the executeRoomScript function
                connect(roomButton, &QPushButton::clicked, this, [scriptPath]() {
                    executeRoomScript(scriptPath); // Call the function with the script path
                });
            }
        }
    };
    ```
    *Explanation:* This code loops to create buttons for Rooms 1 through 4. The crucial part is the `connect` line. It links the `clicked` signal (what happens when you click the button) to a function called `executeRoomScript`. The `[scriptPath]()` part is a bit of C++ magic (a lambda function) that ensures the correct script path is used for each button.

4.  **Executing the Command (`executeRoomScript`):** This function is called when a room button is clicked. It takes the path to a shell script as input and runs that script using `QProcess::startDetached`.

    ```cpp
    void executeRoomScript(const QString &scriptPath) {
        // Use QProcess to run a shell script in a new terminal window
        QProcess::startDetached("gnome-terminal --working-directory=/home/ibrahim -- " + scriptPath);
    }
    ```
    *Explanation:* `QProcess` is a QT class that allows your application to run other programs. `startDetached` means it runs the script independently, in a new terminal window (`gnome-terminal` is the command to open a new terminal), so your UI app doesn't freeze while the script runs. This is how the UI initiates the robot's navigation command in this project's setup.

    *(Note: While this implementation uses shell scripts, in a more complex ROS application, this `executeRoomScript` function might instead publish a ROS message containing the desired destination, which would then be received and processed by the robot's navigation nodes. We will learn about ROS communication in a later chapter: [ROS Middleware](04_ros_middleware_.md).)*

### The Communication Flow (Simplified)

Here's a simple diagram showing the steps when you interact with the UI:

```mermaid
sequenceDiagram
    participant Human User
    participant QT App (Central Window)
    participant QT App (Room Selection Window)
    participant System Shell (via QProcess)
    participant Robot System (Placeholder)

    Human User->>QT App (Central Window): Click "Start" button
    QT App (Central Window)->>QT App (Room Selection Window): Open Room Selection Window
    QT App (Room Selection Window)-->>Human User: Show Room Buttons
    Human User->>QT App (Room Selection Window): Click "Room X" button
    QT App (Room Selection Window)->>System Shell (via QProcess): Run "roomX.sh" script
    Note over System Shell (via QProcess): Script initiated by UI
    System Shell (via QProcess)-->>Robot System (Placeholder): (Eventually) Send Navigation Goal
```

This sequence shows how your clicks in the UI translate into an action (running a script) that will eventually tell the robot where to go.

Files like `mainwindow.h`, `mainwindow.cpp`, and `mainwindow.ui` are often created by default when starting a QT project, especially if using the visual designer tool. While they exist in the project structure (`QT App/ROS_Interface`), the core logic described above is implemented directly in `main.cpp` using custom classes (`CentralButtonApp`, `RoomSelectionWindow`). The `.pro` files (`ROS_Interface.pro`, `ROS_Interface.pro.user`) are project configuration files used by the QT build system (QMake) to know how to compile the application. For a beginner, understanding `main.cpp` gives you the main picture of the UI's code structure and behavior.

### Conclusion

In this chapter, we explored the User Interface (QT App). We learned that it's a graphical tool built with the QT framework, designed to let a human operator easily select a destination for the robot. We walked through how a user interacts with the app, from starting it to choosing a room. We also looked under the hood at the C++ code (`main.cpp`) to understand how buttons are created, how they trigger actions, and how the UI initiates the command to the robot system by running a shell script.

Now that we know how to tell the robot where to go, the next logical step is to understand the robot itself and how we can test its movements and capabilities in a virtual environment. In the next chapter, we will dive into the **Robot Model & Simulation**.

[Robot Model & Simulation](03_robot_model___simulation_.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/QT App/ROS_Interface/ROS_Interface.pro), [[2]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/QT App/ROS_Interface/ROS_Interface.pro.user), [[3]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/QT App/ROS_Interface/main.cpp), [[4]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/QT App/ROS_Interface/mainwindow.cpp), [[5]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/QT App/ROS_Interface/mainwindow.h), [[6]](https://github.com/ibrahimmansur4/Landmark-based-Localization-for-Indoor-Delivery-Robot/blob/80ae521b0c4e74154b70451bbf3d657d22b51db2/QT App/ROS_Interface/mainwindow.ui)</sup></sub>