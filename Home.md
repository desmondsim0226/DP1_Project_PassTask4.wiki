Welcome to the DP1_Project_PassTask4 wiki!

# Project Details

## Team Details
A total of three members are involved in this project which are Joey Tan Tzy Wei (101214653), Chan Kwang Yung (101215067) and Desmond Sim Wei Jiunn (101214462). For this project meeting, several roles were assigned to each team member. The role of the Chair also known as the Team Leader. The chair is responsible for the mediating the project meeting, and also brief about the agenda before the meeting. Next, there is the role of the minute taker also known as the Deputy Team Leader which needs to records the meeting minutes and is responsible preparing the agenda for the meeting. Moreover, one of the team members will be the normal member and assist the team in every work or task. Within the several roles, Chan Kwang Yung plays the roles of the Chair, Joey Tan Tzy Wei is the Minute Take and Desmond Sim Wei Jiunn is a normal member.


## Goal / Instruction

The team is given the project titled, Snake. The team is tasked to understand the program and how it works by analyzing the codes slowly. The team needs to test the current program to find any errors, bugs or missing parts of the program. All of this will have to be done through an official meeting where there will be agendas to be met and minutes to be taken down.  
Next, the team also has to create a new repository in Github for the program. The wiki page consists of a simple introduction to the game and project details. Moreover, the Wiki page also used to document the issues discovered and the changes made of the team. Furthermore, the team is required to add some comments to the codes to give some explanations and possibly some issues or bugs and produce a report from it. All in all, these are the team's goal will require the team to show involvement of each team member in contributing for the project.

# List of functional issues:
1.	The game is not visually appealing
2.	The gameplay feels a bit boring
3.	Some objects in the game are not displayed clearly
4.	The food timer is too fast, making the food change positions too quickly 
5.	The snake moves vertically faster than when it moves horizontally
6.	The player can’t keep track of the score while in-game and can only know during the end


# Bugs of the Game Code
There are several times that the team has tried up the Snake game and tried to run it. Everything was fine during the game is running. After the testing, the team has come out with some issues and bugs for the Snake game which is the scoring system.

Example:

_Figure 1_
<img src= "https://user-images.githubusercontent.com/44191364/79187209-49dd2500-7e4e-11ea-8c84-b598a37b15e9.PNG" />
The score is 0 when the player did collect the food

_Figure 2_
<img src = "https://user-images.githubusercontent.com/44191364/79187565-341c2f80-7e4f-11ea-8abf-b0a059720ca6.PNG" />

_Figure 3_
<img src ="https://user-images.githubusercontent.com/44191364/79187620-6168dd80-7e4f-11ea-98e5-cc6f95b3cd68.PNG" />
Figures 2 and 3 show that the team has tried up the game and collected the same amount of food, the game over screen will show up after the player loses the game either by the snake colliding with itself or the snake colliding with obstacles. The bugs will be the scoring system, it is not consistent and will confuse the player's game experience.


this is the game over scene after the player loses the game either by the snake colliding with itself or the snake colliding with obstacles



# Code (Snake Game)
The code is complete and functional but it is not perfect. Ideas and improvement can be added into the code to make it better.

The code is a Snake Game whereby the player takes control of a snake to avoid obstacles and eat as much food as possible.

# Coding Standards
## Code formatting
* Indent codes to separate and show where the control structures such as loop
* Functions in the same page are separated with whitebars 
* Codes will a have comments to explain the functions
* Example:

            foreach (Position obstacle in obstacles)
            {
                Console.ForegroundColor = ConsoleColor.Cyan;
                Console.SetCursorPosition(obstacle.col, obstacle.row);
                Console.Write("=");
            }

            Queue<Position> snakeElements = new Queue<Position>();
            for (int i = 0; i <= 5; i++)
            {
                snakeElements.Enqueue(new Position(0, i));
            }

    The function is separated by whitespace with proper indent.

## Naming
* Variable names are consistent and has the same naming scheme
* Variable name will start will lower case letters
* Variable name with 2 words will either get separated with underscore(_) or the second letter starts with upper case letter
* Example:

            byte down = 2;
            byte up = 3;
            int lastFoodTime = 0;
            int foodDissapearTime = 8000;
            int negativePoints = 0;

## Object-Oriented Programming
* Split class into different class file along with its attributes
* Use main to create objects based on the class
* Class can be used as templates to create objects from it
* Easier to maintain the program
* Example:

          class Program
          {
                //the main compiler
                static void Main(string[] args)
                {  
                    byte right = 0;
                    byte left = 1;
                    byte down = 2;
                    byte up = 3;
                    int lastFoodTime = 0;

The class Program should be separated from the main and make a new class file called Program. The main will initialized or create objects instead of initializing variables such as lastFoodTime. lastFoodTime will be initialized in Program class. 