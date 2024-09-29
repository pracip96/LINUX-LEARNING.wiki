**Bourne Shell(sh)**
**C shell**
**Korn shell**
**Z shell**
**Bourne again (bash)**

TO CHECK THE SHELL USED BY system:
echo $SHELL

**Features of BASH**
Auto-Completion
alias dt=date
history

To see list of env variables:
env

To set ENV VAR:
export OFFICE=caleston

To set PATH VARIABLE
which obs-studio

export PATH=$PATH:/opt/obs/bin

<img width="312" alt="image" src="https://github.com/user-attachments/assets/5243938a-aef8-42e1-bf37-61eb7be673d5">

**BASH PROMPT**

[~]$ : ~=PWD ,  $ = User prompt symbol
[prasanna@server]$ 

Bash prompt set by special env vars,most common is PS1 var
[~]$ echo $PS1 ==> [\W]$

<img width="167" alt="image" src="https://github.com/user-attachments/assets/07337817-87ba-4535-a48f-43d2b4247664">

<img width="602" alt="image" src="https://github.com/user-attachments/assets/5b705182-c313-4e14-8d57-66a2943ac5ea">

**CHANGE SHELL** 

**sudo chsh -s <new_shell> <username>**

User profile scripts, such as **~/.profile, ~/.bash_profile, ~/.bashrc**, and others, are executed when a user logs in, allowing the setup of the environment according to personal preferences.

To make changes persistent in Unix-like operating systems, variables, aliases, and other configurations can be added to these profile files.

For example, to add a variable using the command line:

**echo 'export MY_VARIABLE="example_value"' >> ~/.profile**

This command appends the export statement to the end of the ~/.profile file, making the variable MY_VARIABLE persistent across sessions.

**ALIAS SETUP**
To add an alias, like ll for ls -l, use:

**echo 'alias ll="ls -l"' >> ~/.profile**

**alias up=uptime**

**echo 'alias up=uptime' >> ~bob/.profile**

**CHANGE PROMPT**

Run:PS1='[\d]\u@\h:\w$'

echo 'PS1="[\d]\u@\h:\w$"' >> ~/.profile