  # Php coding standard <br>
 ## Introduction: <br>
•	Coding standards are the set of guidelines defined for a specific language that recommend style, practices to be followed for each piece of code in a programming language. <br>
•	Normally it includes guidelines for naming conventions for variables, formatting and indentations, comments, file naming etc.
 ## Why coding standards? <br>
•	Your peer programmers have to understand the code you produce. A coding standard acts as the blueprint for all the team to decipher the code. <br>
•	Simplicity and clarity achieved by consistent coding saves you from common mistakes. <br>
 #  Guidelines for coding standards:
## <b>Closing PHP Tag:</b> <br>
•Files containing only php code should always omit the closing PHP tag(?>).This prevents many of the elusive white screens of death. <br>
## Comments 
 For comments we will use  (/* */) format.<br>
## Indentation
we will use 4 spaces and won't use any tab because different computers use different setting for tab.<br>
**Example:**<br>
If($arg==true) <br>
{<br>
....//do something here<br>
}<br>
Else($arg===null)<br>
{<br>
....//do something else here <br>
}<br>
## Spacing
Place a space between operators, assigments ("=") and their operands.<br>
**Example:**<br>
$x = ($a + $b) * $c / $d + foo();<br>
## <b>File Naming Conventions:</b> <br>
•All file names must be all lower case. No exceptions. <br>
## <b>Class name: <br> </b>
•Class names should not have underscores to separate words, and each word in the class name should begin with a capital letter. <br>
 <b> For example: <b><br>
Class UserCustomer <br>
{ <br>
} <br>
## Methods Name:
•	Method should have underscores to separate words, and first word in the method name should begin with a capital letter and second word should begin with a lower letter. <br>
<b>For example: <br> </b>
Class UserAdmin <br>

Public function get_data($name,$data) <br>
{<br>
//some code here <br>
} <br>
} <br>
## Variables name: <br>
•	Variable names should be concise and contain only Upper-case letters of first word and underscores between two word .<br>
•	Loop iterators should short, preferably a single character.<br>
<b>For example: <b><br>
$First_name <br>
$Last_name <br>
For($i=0; $i<$max;$i++) <br>
## Control Structures: <br>
•	The structure keyboards such as if, for, foreach, while, switch should be followed by a space as should parameter/argument lists and values.<br>
•	Braces should be places on a new line, and break should have the same tab as its case.<br>
<b>For example:<br></b>
If($arg==true) <br>
{<br>
//do something here<br>
}<br>
Elseif($arg===null)<br>
{<br>
//do something else here <br>
}<br>
Else <br>
{ <br>
//catch all do something <br>
Here <br>
}<br>

For($i=0;$i<$max;$i++) <br>
{<br>
//loop here<br>
}<br>

Switch($var)<br>
{<br>
Case ‘value1’:<br>
//do something here break;<br>

Default:<br>
//do something here <br>
Break; <br>

