# Introduction to netstat: what is netstat and how does it work?

netstat provides statistics about all active connections so you can find out which computers or networks a PC is connected to. You can use the network tool for Windows, Linux, and macOS conveniently via the command line.

## How does netstat work?


![image](https://github.com/martinbozhurski5/portfolio/assets/148116147/de035c4a-486a-4978-ae3d-49985b5f0e50)



In Windows operating systems, you can use the netstat services via the command line (cmd.exe). So, in Windows you need the command prompt, which you can start at any time via “Run” by pressing the key combination [[Windows key](https://www.ionos.com/digitalguide/websites/web-development/windows-button/)] + [R] and entering “cmd”. In macOS and Linux, launch the Terminal to use the network tool.

The syntax of netstat’s commands varies from system to system. However, it basically has the following pattern:

netstat [-a] [-b] [-e] [-f] [-n] [-o] [-p Protocol] [-r] [-s] [-t] [-x] [-y] [Interval]
Typical for the listing of the parameters is a preceding hyphen (-), which you only have to put in front of the first link when combining several options:

netstat [-OPTION1] [-OPTION2] [-OPTION3] …

## netstat commands using Windows as an example


[OPTION] | Command | Description
-- | -- | --
  | netstat | Standard listing of all active connections
-a | netstat -a | Displays all active ports
-e | netstat -e | Shows statistics about your network connection (received and sent data packets, etc.)
-i | netstat -i | Brings up the netstat overview menu
-n | netstat -n | Numerical display of addresses and port numbers
-p protocol | netstat -p TCP | Displays the connections for the specified protocol, in this case TCP (also possible: UDP, TCPv6, or UDPv6)
-q | netstat -q | Lists all connections, all listening TCP ports, and all open TCP ports that are not listening
-r | netstat -r | Displays the IP routing table
-s | netstat -s | Retrieves statistics about the important network protocols such as TCP, IP, or UDP