# Inverted Pendulum Digital Control Information

Here is the information you need to run the digital control of inverted pendulum lab.

## Setting Up the Environment

The first thing you need to do is clone the repository (which lives on github) to your user account. To do this, we can just put the MECH488 github repository onto your user desktop (still on the computers in MEB 117). To do this, open file explorer, navigate to your desktop, click in the top bar that has the directory, type "cmd" and hit enter. This should open a command line on your computer that has the following line.

```shell
C:\Users\{yournetid}\Desktop>
```

Now that you are in the desktop directory, pull the contents from github and place them in the current directory by copying the following and pressing enter (don't include the >).

```shell
>git clone https://github.com/mahilab/MECH488.git
```

Now that you have the code base, you can start setting up your environment. We are going to work in Visual Studio Code because it has some nice plugins that streamline development. First make sure you install a couple extensions which are listed below, and have the picture of each of them below that.

1. **C/C++** - Extension from Microsoft offering code completion, IntelliSense, debuging, etc. ([documentation](https://code.visualstudio.com/docs/languages/cpp))
2. **CMake Tools** - Extension which integrates CMake with VS Code and C/C++ extension ([documentation](https://vector-of-bool.github.io/docs/vscode-cmake-tools/index.html#))
3. **CMake** - A simple syntax highlighter for CMake files


![vs code extensions](https://github.com/mahilab/MEL/wiki/images/vs_code_ex.png)

Once you have installed the extensions, close out of visual studio code to make sure that they have a chance to be properly run. Reopen VS Code, and click on File -> Open Folder. Navigate to where you have your MECH488 folder (on your desktop), click the MECH488 folder, and click Open. If you open the _src_ folder on the left side of the screen and click on main.cpp, you should see the interface load as shown in the following picture. If you are not having the tools appear at the bottom of the screen next to *build*, try restarting the computer. I had some trouble the first time opening VS Code on my machine and restarting helped.

<img src="https://github.com/mahilab/MEL/wiki/images/vs_code.png" alt="VS Code Interface" height="350px">

## Some things to think about
- Can you set up the code so that control only happens when you do something (like press a button)? This is much safer and gives you an easy way to turn control on and off without having to hit the power supply. It also will let you run and test what your control output should be without having to actually send the control signal.