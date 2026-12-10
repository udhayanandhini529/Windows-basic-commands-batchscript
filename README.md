# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT
<img width="353" height="92" alt="image" src="https://github.com/user-attachments/assets/a51b576e-a68f-4b84-b3c9-09fc8fe63cb8" />

Remove the directory "my-folder"

## COMMAND AND OUTPUT

<img width="306" height="80" alt="image" src="https://github.com/user-attachments/assets/afe2923f-6655-4d37-869c-8436521692e4" />

Create the file Rose.txt

## COMMAND AND OUTPUT

<img width="367" height="101" alt="image" src="https://github.com/user-attachments/assets/a5f7049e-9334-4a01-bdea-2c6c57e07459" />

Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT
<img width="453" height="92" alt="image" src="https://github.com/user-attachments/assets/102686b0-7619-4907-8278-0aac56dbbd8f" />

Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
<img width="459" height="104" alt="image" src="https://github.com/user-attachments/assets/e84fa177-6f74-4416-b150-2215dd7cd331" />

Remove the file hello1.txt

## COMMAND AND OUTPUT
<img width="459" height="104" alt="image" src="https://github.com/user-attachments/assets/2a3096ce-ee7e-4839-bf22-ea135826e3fc" />

List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT
<img width="430" height="188" alt="image" src="https://github.com/user-attachments/assets/d3d109fd-72aa-4181-b3a4-3bbf92221bc8" />

List out all the associated file extensions 

## COMMAND AND OUTPUT
<img width="392" height="221" alt="image" src="https://github.com/user-attachments/assets/72b6e8dc-1746-43e7-88db-e20229440eb3" />


Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".

## OUTPUT
<img width="389" height="134" alt="image" src="https://github.com/user-attachments/assets/bfa53b00-696a-46f1-a4f7-f07c4b596f26" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT

<img width="469" height="202" alt="image" src="https://github.com/user-attachments/assets/078ff421-1341-4821-8e21-606803ffbec7" />



Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.

## OUTPUT

<img width="358" height="158" alt="image" src="https://github.com/user-attachments/assets/3df129e6-d631-470d-b392-70b7d2b90a18" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT
<img width="394" height="89" alt="image" src="https://github.com/user-attachments/assets/84c106a2-d40b-4608-b63f-bdae17a961cb" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT

# RESULT:
The commands/batch files are executed successfully.

