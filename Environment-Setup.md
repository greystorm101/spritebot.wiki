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
> - You have poetry installed as a package

Now its time to install python, which is what the bot is written in! You can install python from [here](https://www.python.org/downloads/). Once it is installed, run the following commands in a terminal to make sure that you can run python properly:

`source ~/.bash_profile` (Or just re-start your terminal

`python --version`

Now that we have Python, we can use pip. Pip is a Python package installer. For now, let’s install poetry, which is a Python package that this project needs to run. To install poetry, run the following command:
`pip install poetry`


---
## Getting Git Setup
> **Safe to skip this section if:** 
> - You have this repo forked locally
> - You have git set up, and can run `git --version`

Now lets get a copy of the code set up so you can run it locally. First, lets ensure you have git installed locally. It is more likely than not that it is already installed, you can check by running `git --version`. If not, you can follow [this guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). 

Now that git is installed, lets configure your credentials in git. Type the following commands in terminal (substituting your name/email in where appropriate). If you have not already, you should also create a github account with your email.

`$ git config --global user.name "John Doe"`

`$ git config --global user.email johndoe@example.com`

Now we need to set up SSH keys so we can push and pull code from our local computer. I recommend you follow [this guide](https://medium.com/@gpp/configuring-ssh-key-for-github-9d2416a377ae) if this is your first time generating ssh keys.


Next, you are going to fork this repo (see image below). This will create your own version of the codebase that you can download, run, edit, and most importantly make merger requests with.
![image](https://github.com/greystorm101/spritebot/assets/96562136/e5abea64-fb40-4ba5-933c-5553b9a6b054)

Now that you have forked this repo, you should be able to clone your copy of it on your local machine! Click the "Code" button and copy the HTTPS clone url.

![image](https://github.com/greystorm101/spritebot/assets/96562136/ddca1b74-55e5-48d8-84c7-89b573671a01)


Then, in your terminal, type `git clone <the copied url>`. Now, if you type `pwd`, you should see a new folder containing all the code in the repo!


---
## Getting Your Bot Setup
> **Safe to skip this section if:** 
> - You have a discord bot token
> - You are able to run the spritebot code in a test server

So now we have the tools to run and edit code, and we have a copy of the repository setup locally. Now it’s nearly time to run it!

First things first: we have a few more Python packages we will need to install for this code to work. Since we have poetry installed, we can `cd` into the repo and use the following command and poetry will take care of installing all of the remaining dependencies for this project:

`poetry install`

