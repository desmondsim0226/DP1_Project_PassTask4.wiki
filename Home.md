Welcome to the DP1_Project_PassTask4 wiki!

# Project Details

## Team Details
For our team, all the members were taking the unit, SWE20001 Development Project 1 - Tools and Practices. There is a total of three members in the team which are Joey Tan Tzy Wei (101214653), Chan Kwang Yung (101215067) and Desmond Sim Wei Jiunn (101214462). The team is required to experience the value of a clear and focused meeting process which means the team will have a meeting using a specified process that aims to improve the productivity and analyze the project, the team also required to utilize tools that support it. For this project meeting, there are several roles that are going to distribute among the team and work for the roles respectively. For example, one of the roles will be taken by one of the team members is the Chair as known as the Team Leader. The jobs for the chair are responsible for the project meeting as in following the meeting process steps and chairs the meeting. Other than that, the team leader also needs to circulate the agenda before the meeting. Next, the other role for the project meeting task will be the Minute taker as known as the Deputy Team Leader which needs to records the meeting and take part and is responsible for the circulation of meeting minutes as well as the agenda for the meeting. Moreover, one of the team members will be the normal member and also acted as secretary to assist the team in every work or task since the project meeting task only has two roles in it. Within the several roles, Chan Kwang Yung plays the roles of the Chair, Joey Tan Tzy Wei act as the Minute Take and lastly, Desmond Sim Wei Jiunn will be the Secretary or normal member.


## Goal / Instruction

For the project title, it is provided and named as Snake. Within the task, the team will be able to understand the program on how it works by analyzing the project. The team needs to test the current which is the original program to find whether which part of the codes does and the function of it. Other than that, the team also needs to work together by following the meeting process steps that have been given to find any issues or bugs appear within the current program.
Next, the team also has to create a new repository in Github for the program and it is set as public which is required for creating a wiki page. The wiki page consists of a simple introduction to the game and project details. Moreover, the Wiki page also used to document the issues discovered and the changes made of the team. Furthermore, the team are required to document the state of the current code base which means adding some comments to the codes that have been found any issues or bugs and produce a report to explain what each part of the code's function. To sum up, these are our team's goal that the team will need to achieve it together by showing the involvement of each team member and individual contribution to the project.

## Bugs of the Game Code
* The code is putting together, didn't separate the attributes and behavior.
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
