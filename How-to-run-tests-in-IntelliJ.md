## Set up tests configuration
In order to run tests within IntelliJ, you have to set up environment for them - audiopyle needs some specific env variables set:
- AUDIOPYLE_HOME pointing to the dir with project checked-out
- VAMP_PATH pointing to dir with downloaded VAMP plugins - you can download them by executing download_vamp_plugins.py.

Screenshot below shows my configuration for running xtracter tests:
![testConf](http://i.imgur.com/mMHoq7v.png)
[Image on imgur](http://i.imgur.com/mMHoq7v.png)

To change configuration to run other tests, simply change Target field.

Now you should be able to run tests with F10.