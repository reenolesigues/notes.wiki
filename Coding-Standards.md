# Java Development Coding Standards

## File Names
All java classes start with capital letters and a .java file extension

## Java Source Files
All java source files must have the following
* Single public class or interface
* Default or hiding constructor for utility classes
* Access modifiers
* Beginning comments

## Comments
Add a comment prior to class definition describing an overview of its functionalities

## Package and Import Statements
First line must be the package name followed by the import statements

## Wrapping Lines
When an expression will not fit on a single line, break it according to these general principles:
* Break after a comma
* Break before an operator
* Prefer higher-level breaks to lower-level breaks
* Align the new line with the beginning of the expression at the same level on the previous line
If the above rules lead to confusing code or to code that's squished up against the right margin, just indent 8 spaces instead.

## Placement
Declarations are only put at the beginning of blocks. (A block is any code surrounded by curly braces "{" and "}".)
