## Lab Setup
* Navigate to the course repository `2022-tic4301-material` and enter the command
  ```
  vagrant up
  ```
* Login to the Kali Virtual Machine using username **vagrant** and password **vagrant**

## Basic Linux Commands
* On your Kali Linux desktop, at the top click the Terminal icon, to open a Terminal window
  ![terminal](img/terminal.png)
### Listing Files
* `ls` This command shows files and directories in the current working directory, as shown below.
  ![ls-output](img/ls-output.png)
* `ls -l` This "long list" tells you a lot more information, as shown. The first character in each line is "d" for directories, or "-" for files. Towards the right, it shows the size of the file or directory in bytes and the date it was last modified, with the name at the far right.
  ![ls-l-output](img/ls-l-output.png)
* `ls --help` A "brief" help page appear, as shown below.
  ![ls--help-output](img/ls--help-output.png)
  > Alternatiely `man ls` This shows you a long, technical, and very confusing manual page about "ls" as shown below. This type of help is almost completely useless for beginners--it provides far too much information. Press `q` to exit


### Editing Files
* `nano file1` Nano opens, as shown below. Nano is a very simple text editor, like Notepad without the mouse. 
  ![nano-output](img/nano.png)
Notice the bottom of the nano screen--the available commands are shown here in a shorthand form.
Notice the lower left entry `^X Exit`. This means that you can exit nano by pressing **Ctrl+X**.
* The next screen asks if you want to save the file. The bottom shows your options: Y, N, or Ctrl+C. Type **Y**.
  ![nano-exit](img/nano-exit.png)
* At this screen, you can press **Enter** to save the file, or edit the name before saving it. Press **Enter**.
  ![nano-filename](img/nano-filename.png)

### Changing Directories
* `pwd` The result is as shown below. That's the directory we've been using.
  ![pwd-output](img/pwd-output.png)
* `mkdir tic4301` The first one makes a new directory
`ls -l`
* `mv file1 tic4301` The first one moves file1 into the "tic4301" directory
  ![mv-file1](img/mv-file1.png)
* `cd tic4301` The first one moves into the "tic4301" directory,
  ![cd](img/cd-output.png)
* `pwd` Next we verify the new working directory, and
* `ls -l` Lastly we list out the contents of the new current working directory.
   ![cd-ls](img/cd-ls-output.png)

### **Output Redirection**
* `date > file2`The first one prints the current date. The second one sends the date to a file named "file2".
  ![redirect](img/redirect-output.png)
### Displaying and Searching File Contents
* `cat file1`  To display the contents of file1.
  ![cat](img/cat-output.png)
* `grep ab file1` To search for a string in a file, use **grep**. Execute the commands to display the lines in the file1 containing the string **ab**, and the lines in the file1 containing the string **ab**
  ![grep](img/grep-output.png)
  > `grep a -r .` can use the **-r** switch to search directories and subdirectories recursively

### Shell Scripting
* Create the `count` bash script in terminal

```
#!/bin/bash

for i in 1 2 3
do
echo $i
done
```
  ![shell-script](img/shell-script.png)
* `./count` An error message appears, saying "Permission denied", as shown below. To see why this happened, execute this command `ls -l`. Notice the beginning of the line containing "count" as shown below. This line starts with "-", indicating that this is a file, not a directory. The next 9 letters are the permission string, using these letters: r - read, w - write, x - execute
  ![exec-err](img/exec-err.png)
* `chmod a+x count` Execute the commands to give execute permission to the "count" file for all users
  ![exec](img/exec-output.png)
### Networking
* `ifconfig` As shown , there are two adapters:
**eth0** has an IP address (labelled "inet") and goes to the Internet.
**lo** is the loopback address and doesn't go anywhere. 
  ![ifconfig](img/ifconfig-output.png)
* `ping [google.com](http://google.com/)` Execute the command to test your Internet connection
  ![ping](img/ping-output.png)

## References
* [linux-commands](https://linuxopsys.com/guide-on-linux-commands)
