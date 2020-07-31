# A Quick overview
Why are we using C99 from over 2 decades ago and not C18 from 2 years ago? 
Beats me.

To compile and run code in WSL, it's as simple as navigating to your directory, and running 2 commands.
But don't let that fool you, it can occasionally be a royal pain in the ass. So here's 3 things to note:
1. The WSL Toolchain (i.e. Compiler and Runner) run off of the WSL, so you NEED to be in the Ubuntu app, or SSH'd into it.
2. You 'C' drive is located in the /mnt/ folder, as it's technically an external drive mounted to the Linux LWVM (Windows is the Subsystem). 
3. Compiling the code generates an 'executable' of forms which WSL can run to produce an output. 


Just a note, I highly recommend using an IDE in this circumstance, to do such, visit Topic 3, "Using an IDE". 

## Accessing WSL
You have two options when accessing WSL (as mentioned in Point 1 above): App, or SSH.
There is essentially no difference between the two. SSH means you can access it through any CLI (even another computer on the same network), whilst the App has to be done on the main device.

### SSH
Setting up SSH may sound simple, because it is.
I recommend using OpenSSH Server and using Jetbrains Configuration for it (as Topic 3 uses it).
1. Open up the Ubuntu App
2. type in the command `wget https://raw.githubusercontent.com/JetBrains/clion-wsl/master/ubuntu_setup_env.sh && bash ubuntu_setup_env.sh` 

This will install the OpenSSH Server package, and configure it appropriately. FYI, this may take a while.
 
3. Once that is installed, you should now be able to SSH into your Ubuntu system on port '2222' (not the default of 22!). I have guided you into using a different port, as it's more secure and is fully compatible with the Jetbrains CLion IDE.

### App
To run code on the Ubuntu app, simply open the app. Et voila, you have terminal access (i.e. what you used above to instal OpenSSH Server)

## Compiling Code
Compiling code is pretty simple, first you navigate to where you keep your .c file, then run `cc -o <exec name> <file>.c`

But you may be asking, hold up, where is my .c file stored??! I can't find it in the CLI?!

Well... that's because it is stored within the /mnt/<drive> folder. 

To quickly navigate to it, in Windows go to the folder that your project is stored in, copy the FULL path (i.e. "C:/.../.../..."), 

and then in your WSL session (either app or ssh), throw the path you copied into your desired text editor (notepad or alike), and remove the colon after the Drive Letter and copy that new path. 

Next, simply write: `cd "/mnt/<path you copied>" `

For example: `cd "/mnt/c/users/donaldjtrump/documents/cits2002/project-01"`

We will only need to do that once for navigating to the directory, I recommend copying that down for when you next access your CLI and need to navigate there.

Now to compile the code, write `cc -o <executable name> <file name>.c` 
the executable name can be whatever you want, but you will need to write that for running your code. Whilst the "file name.c" is the name of the .c file you are wanting to run.

After writing this, it will create an executable file (with NO extension, so don't let that alarm you). We will be using this for running the code you just compiled. 

## Running your code

Running the code is the simplest part. Now that you've generate the executable file, simple write `./<executable name>` with the exec name being the file you generated in the previous step.

Et voila, you have successfully navigated and ran your code.

Think that was a bit too much effort? Well... it kind of was... Now I recommend look at Section 3: Using an IDE.