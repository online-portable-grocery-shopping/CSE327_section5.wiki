# Unit testing tool

## PHPUnit
PHPUnit is a framework independent library for unit testing PHP. Unit testing is a method by which small units of code are tested against expected results. With unit testing we test each component of the code individually. All components can be tested at least once. A major advantage of this approach is that it becomes easier to detect bugs early on. The small scope means it is easier to track down the cause of bugs when they occur.

## Installing PHPUnit on windows
## Step I: Create a directory named bin in C drive.
## Step II: Now add the path C:\bin to your environment.
1.To do this click on Windows icon and right click on Computer and then select Properties.<br>
2.Then click on Advanced system settings -> Advanced -> Environment Variables. <br>
3.In the System variables section scroll down and select the line where the Variable column value is Path. Click on Edit.<br>
4.Now add (append at the end) ;C:\bin at the end.
## Step III: Download phpunit phar file to C:\bin folder.
1.If you are PHP 7 then download the phar file from [phar file](https:// phar.phpunit.de/phpunit-6.2.phar). Else if you are using PHP 5.6 then download the phar file from [phar file](https:// phar.phpunit.de/phpunit-5.7.phar.) <br>
2.Once downloaded rename the file to phpunit.phar and move it to C:\bin folder.
## Step IV: Create a batch script phpunit.cmd
1.Open command prompt. Type cd C:\bin and hit enter. <br>
2.Then type echo @php "%~dp0phpunit.phar" %* > phpunit.cmd and hit enter. <br>
3.To verify PHPUnit has been installed type phpunit --version in command prompt. You should get something like PHPUnit x.y.z by Sebastian Bergmann and contributors.