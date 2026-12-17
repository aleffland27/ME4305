# Romi on Track

**Team Lightning McQueen · ME 4305**  
Melina Hoffmann and Alyssa Effland

Romi on Track is an autonomous robot project built around a two-wheel Romi navigating a taped course. The robot follows lines, changes lanes, uses a bumper to locate a wall, completes a clockwise lap, and returns to the finish in reverse.

The project website explains the route, controls, sensor calibration, and test results. It also includes three full demonstration runs and a downloadable snapshot of the robot code.

## Project highlights

- **Line following:** A 13-channel infrared sensor array detects the tape. The controller uses the weighted sensor readings to adjust the left and right wheel speed requests.
- **Motor control:** Separate wheel tasks use encoder feedback, an observer, and PI control to track the requested speeds. The motor tasks are scheduled every 10 ms.
- **Navigation:** The maze controller combines line sensing, wheel motion, IMU heading and yaw rate, and bumper inputs to move through the course.
- **Cooperative scheduling:** Four tasks handle the two motors, navigation, and the user interface. The navigation task is scheduled every 30 ms.
- **Calibration:** Saved black and white sensor readings help the robot distinguish the tape from the floor under the current lighting conditions.

## Course strategy

1. Leave the first line and find the second line.
2. Follow the course and approach the wall until a bumper makes contact.
3. Navigate to the cross and perform the programmed forward and reverse movements.
4. Complete a clockwise lap and find the return line.
5. Follow the return line, turn, and reverse into the finish.

The project website shows the complete programmed sequence and explains how each move ends.

## Robot code

The website's **Under the hood** section includes a downloadable source snapshot. The snapshot contains timestamped copies of the project files, including:

| File | Role |
| --- | --- |
| `main` | Configures and starts the project and contains the programmed route. |
| `maze_controller` | Executes the lane change and course movements. |
| `taskmotor` | Runs a speed-control task for each wheel. |
| `TaskUser` | Handles the user interface and run commands. |
| `linesense` and `line_calibration` | Read and calibrate the line sensor array. |
| `encoder`, `motordriver`, and `observer` | Support wheel feedback and motor control. |
| `imu_driver` and `bump` | Support heading, turning, and bumper input. |

The snapshot also contains calibration JSON files and a second main file, `REAL MAIN.py`. The website identifies differences between that file and the timestamped main used to describe the route. The robot code is intended for the project's hardware and MicroPython environment; it is separate from the website. The snapshot is a reference copy, not a ready-to-run installation: several filenames are timestamped, and dependencies such as `cotask` are not included.

## Results

Romi completed the entire course on the official final run. Testing showed that infrared sensor readings changed with room lighting, so checking and updating calibration against the actual floor and tape was an important part of reliable navigation.
