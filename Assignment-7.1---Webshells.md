# Assignment 7.1 - Webshells

When exploiting pippin, you likely made use of a webshell to get access to /etc/passwd on the target.  In this Assignment, you are going to dive a little deeper into how this actually works.


Preparation

On Kali, create a directory for this purpose called webshell.  In this directory

*   Create a file with html content called index.html. 

*   Copy /usr/share/webshells/php/simple-backdoor.php to the directory


PHP Web Server

Just as we did with python's HTTP.Server Module, we can invoke a simple web server with  PHP.  Here's the syntax.  If you are using a high port (>1024) you don't need to be root.  Let's do that instead of having a root invoked webshell on our box.  Make sure you are listening on 127.0.0.1 and not 0.0.0.0 or your actual IP address.   By listening on 127.0.0.1, we are not exposing our webshell to remote parties.

php -S 127.0.0.1:8090 -t .

Open another terminal and examine the contents of your php file. This extraordinarily simple file has been a tool used in many exploits. Note that the Get Request Parameter 'cmd' contains the string to be executed. To use it properly, spaces need to be replaced with '+'. Not all webshells have this issue.

**Deliverable 1: Provide a screenshot of your own /etc/passwd dump similar to the one below**

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/25f06650-aa06-4620-8f52-160954381ffb)

**Deliverable 2. Figure out how to do the same thing using curl, provide a screenshot.**

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/18a7ae89-53dd-4c23-ae5f-73f97cb4c24f)

Deliverable 3. Continuing your use of curl or your webbrowser and webshell, get/do the following:
*   IP Address Information

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/24e48f63-8a19-42dd-868f-00e6f65ed7cd)

*   Current User

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/32ad3e9c-5b98-4c38-9335-9e2627e1305c)

*   Try using your webshell and echo to create a script.sh file that has an arbitrary command in it.

*   Change script.sh to executable

*   Run your script.sh file…here's an example:

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/6a11840b-99bf-40c4-8311-8888892bd1d2)
