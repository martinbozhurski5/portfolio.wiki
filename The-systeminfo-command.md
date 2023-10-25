# The systeminfo command

When you type systeminfo in the command prompt and hit enter, it provides various details including but not limited to:

1. Host name: It provides the name of the host system.
2. OS version: It provides information about the Windows version installed in the system.
3. Manufacturer: This option provides information about the system’s manufacturer.
4. Installed Physical Memory: It provides information about the total physical memory installed in the system.
5. Available Physical Memory: It shows the amount of physical memory available for use.
6. Virtual Memory: Total and Available: It provides information about the total and available virtual memory in the system.
7. System Locale: It provides information about the system’s locale settings.
8. Time Zone: It provides the system’s time zone information.
9. Network Card: It provides information about the network card.
10. Hotfix(s): It provides information about the installed Windows hotfixes (patches).
11. System Boot Time: It provides information about the last boot time of the system.


The command can be customized using various switches. For example, the /FO switch is used to format the output into a certain format (like CSV, LIST, or TABLE), and the /NH switch is used to remove the column header from the output.

The syntax for using the systeminfo command is:

`systeminfo [/s Computer [/u Domain\User [/p Password]]] [/fo {TABLE|LIST|CSV}] [/nh]`

![image](https://github.com/martinbozhurski5/portfolio/assets/148116147/8ff52e65-0c06-4164-a7c7-d6d89dfab3e3)
