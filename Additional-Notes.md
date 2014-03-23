* The Graphical Ram has been developed and tested with Java 1.7 on Windows and Ubuntu.
* There are arithmetic overflows and underflows. That means, if a number becomes too small or too high to be represented as an Integer, it will change its sign.
* Whitespaces (empty spaces and tabs) in lines are not important, newlines are. Lines of a program may not spread over lines.
* Empty lines will be skipped.
* The following messages can appear with an explanation:
    * “No possibility to compute further. Is the syntax correct?” means that the current line is usually not in Ram syntax. The Ram will not switch to the next line.
    * “Error. End of program reached, but HALT is missing.” is returned when the last line of the program has been passed and there was no HALT command.
    * "Syntax not allowed: Left element of an assignment may not be a constant." means exactly that. It was detected that the element before the assignment sign (:=) was a constant, but it has to be a register (direct or indirect).
* The registers in the upper part of the user interface are being added in a straight line, which can extend beyond the currently shown surface.