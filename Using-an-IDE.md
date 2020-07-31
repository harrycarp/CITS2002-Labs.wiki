# Why an IDE?
Well, it's simple, IDE's help centralise all your needed actions. You can write your code, compile your code, and watch your debug all from one convenient location.

The IDE I recommend and will be using throughout is JetBrains' CLion. You can get a free 30-day trial, or purchase the student edition. 
Get it here: https://www.jetbrains.com/clion/

Jetbrains put together their own tutorial on setting it up with WSL, which you can find here:
https://www.jetbrains.com/help/clion/how-to-use-wsl-development-environment-in-clion.html#wsl-general

# Preparing WSL
Before you download and install CLion, there's a couple of commands you need to run in your Linux WSL.

1. `sudo apt-get update`
2. `sudo apt-get install cmake gcc clang gdb build-essential`

If you have NOT yet setup the SSH functionality from Section 2: Setting up WSL, then do such:

3. `wget https://raw.githubusercontent.com/JetBrains/clion-wsl/master/ubuntu_setup_env.sh && bash ubuntu_setup_env.sh`

   You can then check if the SSH works with: `ssh <username>@localhost -p2222` with the username being the one you made when setting up WSL.

# Setting up the IDE

I'm going to assume you know how to install a program on Windows, otherwise, why are you even here?

Once you install the CLion IDE, Open it up. 
Now there is a chance that on opening CLion, it will ask you to add a Toolchain, if so, then skip ahead to 4.

## Setting up a new project
1. Once you have it open, open up (or create) a project. 
2. Make the project a 'C Executable' and have C99 selected.

## Configuring the Tool Chain
3. Next, go to File > Settings. Then on the left-hand menu bar, go down to 'Build, Execution, Deployment' > 'Toolchains',
4.  Now press the Plus button and select WSL. Then comes the fun part. If you're lucky, it will auto-detect all your main settings. If not, have a look at Troubleshooting down the bottom.

## Setting up SSH Credentials

5. You may notice that the Credentials pane is blank. What you need to do is press the Settings Cog to the right of it, then press the Plus Button in the top left of your the new window. This will add new SSH credentials which will be as follows:

* Host: localhost (unless the IDE is on a different machine to your SSH WSL, if so, it's the local IP of the remote machine).
* Port: 2222 (as per the command ran earlier for the SSH setup)
* User name: the username you made when setting up WSL
* Authentication Type: Password (should be default)
* Password: the corresponding password you made when setting up WSL

Press Test Connection to check if all is good. If it says everything runs g, then you're golden. If not, check your connection details.
If all is good, Press OK and you should be good to go.

## Testing if it works
Now, if you created a New Project, you should be able to run a simple Hello World example by pressing the Green 'Play' Arrow in the top right.
This should open the console window and spit out 'Hello World'.

If there is an error, it will spit it out in red, so make sure you heed any error messages and try and fix them.

## Changing parameters.

Many projects and labs will require you to enter parameters. To change the parameters, simply press on the Drop down with the "<Project Name> | Debug", and press 'Edit Configurations'. Now select the configuration you want to edit (if you only have one, it will default to that). And place any arguments/parameters you want to send the program in the Program Arguments section.

## Changing the running .c file

To add a running C file, you need to edit the CMake List. 

Simple open the CMakeLists.txt, down the bottom, add a new line consisting of: `add_executable(<name> <file>.c)` with the name being the the name of the executable (this can be anything), and the file is the name of the .c file you want to compile and run.

Now, go back to the Edit Configurations page (where you went to change your parameters), and either edit the current CMake Application Target and Executable; or add a new CMake Application.

To add a new CMake Application, press the Plus Button in the top left, and press CMake Application.

Now, select the new Target and Executable you just added to the CMakeLists.txt, add any Program Arguments (parameters), and press Okay. 

Then, in the dropdown where you went to open this window, you should see both the run options that you added under the CMake Application. This is how you can run different files without having to change targets constantly. 

# Troubleshooting

TBA

