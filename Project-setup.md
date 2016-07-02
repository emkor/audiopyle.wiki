## Prerequisites
I'm assuming you are working on some Linix distribution, since developing Python project on Windows is completely pointless. Recommendation is to use some Ubuntu distro, 16.04 LTS would be nice. Necessary tools:
- python, of course, 2.7.X version preffered: [https://www.python.org/downloads/](https://www.python.org/downloads/)
- pip for python: [https://pip.pypa.io/en/stable/installing/](https://pip.pypa.io/en/stable/installing/)
- git: [https://git-scm.com/download/linux](https://git-scm.com/download/linux)
- docker: [https://docs.docker.com/engine/installation/linux/ubuntulinux/](https://docs.docker.com/engine/installation/linux/ubuntulinux/)
- intellij idea (preffered - ultimate) with python plugin installed

## Optional: ZSH and oh-my-zsh
- very helpful framework to work with Linux terminal
- install ZSH: [https://github.com/robbyrussell/oh-my-zsh/wiki/Installing-ZSH#installing-zsh](https://github.com/robbyrussell/oh-my-zsh/wiki/Installing-ZSH#installing-zsh)
- install oh-my-zsh: [https://github.com/robbyrussell/oh-my-zsh#basic-installation](https://github.com/robbyrussell/oh-my-zsh#basic-installation)

## Set up a project (WIP)
- checkout project from github; go to preffered directory and: 

`git clone https://github.com/emkor/audiopyle.git`

- run intellij, click on import project, select folder with checkout-ed audiopyle
- select installed Python 2.7.X as project SDK
- set up project in intellij with File -> Project Settings -> Modules so it looks like on screen below:

![scrn](http://i.imgur.com/An7VpGF.png)