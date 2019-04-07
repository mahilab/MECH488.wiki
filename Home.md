# Inverted Pendulum Digital Control Information

Here is the information you need to run the digital control of inverted pendulum lab.

## Setting Up the Environment

The first thing you need to do is clone the repository (which lives on github) to your user account. To do this, we can just put the MECH488 github repository onto your user desktop (still on the computers in MEB 117). To do this, open file explorer, navigate to your desktop, click in the top bar that has the directory, type "cmd" and hit enter. This should open a command line on your computer that has the following line:

```
C:\Users\{yournetid}\Desktop>
```

Now that you are in the desktop directory, pull the contents from github and place them in the current directory with

```
git clone https://github.com/mahilab/MECH488.git
```

Now that you have the code base, you can start setting up your environment. We are going to work in Visual Studio Code because it has some nice plugins that streamline development. First make sure you install a couple plugins.



## Some things to think about
- Can you set up the code so that control only happens when you do something (like press a button)? This is much safer and gives you an easy way to turn control on and off without having to hit the power supply. It also will let you run and test what your control output should be without having to actually send the control signal.