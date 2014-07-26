The Graphical Ram can be started by executing the jar File.
The graphical user interface is illustrated below.

![Screenshot of the Graphical RAM](https://raw.githubusercontent.com/Pschroet/graphical-ram/master/wiki/Screenshot.png)

1. is the button to add registers. These will be created on the screen and in the underlying Ram interpreter.
2. is the text area which contains the current program. It can be loaded or written into the text area right away. If there are any changes before or during the execution, the program will be reloaded. Next to the program area there is an arrow which shows the current line.
3. is the register line. The register count starts at 0 and a tooltip shows the name and number of the registers, if you hover the mouse pointer of it for a moment.
4. is the calculation of the Unified Cost Measure (UCM), divided in current cost for commands and memory as well as the total costs of both, and the Logarithmic Cost Measure (LCM), divided in current and total costs. Current means the costs of the last computed line.
5. is the row of buttons. The “Reset Program” button resets the program to the last saved status. The stats will be saved if a program is loaded by File->Load. The “Compute Current Line” button computes the current line, calculates the costs and goes to the appropriate line according to the program. The “Compute Program” button computes the whole program as far as possible. The last element is the output field, which shows information to the last operation.
6. opens the log. All messages which are shown in the output field (see element 5), are saved here.

Load Programs is used to load files which contain registers and a program. Every time a program file is loaded, the file will be shown in Last Loaded Programs, up to ten files will be saved in this fashion. Save Program can be used to save the current program.
![Screenshot of the Graphical RAM Menu](https://raw.githubusercontent.com/Pschroet/graphical-ram/master/wiki/Screenshot1.png)

Reset Program erases the current program and registers. With Check Syntax the syntax of the current program is checked, including mentioning missing registers.
![Screenshot of the Graphical RAM Menu](https://raw.githubusercontent.com/Pschroet/graphical-ram/master/wiki/Screenshot2.png)

The log contains all messages issued.
![Screenshot of the Graphical RAM log](https://raw.githubusercontent.com/Pschroet/graphical-ram/master/wiki/Screenshot3.png)