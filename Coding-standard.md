                                                              #   Php coding standard
                          ##    Introduction:
•	Coding standards are the set of guidelines defined for a specific language that recommend style, practices to be followed for each piece of code in a programming language.
•	Normally it includes guidelines for naming conventions for variables, formatting and indentations, comments, file naming etc.
                    ##       Why coding standards?
•	Your peer programmers have to understand the code you produce. A coding standard acts as the blueprint for all the team to decipher the code.
•	Simplicity and clarity achieved by consistent coding saves you from common mistakes.
                            ## Guidelines for coding standards:
****Closing PHP Tag:
•	Files containing only php code should always omit the closing PHP tag(?>).This prevents many of the elusive white screens of death.
****File Naming Conventions:
•	Al file names must be all lower case. No exceptions.
****Class name:
•	Class names should use underscores to separate words, and each word in the class name should begin with a capital letter.
                                     	****For example:
`` __Class User_customer
{
} 
****Methods Name:
•	like class names.method names should use underscores to separate words.
•	Method names should be all lower case.
****For example:
`__`Class user_Admin <br>
{  <br>
Public function get_data($name,$data) <br>
{ <br>
//some code here <br>
} <br>
} <br>
****Variables name:
•	Variable names should be concise and contain only lower-case letters and underscores. <br>
•	Loop iterators should short, preferably a single character. <br>
****For example: <br>
`__`$first_name<br>
_``_$last_name <br>
_``_For($i=0; $i<$max;$i++)<br>
****Control Structures:
•	The structure keyboards such as if, for, foreach, while, switch should be followed by a space as should parameter/argument lists and values.<br>
•	Braces should be places on a new line, and break should have the same tab as its case.<br>
``For example:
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

