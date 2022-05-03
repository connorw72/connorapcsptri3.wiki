The overall purpose of the program is to test users on their knowledge of the two most common pets, cats and dogs. Pets are a big part of my life and always have been, so I chose to use this as a way to spread information on pets and spread my love of pets. I do not know where my life would be without pets, especially dogs, so I figured this was a good way to apply something I learned to something I love.

The video demonstrates the jeopardy game as a whole. The button is pressed to make the question appear, then the user types in their answer and is told whether they are right or wrong, and get points for it.

The input of the program demonstrated in the video is what the user types in as the answer. The output is telling the user whether or not their answer was right, and how many points they get added or subtracted.




The name of the list being used in the response is ask.

The data in the list represent the questions in the program. These are the questions that the user answers, which is a main function in this jeopardy game. These are the questions that are shown after a button is clicked. 

The program code manages complexity because it holds all of the lengthy questions in one place. Using a list, the questions can be held and do not take up as much space. It was written this way so that the questions could be identified in a simpler way. If it was written differently each question would have to be written separately elsewhere, and have to be retyped ever single time it needs to be shown to the user. Containing the questions in a list makes it much easier to call to each question. This way, the questions only take up space inside of this list and are not a nuisance elsewhere in the code. It is much easier for the programmer to navigate the code when all of these questions are contained inside of this list. It could be written differently in this way, but using the list makes everything much more organized.



The procedure checks through the user answer to determine what action comes next within the game. It contributes to the overall functionality of the program as it creates the game, checking the user answer to see if they are right or wrong and how many points they get.

The value of the user answer is assigned to a variable, as well as a score that starts at 0. As the procedure is ran, this variable is checked. The variable is first checked to see if the user entered the value "true". If the value was true, a certain number of points are added to the score, and the user is told they are right, as well as how many points are added. If the value is not "true", the program checks if the variable was entered as the value "false". If the value is false, a certain number of points are taken away from the score,  and the user is told they are wrong, as well as how many points are subtracted. If the value entered is not "true" or "false", the user is told that they have given an invalid input, and that the input must be "true" or "false".

The first call checks the variable useranswer to check if the value that the user entered meets a certain parameter. In the first call, the user must have answered as "true", in order for this part of the code to execute.

The second call also checks the variable useranswer to check if the value that the user entered meets a certain parameter. In the second call, if the user has answered "false", the code is executed.

The first call tests whether or not the user entered the value "true".

The second call tests whether or not the user entered the value "false".

The result of the first call is that 300 points are added to the score. The user is notified that they have answered the question correctly, and that they have been given +300.

The result of the second call is that 300 points are subtracted from the score. The user is notified that they have answered the question incorrectly, and that they have gotten -300 points taken from their score.




