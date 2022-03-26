**[TO ADD: short explanation of what WSL is and why it's useful]**


***


To install & set up WSL, follow these steps:

1. Open cmd as administrator and run:

```
wsl --install
```
2. Restart your machine.
3. When the restart is done, you'll be asked to choose a username and password for the Linux environment. Make sure to remember those.
4. In the same window, run these commands to install the g++ compiler and the gdb debugger on your Linux environment:

```
sudo apt-get update
sudo apt-get install build-essential gdb
```

5. It is recommended to store your project files under the WSL file system (not on your Windows file system). You can use the Windows file explorer to navigate there.

```
\\wsl$\Ubuntu\home\<username>
```

6. When collaborating, one member of the pair should now create a new folder there, for example `matam-hw1`. Later (explained in [TO-ADD]), that person will create a GitHub repository, and other collaborators would clone it.