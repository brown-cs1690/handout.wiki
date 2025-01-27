## Getting Started

To get started, accept the [Weenix Assignment](https://classroom.github.com/a/KYsvHVl0) from GitHub Classroom. 
**Make sure to read the page ["Developing Locally"](https://github.com/brown-cs1690/handout/wiki/Developing-Locally-Guide) before running Weenix.** 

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

If you get an error saying:
```
gtk initialization failed
```
The solution depends on the OS you are running:
- On **macOS**, go to another terminal (outside your container/SSH) and type `xhost +localhost`. If it still doesn't work, make sure you ticked the "Allow connections from network clients" option in XQuartz (see ["Developing Locally"](https://github.com/brown-cs1690/handout/wiki/Developing-Locally-Guide))
- On **Linux**, if you are using the container, exit it and open `docker-run-container.sh` in your favorite text editor. Change the third to last line from `-e DISPLAY=host.docker.internal:0 \` to:
```
-e DISPLAY=:1 \
```
- On **Windows**, make sure VcXsrV is open.

If none of these work, please post on Ed or reach out in hours.

Note that although we're providing some functions, you'll still have to implement everything listed by the output of `make nyi`. To run Weenix with gdb, you should run the following:
```bash
./weenix -n -d gdb
```

We have provided some [scripts](https://github.com/brown-cs1690/handout/wiki/Getting-Started-with-Weenix#scripts) below on how to use shortened commands to run Weenix and gdb. Check out the [[Tools]] page for tips and tricks that we recommend when working on Weenix.

## Scripts
You may have noticed that when running Weenix in GDB, the QEMU window annoyingly stays open even after you quit GDB. You've probably noticed that running Weenix requires first cd'ing into the directory containing Weenix or typing the absolute path of the Weenix executable. The TAs a couple years ago wrote two very simple functions that rectified these problems: `rw` and `wg` (short for "run Weenix" and "Weenix GDB"). The first script will run Weenix (with the `-n` argument, if provided), while the second will run Weenix with GDB (with the `-n` argument, if provided), and will close QEMU after GDB exits. Both commands can be run from any directory. Inside Vagrant, these commands are preinstalled. On other systems, copy and paste the text found in weenix-scripts.txt into your `.bashrc` to use them (`cat <weenix home dir>/weenix-scripts.txt >> ~/.bashrc`). Make sure to source it afterwards (`source ~/.bashrc`). You must also replace `<weenix home dir>` with the directory where you normally run `./weenix`. You can find this using `pwd`.

<!--## Cscope
Cscope is an incredibly helpful tool for writing Weenix. It can do some extremely powerful things, like jump to the definition of a function or find all references to a particular symbol in your code. Plus, it's easy to learn! You can unlock much of the power of Cscope by learning only two commands.

To learn how to use Cscope, we recommend reading [this (short) guide][1]. There are also (even shorter) guides on how to use Cscope in [Vim][2], [Emacs][3], and [Sublime Text][4].

[1]: http://cscope.sourceforge.net/large_projects.html
[2]: http://cscope.sourceforge.net/cscope_vim_tutorial.html
[3]: https://techtooltip.wordpress.com/2012/01/06/how-to-integrate-emacs-cscope-to-browse-linux-kernel-source-code/
[4]: http://tobepragmatic.blogspot.com/2013/07/know-your-tools-cscope-plugin-for.html -->

<!-- ## Tmux
If you use a terminal-based editor like Vim or Emacs (or ed or sam), you may find it useful to have various "panes" open in the same terminal window, where there might be a couple panes with Vim open, a pane with GDB running, etc. Tmux is a "terminal multiplexer" that allows you to do just this. It is a terminal based program, and thus can be run over SSH without X forwarding. Many TAs have a lot of experience with this. -->

<!--## Syntastic
Syntastic is a Vim plugin that will automatically compile your code whenever you save it, and will show you your compile errors right in Vim. Needless to say, this is extraordinarily useful.

To download and set up Syntastic, first follow the instructions in the "Installation" section of [this github page](https://github.com/scrooloose/syntastic) (the setup is mercifully short). Then, add the following line to your `~/.vimrc` file:
```
let g:syntastic_c_checkers = ['make']
```
That line will tell Syntastic to compile your code with the Makefile in the current directory rather than by using gcc directly.-->