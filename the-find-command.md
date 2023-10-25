# How to Use Find from the Windows Command Prompt

### Find’s Switches and Parameters

As with every command prompt based tool in Windows, there are certain switches and parameters you will need to know in order to use the tools effectively. These are listed and explained below.

`/v` – This switch will show any lines that don’t contain the string of words you specified.

`/c` – This switch tells the find tool to count how many lines contain your search terms.

`/n` – This switch shows the numbers that correspond with the lines.

`/i` – This switch tells find to ignore the case of text you are searching for.

In addition to these switches, there are two parameters which you can specify with this tool.

"String" – The string will be the words you are searching for in your documents. You must always remember to keep this secrtion surrounded by quotation marks, otherwise your command will return an error.
Pathname – This parameter is where you will specify the location that you want to search. This can be as broad as listing a drive or as specific as defining a single or multiple files. If you don’t specify a path, FIND will ask you for text input or may accept text piped from another command. When you are ready to end the manual text input, you can press “Ctrl + Z.” We will discuss this more later.
Find’s Syntax
Like every tool in windows, you will need to know how to enter your commands. The syntax below is the perfect model.

`FIND [SWITCH] "String" [Pathname/s]`


Depending on your command, you will receive one of three %errorlevel%  responses.

_**0 – The string you were searching for was found.**_
_**1 – The string you were searching for was not found.**_
_**2 – This means you had a bad switch or your parameters were incorrect.**_
