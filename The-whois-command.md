# How To WHOIS From A Windows Command Prompt

Have you ever wondered who owns a particular domain name? Have you ever wanted to purchase a domain name and wanted to know if the domain was available?

Every domain name (e.g., techjunkie.com) is owned by a person, company, or organization. When the domain purchaser registers the domain name, they enter their contact information into a database called a database of Top Level Domains (TLD’s) such as .com, .net, and .org domains

## Run WHOIS from a Windows command prompt

Windows Whois is a simple executable so there’s no need to install anything:

**_Open a Windows command prompt_**
**_Type whois -v example.com_**
**_Whois will return the output to the terminal_**

![image](https://github.com/martinbozhurski5/portfolio/assets/148116147/167f55c4-4576-4635-ace3-4f9ced15a656)

Because this is a text-based service, there will be something of a “wall of text” output from your whois program, but in that listing, you will see all the same information as you would see from a web-based search: who owns the domain, when it was registered and who with, when it is due for renewal, who the domain is registered to and all sorts of other information about that domain.

To make the Whois output easier to read, redirect its output to a text file that you can then scroll through using a common text editor such as Notepad or Notepad++. Here’s how to write the Whois output to a text file.

From the command prompt, simply type the following (replacing example.com with the domain you’d like to query):

`whois -v example.com > example.txt`