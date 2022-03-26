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