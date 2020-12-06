  # Php coding standard <br>
 ## Introduction: <br>
•	Coding standards are the set of guidelines defined for a specific language that recommend style, practices to be followed for each piece of code in a programming language. <br>
•	Normally it includes guidelines for naming conventions for variables, formatting and indentations, comments, file naming etc.
 ## Why coding standards? <br>
•	Your peer programmers have to understand the code you produce. A coding standard acts as the blueprint for all the team to decipher the code. <br>
•	Simplicity and clarity achieved by consistent coding saves you from common mistakes. <br>
 ## Guidelines for coding standards:
<b>Closing PHP Tag:</b> <br>
•Files containing only php code should always omit the closing PHP tag(?>).This prevents many of the elusive white screens of death. <br>
<b>File Naming Conventions:</b> <br>
•Al file names must be all lower case. No exceptions. <br>
<b>Class name: <br> </b>
•Class names should use underscores to separate words, and each word in the class name should begin with a capital letter. <br>
  For example: <br>
__Class User_customer <br>
__{ <br>
__} <br>
## Methods Name:
•	like class names.method names should use underscores to separate words. <br>
•	Method names should be all lower case. <br>
<b>For example: <br> </b>
__Class user_Admin <br>
__{ <br>
Public function get_data($name,$data)
{
//some code here
}
}
Variables name:
•	Variable names should be concise and contain only lower-case letters and underscores.
•	Loop iterators should short, preferably a single character.
For example:
$first_name
$last_name
For($i=0; $i<$max;$i++)
Control Structures:
•	The structure keyboards such as if, for, foreach, while, switch should be followed by a space as should parameter/argument lists and values.
•	Braces should be places on a new line, and break should have the same tab as its case.
For example:
If($arg==true)
{
//do something here
}
Elseif($arg===null)
{
//do something else here
}
Else 
{
//catch all do something
Here
}

For($i=0;$i<$max;$i++)
{
//loop here
}

Switch($var)
{
Case ‘value1’:
//do something here break;

Default:
//do something here
Break;

