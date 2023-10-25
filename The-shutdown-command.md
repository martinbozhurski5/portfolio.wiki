# HOW TO TURN OFF COMPUTER WITH SHUTDOWN COMMAND

To shut down the computer manually with Command Prompt, use these steps:


Open Start.
Search for Command Prompt, right-click the top result, and select the Run as administrator option.
Type the following command to gracefully shut down the device after one minute and press Enter: shutdown /s
Type the following command to shut down the device after a specific time and press Enter: shutdown /s /t TIME
In the command, replace TIME for the second to wait before the device begins the shutdown process. For example, this command turns off the computer after five seconds: `shutdown /s /t 5`


_ Quick tip: You can also use "0" for the time to turn off the device immediately. If the time is greater than zero, then the /f option will be applied automatically. _


![image](https://github.com/martinbozhurski5/portfolio/assets/148116147/c976e822-b43c-498b-875f-3b9e66b1d1af)


Type the following command to shut down the computer without waiting or warning and press Enter: shutdown /p
Type the following command to shut down, forcing all apps to close without warning, and press Enter: shutdown /s /f
Once you complete the steps, the computer will execute the shutdown process depending on your specified options.

