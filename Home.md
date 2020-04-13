Welcome to the DP1_Project_PassTask4 wiki!

# Project Details

## Team Details
A total of three members are involved in this project which are Joey Tan Tzy Wei (101214653), Chan Kwang Yung (101215067) and Desmond Sim Wei Jiunn (101214462). For this project meeting, several roles were assigned to each team member. The role of the Chair also known as the Team Leader. The chair is responsible for the mediating the project meeting, and also brief about the agenda before the meeting. Next, there is the role of the minute taker also known as the Deputy Team Leader which needs to records the meeting minutes and is responsible preparing the agenda for the meeting. Moreover, one of the team members will be the normal member and assist the team in every work or task. Within the several roles, Chan Kwang Yung plays the roles of the Chair, Joey Tan Tzy Wei is the Minute Take and Desmond Sim Wei Jiunn is a normal member.


## Goal / Instruction

The team is given the project titled, Snake. The team is tasked to understand the program and how it works by analyzing the codes slowly. The team needs to test the current program to find any errors, bugs or missing parts of the program. All of this will have to be done through an official meeting where there will be agendas to be met and minutes to be taken down.
Next, the team also has to create a new repository in Github for the program. The wiki page consists of a simple introduction to the game and project details. Moreover, the Wiki page also used to document the issues discovered and the changes made of the team. Furthermore, the team is required to add some comments to the codes to give some explanations and possibly some issues or bugs and produce a report from it. All in all, these are the team's goal will require the team to show involvement of each team member in contributing for the project.
## Bugs of the Game Code
* The code is put together, didn't separate the attributes and behavior.
* Example 1.1:

                struct Position
                {
                   public int row;
                   public int col;
                   public Position(int row, int col)
                {
                   this.row = row;
                   this.col = col;
                }
                //this is a structure type entity which holds the data for various positions which will be used as the coordinates on the console screen
                }

* Example 1.2:

                Position food;
                do
                {
                    food = new Position(randomNumbersGenerator.Next(0, Console.WindowHeight),
                    randomNumbersGenerator.Next(0, Console.WindowWidth));
                }
                while (snakeElements.Contains(food) || obstacles.Contains(food));
                Console.SetCursorPosition(food.col, food.row);
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.Write("@");


* Attribute should code at other file (create and differentiate parameters, property and access modifiers.)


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
