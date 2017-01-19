# Welcome to the RobotAPI wiki!
You can find guides and references to the RobotAPI here.

## What is RobotAPI?
RobotAPI is a program that wraps the annoying, convoluted syntax of the CLinkbotI class into a more simpler, clearer and readable syntax. It also has bonus functions that helps you program complex actions in one line of code.

### CLinkbotI code 👎 

    double radius = 1.75;

    CLinkbotI robot;
    robot.driveDistance(10, radius);


### RobotAPI code 🥇 
    double radius = 1.75, trackwidth = 3.69

    Robot robot = Robot(radius, trackwidth);
    robot.driveDistance(10);
