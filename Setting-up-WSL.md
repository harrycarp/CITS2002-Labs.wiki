# Setting up Windows Subsystems for Linux (WSL)

WSL is widely used to emulate Linux use without having to set up a fully-fledged Virtual Machine. 
It allows you to run unix commands and operations in a light-weight and non-taxing environment which is highly flexible. 
Although if you want a pretty UI and a Graphical Interface, this is **not **the place for you. Instead, look up running a VM instead.

***

## Windows 10
Let's be real, nobody is running anything below Windows 10 unless they have a gun pointed to their head in this day and age,
or are using some Legacy software, but I don't see a difference in those two scenarios.

### Windows Subsystems for Linux
1. First off, you need to download WSL Ubuntu from the Microsoft Store, or you can install it manually, but it's much slower that way.

      Microsoft Store Download: [https://www.microsoft.com/store/productId/9N6SVWS3RX71](https://www.microsoft.com/store/productId/9N6SVWS3RX71)

      Manual Download (for k00l kidz): [https://docs.microsoft.com/en-us/windows/wsl/install-manual](https://docs.microsoft.com/en-us/windows/wsl/install-manual)

2. Next, Enable WSL in Optional Features. To do that, navigate to Control Panel > Programs > Programs and Features > Turns Windows features on or off.
Then scroll down and enable Windows Subsystem for Linux. Once you do that, it will ask you to Reboot. Do such.

3. Once you have rebooted, open up Ubuntu on your computer, the Icon is an orange circle with a concentric white circle in the middle. It will take a while to initialise, and when it does, it will prompt you to create an account with a username and password. Make sure you write down the details you enter, as we'll need it later.

4. Now, in theory that is all we need. You can compile and run C code as you see fit.