## Getting Started

To get started accept the Weenix Assignment from GitHub classroom. **Make sure to read the section "Developing Locally" before running Weenix.** 

To run Weenix, use the following commands from the project root:
```bash
make
./weenix -n
```
(note that the `-n` is only required for the first run, more on this later. The `-n` flag will run Weenix with a new disk). 

Your Weenix should run and then panic with the following error:
```
initproc_start(): Not yet implemented: PROCS: initproc_start, file main/kmain.c, line 167
```
If this happens, you are all set to start working on [[Procs|Processes-and-Threads]]! (Note that all future assignment handouts are already on the [[Wiki|Home]]).

Note that although we're providing some functions, you'll still have to implement everything listed by the output of `make nyi`. To run Weenix with gdb, you should run the following:
```bash
./weenix -n -d gdb
```

We have provided some [scripts](https://github.com/brown-cs1690/handout/wiki/Getting-Started-with-Weenix#scripts) below on how to use shortened commands to run Weenix and gdb. 

## Developing Locally

There are a few options if you want to develop locally:
1. SSH -- Tom implemented Weenix just by SSHing from his Windows machine into the department machines, which works well if you use a terminal-based text editor. You will need to forward X windows but only when spawning the emulator for Weenix (QEMU). To do so, you can run `ssh <cslogin>@ssh.cs.brown.edu -Y`. The `-Y` flag is case sensitive. 
* If you do not use a terminal based editor, we recommend using VSCode's SSH plugin and follow the instructions found [here](https://cs.brown.edu/about/system/connecting/). However, the specific cluster that you are connecting to does not support X Forwarding. So while you are able to have your changes reflected on the department file system and edit it from your local machine, to run your code, **you must open a separate terminal window and SSH with X forwarding enabled into the department machines and run Weenix there.** 
2. Virtual machine -- this will be discussed further down below, in the section on "Vagrant".
3. Natively -- if you run Linux on your laptop, you may be able to install QEMU and other dependencies to build and run Weenix. More information can be found in the `README.md` found in your repository. 

## Vagrant
If you want to work on Weenix on your own machine, we recommend using [Vagrant](https://developer.hashicorp.com/vagrant/downloads). Using Vagrant and the Vagrantfile provided in the directory you cloned, you can spawn a VM running Linux with all dependencies necessary for running Weenix. This setup *does not work for those using ARM architecture*. To get this working:

1. Clone your Weenix repository from GitHub Classroom onto your computer.
2. Follow our [[Developing Locally Guide]] to set up your VM. (The Vagrantfile is already provided in the repository.) 
3. Install an X server and an SSH client. 
* For Mac, this will be [XQuartz](https://www.xquartz.org/)
* For Windows, this will be [PuTTY](https://www.putty.org/) and [MobaXTerm](https://mobaxterm.mobatek.net/) or [Xming](http://www.straightrunning.com/XmingNotes/). More information about the setup can be found below. 
4. In your Weenix repository on your home computer, run `vagrant up` from the terminal on macOS or Linux, or the command prompt on Windows. Vagrant will traverse up until it finds the Vagrantfile at the root of the repository, create a VM with the correct specifications, and launch it in the background (headless). This will take some time.

After these steps, your virtual machine will be setup. You'll be able to SSH into the machine (with X11 forwarding), by running `vagrant ssh -- -Y` in a terminal on macOS. This command is case sensitive.

If you're on Windows, we recommend following these instructions: 
* Download [Xming](http://www.straightrunning.com/XmingNotes/) 
* Download [PuTTY](https://www.putty.org/)
* And watch the following [YouTube video](https://www.youtube.com/watch?v=MlACzrm0SCw), which has an explanation for how to connect to your VM with PuTTY. You will have to configure the settings in PuTTY to enable X11 Forwarding: in the "PuTTY Configuration" window, see Connection > SSH > X11.

Once you're SSH'd in, you should see your shared Weenix directory. You can compile and run Weenix from here (note that `cd /vagrant` has been added to the Vagrantfile). 

When you're done working, remember to `vagrant suspend` or `vagrant halt` from the same place you ran `vagrant up`, otherwise it will continue running the VM in the background. 

## Frequently Asked Questions 
If you see the following error after running `./weenix -n`: 

```
QEMU error: Could not initialize SDL(No available video device) - exiting
```
Make sure that you have both:
1. installed an X Server as described in step 3 of the "Vagrant" section. 
2. if running Weenix using a VM, that you have ssh'ed with `vagrant ssh -- -Y`. 

If none of the above suggestions help, please feel free to make a post on EdStem! 

<!-- ## Cygwin -->
<!-- Cygwin may be used for editing the Weenix source files. However, we strongly recommend you **DO NOT** use it to transfer the Weenix source to your Windows computer. Doing so may cause issues with symbolic links. WinSCP and macOS users do not need to worry about this. If this happens, we recommend copying it from the department machines again using WinSCP. If this is impossible, you must manually copy all the files listed [here](/courses/cs167/content/cygwin_files_list.txt) from the location on the left to the one on the right. Similar symlink issues may arise if using SFTP on Linux. -->

## Code Editor 
We don't have a specific code editor recommendation, but many TAs have used VSCode in the past and can offer tips and suggestions for how to navigate the Weenix codebase, please reach out to them if you would like any pointers on how to use VSCode most effectively. 

## Scripts
You may have noticed that when running Weenix in GDB, the QEMU window annoyingly stays open even after you quit GDB. You've probably noticed that running Weenix requires first cd'ing into the directory containing Weenix or typing the absolute path of the Weenix executable. The TAs a couple years ago wrote two very simple functions that rectified these problems: `rw` and `wg` (short for "run Weenix" and "Weenix GDB"). The first script will run Weenix (with the `-n` argument, if provided), while the second will run Weenix with GDB (with the `-n` argument, if provided), and will close QEMU after GDB exits. Both commands can be run from any directory. Inside Vagrant, these commands are preinstalled. On other systems, copy and paste the text found in weenix-scripts.txt into your `.bashrc` to use them (`cat <weenix home dir>/weenix-scripts.txt >> ~/.bashrc`). Make sure to source it afterwards (`source ~/.bashrc`). You must also replace `<weenix home dir>` with the directory where you normally run `./weenix`. You can find this using `pwd`.

## Cscope
Cscope is an incredibly helpful tool for writing Weenix. Cscope provides Eclipse-like code navigation for C. It can do some extremely powerful things, like jump to the definition of a function or find all references to a particular symbol in your code. Plus, it's easy to learn! You can unlock much of the power of Cscope by learning only two commands.

To learn how to use Cscope, we recommend reading [this (short) guide][1]. There are also (even shorter) guides on how to use Cscope in [Vim][2], [Emacs][3], and [Sublime Text][4].

[1]: http://cscope.sourceforge.net/large_projects.html
[2]: http://cscope.sourceforge.net/cscope_vim_tutorial.html
[3]: https://techtooltip.wordpress.com/2012/01/06/how-to-integrate-emacs-cscope-to-browse-linux-kernel-source-code/
[4]: http://tobepragmatic.blogspot.com/2013/07/know-your-tools-cscope-plugin-for.html

<!--## Tmux
If you use a terminal-based editor like Vim or Emacs (or ed or sam), you may find it useful to have various "panes" open in the same terminal window, where there might be a couple panes with Vim open, a pane with GDB running, etc. Tmux is a "terminal multiplexer" that allows you to do just this. It is a terminal based program, and thus can be run over SSH without X forwarding. Many TAs have a lot of experience with this.-->

<!--## Syntastic
Syntastic is a Vim plugin that will automatically compile your code whenever you save it, and will show you your compile errors right in Vim. Needless to say, this is extraordinarily useful.

To download and set up Syntastic, first follow the instructions in the "Installation" section of [this github page](https://github.com/scrooloose/syntastic) (the setup is mercifully short). Then, add the following line to your `~/.vimrc` file:
```
let g:syntastic_c_checkers = ['make']
```
That line will tell Syntastic to compile your code with the Makefile in the current directory rather than by using gcc directly.-->