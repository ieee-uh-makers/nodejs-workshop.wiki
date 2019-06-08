# Welcome to the nodejs-workshop wiki!

[Node.js](https://nodejs.org/en/) is a software environment that lets your computer system execute Javascript code outside of a web browser. The environment is popular for running Javascript code that provides a [web service](https://en.wikipedia.org/wiki/Web_service). You can design your code to serve a web portal to an electronic system for people to operate. You can also design your code to serve a web-based [API](https://en.wikipedia.org/wiki/Application_programming_interface) for people to integrate their programs with. You can even design your code to let a remote user or program run a [Python](https://www.python.org/) script and return the output. The environment is available on Windows and Linux which includes Ubuntu - a version of Linux that supports desktops, servers, and the [Raspberry Pi](https://www.raspberrypi.org/).

## Setting Up Your Development Environment
_Setting up Your Development Environment_ involves _Installing Node.js_, and _Installing Webstorm_.

The instructions assume you will want to develop Node.js code that is portable between your workstation and a Raspberry Pi running [Ubuntu ARM64](https://wiki.ubuntu.com/ARM/RaspberryPi). The instructions assume you want to let Node.js run Python scripts.

### Installing Node.js

_Installing Node.js_ involves several steps.

#### Step 1

Download the 10.15.3 LTS version of Node.js (or better) [here](https://nodejs.org). Make sure you get the 64-bit version. You should get an .MSI file.

#### Step 2

Run the .MSI file and hit _Next_ at all the prompts.

### Installing Python 3

Installing Python 3 involves four steps.

#### Step 1

Download the _Windows x86-64 executable installer_ for Python 3.7.3 (or better) from [here](https://www.python.org/downloads/windows/). You should get an .EXE file.

#### Step 2

Run the .EXE file.

At _Python Setup_, hit _Customize Installation_:

![Python Setup](https://github.com/ieee-uh-makers/nodejs-workshop/blob/master/wiki-assets/python-setup-step1.PNG)

At _Optional Features_, select the options below and hit _Next_:

![Python Setup](https://github.com/ieee-uh-makers/nodejs-workshop/blob/master/wiki-assets/python-setup-step2.PNG)

At _Advanced Options_, select the options below and hit _Install_:

![Python Setup](https://github.com/ieee-uh-makers/nodejs-workshop/blob/master/wiki-assets/python-setup-step3.PNG)

At the end of the installation, hit _Close_.

#### Step 3

Click the Windows Start button and type _env_. You should see the _Edit the system environment variables_ option appear in the search results. Click the option.

Navigate to Environment Variables > System variables and locate the _Path_ variable.

#### Step 4

Make sure the _Path_ variable contains these lines:

```
C:\Program Files\Python37\
C:\Program Files\Python37\Scripts\
```

### Installing Webstorm

Webstorm is a Javascript [integrated development environment](https://en.wikipedia.org/wiki/Integrated_development_environment) that provides a source code editor, a debugger, and integration with a [version control system](https://en.wikipedia.org/wiki/Version_control) like [Git](https://en.wikipedia.org/wiki/Git). The editor can save you time because it features code completion and on-the-fly error detection for Node.js projects.

_Installing Webstorm_ involves two steps.

#### Step 1

Download the installer WebStorm [here](https://www.jetbrains.com/webstorm/).

After you install WebStorm, it will run as a 30-day free trial. After the trial, WebStorm will need a license. Students can apply for a free license [here](https://www.jetbrains.com/student/).

#### Step 2

Run the installer for WebStorm.

At _Welcome to WebStorm Setup_, hit _Next_.

At _Choose Install Location_, hit _Next_.

At _Installations Options_, select the options below and hit _Next_:

![Example](https://github.com/ieee-uh-makers/nodejs-workshop/blob/master/wiki/webstorm-setup-installation-options.PNG)

At _Choose Start Menu Folder_, hit _Install_.

At _Completing WebStorm Setup_, select _Reboot now_ and hit _Finish_.

#### Step 3

After the reboot, run and customize WebStorm for the first time.

At the _Import WebStorm Settings From_ prompt, select _Do not import settings_ and hit _Ok_.

At the _Set UI theme_ section, pick a theme and hit _Next_. You can always revisit the section by going to Settings > Appearance and Behavior > Appearance

At the _Download featured plugins_ section, just hit _Start Using WebStorm_. You can always revisit the section by going to Settings > Plugins.

At the _WebStorm License Activation_ prompt, select _Evaluate for free_ and hit _Evaluate_. Recall that students can apply for a free license and activate WebStorm permanently.

After customizing WebStorm, you should see the main menu below:

![Main Menu](https://github.com/ieee-uh-makers/nodejs-workshop/blob/master/wiki-assets/webstorm-welcome.PNG)

You're now ready to go to [Tutorial 1](https://github.com/ieee-uh-makers/nodejs-workshop/wiki/Tutorial-1-%7C-Making-a-Web-Service)!