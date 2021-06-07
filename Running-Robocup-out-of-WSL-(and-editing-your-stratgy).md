First, some context: The wsl directory on your machine is treated as a separate location to your C drive. The singularity is run out of the wsl directory. This means that if you have coded a robocup team, with the code saved somewhere on your C drive, you won't be able to run it on the server.
This tutorial is an explanation on how to edit and run team code through the wsl.


Follow the installation instructions in the Robocup [manual](https://courses.ms.wits.ac.za/~branden/RoboCup/installsing.html) on Moodle.

If you wish to edit the utaustinvilla code base stored in the utaustinvilla3d folder, cd into that folder through your ubuntu wsl. Then run:

```
code .
```
This line will install vscode in wsl, and open up a new vs code screen. Edit your files and don't forget to save.

To run this code, navigate to the utaustinvilla3d folder through the singularity terminal, then:

Run
```
cmake .
make
./start.sh
```
as per instructions in the [manual](https://courses.ms.wits.ac.za/~branden/RoboCup/installsing.html).

## Importing code from your C drive to the WSL directory, so you can run it in the server:

If you have code in your windows subsytem, and you'd like to run it on your machine, you have a few options:

1) Copy and paste the changes you made in windows into the relevant files of the utaustinvilla3d folder - paste using vscode IDE you opened in WSL. Don't forget to save.


2) Push the code base you have been editing to github. Now, pull this repository to your WSL directory. You can navigate to this folder through singularity, and run as described above. Here is a [link](https://www.freecodecamp.org/news/10-important-git-commands-that-every-developer-should-know/) to a tutorial of git commands and how to use them. You will need to run these commands in the WSL terminal, to pull the repo into your WSL directory.
