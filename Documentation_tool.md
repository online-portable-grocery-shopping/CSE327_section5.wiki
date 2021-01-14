##  phpDocumentor
 PhpDocumentor is an open-source documentation generator written in PHP. It automatically parses PHP source code and produces readable API and source code documentation, based on PHPDoc-formatted comments and the structure of the source code itself. It supports documentation of both object-oriented and procedural code.<br>
## Installing process on Ubuntu
1. If you are using windows, it would be so easy to install PhpDocumentor on Ubuntu. So here is the installation link of Ubuntu on Windows.<br>
https://www.youtube.com/watch?v=X-DHaQLrBi8&fbclid=IwAR0S_prR2RzXiWpoeBvghwjh7tJnDkMIi1RIOtVfN5b5QPYuz36yaxULzBg <br>
2. Then install PHP on Ubuntu. So here is the installation link of Php on Ubutu.<br>
https://www.youtube.com/watch?v=xAU3Tb7mm80<br>
Then run the command "php --version" to ensure the php is installed.
3. On Ubuntu command prompt go to the project directory and follow the installing Phpdocumentor part by phar on this link .
https://docs.phpdoc.org/3.0/guide/getting-started/installing.html<br>
After downloading the phar file put the file on the project directory, then run a command on the project directory through Ubuntu cmd. The command is " $ php phpDocumentor.phar -d . -t docs/api "
. If you face any error like "the extension "simplexml". Enable it or install a    polyfill." , then close the Ubuntu Cmd and open Ubuntu cmd again & run this command " $ sudo apt-get install php-xml ". After that again go to the project directory through Ubuntu cmd and run the command again on this directory " $ php phpDocumentor.phar -d . -t docs/api ". 
4. Hopefully it will run smoothly and create a folder docs/api on your project directory. Go there docs/api and open index.html file .So finally you can find your project documentation by Phpdocumentor tool there.<br>
## Source code for documentation with comments
![documentation commenting sample 3](https://user-images.githubusercontent.com/48946327/104615111-19633980-56b3-11eb-8076-d7f26750c8a1.PNG)
<br> 

## Final scenario of documentation
![documentation sample 1](https://user-images.githubusercontent.com/48946327/104616303-5419a180-56b4-11eb-80a7-ce9122813c33.PNG)
 
## Documentation HTML format(Sample output)
**Open  docs/api/index.html  file from project directory**
![documentation sample 2](https://user-images.githubusercontent.com/48946327/104615670-a73f2480-56b3-11eb-8a62-c15084bbfd74.PNG) <br>






 
