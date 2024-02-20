# Setting Up Your Environment
---

This section will go over how to setup everything you will need to run and start contributing to the spritebot. This tutorial assumes that you are unfamiliar with things like git, python, and other similar concepts. The top of each section will have a quick blurb to help you decide if it is safe to skip that section or not

---
## Setting Up An IDE

> **Safe to skip this section if:** 
> - You have VScode, Sublime, Pycharm, or some other text/code editor installed.
> - You have a terminal of some kind you can use


First, we will need to install some apps so we can write and execute code. You can use almost any text editor to write code, but I recommend [VSCode](https://code.visualstudio.com/). VScode should work with almost any operating system you are running.

Next, we will need to get a terminal set up so we can run the code. If you are on Mac or Linux, you should already have a terminal you can use set up! On windows, you have a few options. The easiest thing to do is install [git bahs](https://git-scm.com/downloads). Or, if you want to get fancy, you can set up [WSL](https://learn.microsoft.com/en-us/windows/wsl/install). 

If you are unfamiliar with using the terminal, it is recommended you try out some of the basic commands [here](https://terminalcheatsheet.com/)




---
## Installing Python
> **Safe to skip this section if:** 
> - You can run `python --version` in a terminal and see something like `Python 3.10.4` as a result (version should be greater than 2)

Now its time to install python, which is what the bot is written in! You can install python from [here](https://www.python.org/downloads/). Once it is installed, run the following commands in a terminal to make sure that you can run python properly:

`source ~/.bash_profile` (Or just re-start your terminal

`python --version`

---
## Getting Git Setup
> **Safe to skip this section if:** 
> - You have this repo forked locally
> - You have git set up, and can run `git --version`

Now lets get a copy of the code set up so you can run it locally.