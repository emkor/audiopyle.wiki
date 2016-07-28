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

## Set up a project
- checkout project from github; go to preffered directory and: 

`git clone https://github.com/emkor/audiopyle.git`

- run intellij, click on import project, select folder with checkout-ed audiopyle
- go to File -> Project Settings -> Project, select installed Python 2.7.X as project SDK:
![projectSettings](http://i.imgur.com/QRfPjah.png) 

- add following modules and mark them as sources root as on screenshots:
![commonsModule](http://i.imgur.com/m9Cll9R.png)
![coodinatorModule](http://i.imgur.com/Kk8CgXJ.png)
![xtracterModule](http://i.imgur.com/XrmqJhQ.png)

- add dependency on commons for xtracter module:
![xtracterModuleDeps](http://i.imgur.com/y1MKeXF.png)

## Set up tests configuration
In order to run tests within IntelliJ, you have to set up environment for them - audiopyle needs some specific env variables set:
- AUDIOPYLE_HOME pointing to the dir with project checked-out
- VAMP_PATH pointing to dir with downloaded VAMP plugins - you can download them by executing download_vamp_plugins.py.

Screenshot below shows my configuration for running xtracter tests:
![testConf](http://i.imgur.com/mMHoq7v.png)

To change configuration to run other tests, simply change Target field.

Now you should be able to run tests with F10.