# Lab 10.1 - Linux Permission Vulnerabilities

### suid and world writable hunting techniques:
```
suid - 4000

sgid - 2000

suid + sgid - 6000

find / -perm -<insert number here> 2>/dev/null

```
```
world writable:

Use grep to filter out undesired results

find /etc -type f -perm /o+w 2>/dev/null
```
### suid programs

The following 'C' program prints out the "effective user name" of the running process as opposed to the user who invoked that process. So if bob runs this program, bob would be printed out.  If it is run as sudo, root would be printed out.  If the suid bit is set, the owner of the file will be the effective user.  So if root owns the file and bob runs it, the effective user will be root.

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/113a5fe0-86a8-42e8-98fb-025e4d7ca615)

Run the following commands:
```
ls

gcc effective_user.c -o effective_user

./effective_user

sudo ./effective_user
```

**Deliverable 1. Using the code above, create a file called effective_user.c and compile and execute the file as a normal user and using sudo. Provide a screenshot similar to the one below.**

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/146b65da-d6dd-453f-ba7b-f1e43c5762f6)

**Deliverable 2. What are the octal (numeric) permissions of the effective_user program? Using ls -l you should be able to calculate these permissions, you can also use the "stat" program as a shortcut. Remember r=4,w=2, x=1, and "-" is a 0**

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/b49fc079-441b-489f-86f3-1e4726e0ed32)

**Repeat the following use of ls -l and stat on the passwd program**

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/2d6a08cf-b401-4fdc-a543-6dfdb05f9b0a)

**Deliverable 3. Figure out how to change the ownership of your c program executable such that the file is owned by user: root and group: root. Once you've done that, add the suid bit to the program (this is shown in the screenshot) and execute the program as a normal user. Provide a screenshot similar to the one below:**

```
sudo chown root:root effective_user

sudo chmod u+s effective_user

ls -l

./effective_user
```

**Deliverable 4. Hit the internet and find a means to search for suid programs across your kali system. Do so as a normal user as this is a privilege escalation technique you might use. Make sure to document this. You will need to deal with permissions errors by piping those to /dev/null. Provide a screenshot showing your command and listing similar to that below. Your own sudo program should be in the list.**

```
find / -perm -4000 2>/dev/null
```

**Deliverable 5. A suid program has been hidden on rocky (10.0.17.200). Please hunt it down. Provide a screenshot that shows the command and file found.  It will be obvious and the name will start with a 'b'.**

Same as above just need to ssh in first:

```
ssh james.nicholls@cyber@10.0.17.200 (Replace james.nicholls with your name)
```

### rwx errors

**Deliverable 6. Consider the following screenshot. This user created a file under /etc/ that is world writable. Were this file to be of any security relevance, this could be a problem. Create such a file, and figure out how to find it. Show your command.**

```
sudo vim /etc/test.txt

sudo chmod o+w /etc/test.txt

find /etc -type f -perm /o+w 2>/dev/null
```

**Deliverable 7. A world writable file has been hidden on rocky. Please hunt it down. Provide a screenshot that shows the command and file found. It will start with an 's'. (note, the sys and proc directories will give you a lot of false positives)**

```
ssh james.nicholls@cyber@10.0.17.200 (Replace james.nicholls with your name)

find / -type f -perm /o+w 2>/dev/null | grep -v "^.*sys.*" | grep -v "^.*proc.*"
```