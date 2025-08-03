# Overview Of kali Linux
## 1 Information Gathering
- Tools for information gathering in system, network, host
	- dmitry
	- ike-scan
	- legion
	- maltego
	- netdiscover
	- nmap
	- pof
	- recon-ng
	- spiderfoot
## 2 Vulnerability Analysis
- tools for finding vulnerabilities
	- legion
	- lynis
	- nikto
	- nmap
	- unix-prives
## 3 Web Application Analysis
- tools for finding vulnerabilities and exploits on website
	- burbsuite
	- commix
	- httrack
	- paros
	- skipfish
	- sqlmap
	- websqarp
	- wpscan
	- zap
## 4 database Assesment
- tools for finding vulnerabilities and exploit on databases
	- jsql injection
	- mdb-sql
	- oscanner
	- sidgusser
	- sqldict
	- sqlite data
	- sqlmap
	- sqlninja
	- sqlsus
## 5 Password Attack
- tools for exploiting password for login,websites,application,window
	- cewl
	- hashcat
	- john
	- johnny
	- ncrack
	- wordlist
## 6 Wirless Attack
- tools for exploiting wireless system like wifi,bluetooth.....
	- aircrack-ng
	- chirp
	- cowpatty
	- kismet
	- wifite
## 7 Reverse Engineering
- tools for exploiting software ,mobile application and any binary files
	- apktools
	- clang
	- clang++
	- ghidra
## 8 Exploitation tools
- tools for exploiting software, mobile, computers, websites and anything
	- armitage
	- beef xss
	- social enginnering
	- sqlmap
	- terminater
## 9 Sniffing & Spoofing
- tools for listening or hijacking networks
	- driftnet
	- hamster
	- mitmproxy
	- netsniff-ng
	- responder
	- wireshark 
## 10 POST Exploitation
- tools maintaining our access. used after exploitation
	- back-door
	- exe2hex
	- mimikatz
	- nishang
## 11 forensics 
- tools for doing researches and investigate a cyber attack
	- autopsy
	- binwalk
	- foremost
	- gelleta
	- hashdeep
## 12 Reporting Tools
- tools for report preparation . After some forensic you will get data and you will write report and those tools will help you 
	-  cutycapt
	- dradis fram
	- faraday IDE 
	- faraday 
	- maltego
## 13 Social Engineering tools
- tools used for social engineering attacks
	- backdoors
	- beef xss
	- maltego
	- social engineering
## 14 System Services
- buttons used to start some services
	- beef start
	- beef stop
	- dradis start
	- dradis stop
## 15  Usually Used Applications
- softwares for some basics purposes
	- accessories
	- graphics
	- internet
	- office
	- others
## Workspace Manager 
- Used to classify our works on different windows
## Linux Commands
- linux system uses shell to communicate with kernel and helps to excute codes
- shell is also called '' terminal ''
## The terminal have 5 parts
- username=kingo
- hostname=kali
- current directory=(~)
- privileges =$-(user), #-(root)
- command place=_
-home directory is denoted by (~)
-locale directory is denoted by (.)
-all directory is denoted by(*)
	    directory=folder
## Linux Command Basics
- on linux there are over 1000 commands but we are expected to know main and useful only
-  also those commands have their own option and arguments
what is **Commands** : is small programs that do one task well
## ls/list directory
- Synopsis
	- ls [option] file 
- Description 
	- list information about the files(thecurrent directory by default)
	- Ex ls home
## tree
- Synopsis
	- tree [folder]
- Description 
	- list information about the files and folders with tree structure (the current directory by default)
ls -l -l:listed
ls -a -a:hidden 
ls -R -R:recursive
### we can combine those together
 ls -laR
 LINUX hiddin file start with dot (.)
## cd/change directory
- synopsis
	- cd[directory ]
- Description 
	- it is used to change current working directory 
	- cd /=> root
	- cd => back to user home directory
	- cd ../.. => 2x back
	- cd folder name
	- if folder name have space we have to write folder name inside quotes"folder name"
		- cd "folder name"
## pwd/print working directory
- synopsis
	- pwd [option]
- Description 
	- it prints the path of the working the working directory starting fromthe root 
		- ex pwd
			- /home/kingo/..
## echo
- synopsis
	- echo [string]
- Description 
	- used to display lines of text or string that are passed as argument
	- echo "hello wold"
## output redirecting 
- you can write output of any command into files this is called redirecting
- to do this we will use the '>' sign
- echo 'text'>text.txt
- to append to existing file 
	- echo "append this text">> text.txt
## cat/head/tail/less
- synopsis
	- cat [file]
	- head [file]
	- tail [file]
	- less [file]
- Description 
	- are used to show the content of file 
	- head and tail will display the 10 line of the file
## touch 
- synopsis
	- touch [filename]
- description 
	- create any kind of files with the name you give it with empty inside
## mkdir/make directory
- synopsis
	- mkdir [directory name, ... ,....]
	- mkdir -p folder1/folder/...
- description 
	- creates folder with the name you give it
	- don't forget to add "" when the folder name have space 
## clear
- synopsis
	- clear
- description 
	- clears your screen
## rm/remove
- synopsis
	- rm [f1,f2,f3]
- description 
	- remove files
- rm -r => rescursive
- rm -i => for prompt
- rm -f => force delete
- rm -rif  => all together
## cp|mv/copy,move
- synopsis
	- cp [oldfile  place]  [newfile place]
	- mv [oldfile place]  [newfileplace]
- description 
	- copy/move files and folders
	- to copy files contain file we have to use -r 
	- cp -r f1 f2 
## Grep -global search for regular expression 
- the grep filter search a file for a particular pattern of characters and display all lines that contain that pattern the pattern is searched in the file is referred to as the regular expression (grep stands for global search for regular expression and print out )
- grep "hello " test.txt
- grep -i search case sensitively 
- grep -c  count numbers line 
- grep -l display file name
- grep -r search in file recursively 
- grep -o to display that specific word only  
## WC/word count 
- it is used to find out number of line word count .byte and characters count in the specified  file 
- wc file name
	-  wc kingo.txt
- line -l , word -w byte -c
# Multiple Command Excution
- you can run /execute multiple commands in one line by using 3 Methods
	- and  &&
	- or ||
	- pipeing |
## And &&
- on and operation all commands you entered will be executed if both are working without error 
-  ex touch file.txt && echo "successfully created "
## Or ||
- on or operation the command will be executed if it have or have no error
## pipeing |
- on pipe will help you run commands by using the out put of the first commands as the input for the next one .
# Sed / stream Editor
- a powerful command line tool for parsing and transforming text in linux
- processing file line by line making it efficient for large text processing tasks 
- syntax sed [option] command file
- ex sed 's/old/new/g'  : substitution
-  sed '/pattern/d' file :delete
# awk
- a versatile command line text processing tool 
- ideal for pattern scanning and data extraction in structured text
- named after creator aho ,weinberger, and kernighan
- syntax
	- awk 'patten {action }' file
	- awk 'print $1 ,$3' file,txt
	- 
