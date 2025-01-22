# WARNING! This guide wasn't updated for the Spring 2025 Semester yet. Please refrain from setting up the development environment for now.

<!---
# Developing Locally
You will need to run and compile code for this class in an x86 Linux-based environment.

Here are the options for development in this course:
1. Connecting to department machines (Recommended) -- Compile and run your code on a department machine using SSH, FastX, etc. 
2. Virtual Machines (Vagrant) -- Note that as of right now, VirtualBox does not support virtualization for ARM processors, thus we recommend that you run your code on department machines. Please see the section on connecting to department machines below.
3. Natively -- if you run Linux on your laptop, you may be able to install QEMU and other dependencies to build and run Weenix. Run the following command to do so:

```
sudo apt-get install python2.7 python-minimal cscope nasm make build-essential grub2-common qemu xorriso genisoimage xterm gdb -y
```
If a package that is being installed is not available, please make a post on EdStem! 

If you use any other setup, we may not be able to provide support in resolving any issues that you might come across.

## Remote Development on Department Machines 

**✅ This is the recommended method for this course, especially for those with M1 Macs!**

For these methods to work, you must [set up remote access](https://cs.brown.edu/about/system/connecting/) with the Brown CS system.

### FastX
Follow this [guide](https://cs.brown.edu/about/system/connecting/fastx/) to develop remotely on department machines via a graphical interface. The advantages of this method is that you can edit your code using VSCode, run it, and debug it all on a department machine. We find that this method is the most straightforward to work with. However, the GUI can be slow at times, especially if you're working off-campus over VPN. 

### VSCode SSH

Another option is to use VSCode to connect to the department machines through `ssh`, more instructions of which can be found  at the bottom of this [page](https://cs.brown.edu/about/system/connecting/). Note that if developing Weenix (or any project that needs X11 Forwarding), the specific cluster that you are connecting to does not support X Forwarding. So while you are able to have your changes reflected on the department file system and edit it from your local machine, to run your code, **you must open a separate terminal window and SSH with X forwarding enabled into the department machines and run Weenix there. (`./weenix -n`)** 

If the guide above does not work, we would recommend editing your configuration file. 
Open the command palette by navigating to View > Command Palette and type Remote-SSH: Open Configuration File. Add the configuration below to the configuration file that exists in the `~/.ssh` directory.
```
Host BrownCS
  HostName fastx-cluster.cs.brown.edu
  User <cs_login>
  ConnectTimeout 60
```

### Github Codespaces (experimental 🧪)
A method that we've been testing is using [Github Codespaces](https://docs.github.com/en/codespaces/overview) to edit your code through a browser-based VSCode window linked to your repo. We've found that this method provides the best IDE experience, including autocomplete and IntelliSense. However, you still **must connect to a department machine (via SSH or FastX) to run and debug your code.**

### SSH
#### Mac/Linux
Follow this [guide](https://cs.brown.edu/about/system/connecting/ssh/osx/). You can develop locally, but you will have to `ssh` through a terminal window locally to run your code (and transfer your code using `scp` or Github to department machines). You will need to forward X windows but only when spawning the emulator for Weenix (QEMU). To do so, you can run `ssh <cslogin>@ssh.cs.brown.edu -Y`. The `-Y` flag is case sensitive.

#### Windows
Follow this [guide](https://cs.brown.edu/about/system/connecting/ssh/windows/). We highly recommend you also setup pageant. If you are running Weenix, you will need to use the MobaXterm instructions on the guide in order to forward X windows. 

### Fuse/SSHFS (For Mac)
Follow this [guide](https://docs.google.com/document/d/1QMgbCEEKDnsVgMhX90ZmLSi68JsaU3lr3Oyt39zRWcI/edit#heading=h.gjdgxs) to mount the department filesystem, so that you can edit you files. You will however still need to ssh into the department machines to run your code.

## Virtual Machines (Vagrant)
If you want to work on Weenix on your own machine and not have to create an ssh connection or depend on the department machines to run your code, we recommend using Vagrant. Using Vagrant and the Vagrantfile provided in the directory you cloned, you can spawn a VM running Linux with all dependencies necessary for running Weenix. *Because VirtualBox does not support virtualization for ARM processors, those who are using M1s and M2s will not be able to use this setup, please see the section on working from department machines*. 

To get this working:
1. Install an X server and an SSH client. 
* For Mac, this will be [XQuartz](https://www.xquartz.org/).
* For Windows, this will be [PuTTY](https://www.putty.org/) and [MobaXTerm](https://mobaxterm.mobatek.net/).
2. Clone your assignment repository from GitHub Classroom onto your computer and `cd` into the directory.
3. Follow the instructions to [setup Vagrant here](https://docs.google.com/document/d/1smtXZF_3lgogzD4JJzcsmnHJaxJcw2w9UDjidpJNKRM/edit#heading=h.dgsllnq0w6fa)—provided from cs33.

Please use the Vagrantfile in the assignment stencil or the one below, instead of the one provided in the guide. 
```
VAGRANT_BOX_MEMORY = 4096
VAGRANT_BOX_CPUS = 4
Vagrant.configure("2") do |config|
  # Ubuntu 18
  config.vm.box = "ubuntu/bionic64"
  config.ssh.forward_x11 = true
  # Set the Vagrant box's RAM
  config.vm.provider :virtualbox do |vb|
    vb.memory = VAGRANT_BOX_MEMORY
    vb.cpus = VAGRANT_BOX_CPUS
  end
  # Add to the vagrant box's provisioning script: install dependencies for weenix
  config.vm.provision :shell, :inline => %Q{
    sudo apt-get update
    sudo apt-get install python2.7 python-minimal cscope nasm make build-essential grub2-common qemu xorriso genisoimage xterm gdb -y
  }
end
```

4. In your assignment repository on your home computer, run `vagrant up` from the terminal on macOS or Linux, or from git bash on Windows. Vagrant will traverse up until it finds the Vagrantfile at the root of the repository, create a VM with the correct specifications, and launch it in the background (headless). This will take some time. After these steps, your virtual machine will be setup.

#### Mac/Linux
5. To ssh into the vagrant VM to run your code use the following command `vagrant ssh`
    * (Weenix) When running Weenix, it is important that when you ssh, you enable X forwarding with the following command: `vagrant ssh -- -Y`. This command is case sensitive.
6. Once you're SSH'd in, use the command `cd /vagrant` to enter the shared directory. You can compile and run your code from here.

#### Windows
5. Watch the following [YouTube video](https://www.youtube.com/watch?v=MlACzrm0SCw), which has an explanation for how to connect to your VM with PuTTY. 
6. Edit the PuTTY session settings to enable X11 Forwarding: in the "PuTTY Configuration" window, Category > Connection > SSH > X11 > Enable X11 Forwarding.
7. Run the vagrant VM by double clicking on the saved PuTTY vagrant session that was just created.
8. Once you're SSH'd in, if you are not already in your shared Weenix directory. Use the command `cd /vagrant` to enter the shared directory. You can compile and run your code from here.

### Using the VM
When you're done working, remember to run `vagrant suspend` or `vagrant halt` from the same place you ran `vagrant up`, otherwise your VM will continue running in the background. 

The commands that you will use most frequently are the following: 
* `vagrant up` will turn on your VM
* `vagrant halt` will shut down your VM (you will have to run `vagrant up` in order to use your VM)
* `vagrant ssh` allows you to connect to your VM 
* `vagrant status` allows you to check the status of your VM 
* To see more commands for `vagrant`, please see the following [resource](https://developer.hashicorp.com/vagrant/docs/cli). 

### Troubleshooting
If you’re on a Mac and VirtualBox fails to install, follow [these steps](https://medium.com/@DMeechan/fixing-the-installation-failed-virtualbox-error-on-mac-high-sierra-7c421362b5b5) to change your security settings in Systems Preferences.

If running `vagrant up` times out, we recommend trying the following steps: 
* Make sure that intel virtualization has been enabled (Windows specific)
* Run `vagrant destroy`, followed by `vagrant up`
* Make sure that the version of vagrant that you are using is up to date and turn on cable connect for the VM. You can do this by going into the VirtualBox application, selecting the VM, navigating to Settings > Network > Advanced, and turning cable connect on. 

As always, if you run into any questions or problems, please don’t hesitate to reach out to us on EdStem. 

## Frequently Asked Questions 

* If your cursor gets stuck within QEMU, you can hold `CTRL + ALT` to regain full control of the curson and move it outside of QEMU.

* If you see the following error after running `./weenix -n`: 

```
QEMU error: Could not initialize SDL(No available video device) - exiting
```
Make sure that you have both:
1. installed an X server as described in step 3 of the "Vagrant" section. 
2. if running Weenix using a VM, that you have ssh'ed with `vagrant ssh -- -Y`. 

If none of the above suggestions help, please feel free to make a post on EdStem! 

* If you see the following error after running `./weenix -n`: 

```
-bash: ./weenix: Permission denied
```
Run `chmod +x weenix` to fix it.

* If you see the following error after running `./weenix -n`: 

```
-bash: ./weenix: /bin/bash^M: bad interpreter: No such file or directory
```
Run `dos2unix weenix` to fix it.

* If you are using SSH and see the following issue when trying to gdb:
```
preinit.gdb:1: Error in sourced command file:
localhost:1234: Cannot assign requested address.
Breakpoint 1 at 0xffff80000011278b: file util/debug.c, line 216.
Breakpoint 2 at 0xffff8000001000e6: file entry/entry.c, line 10.
init.gdb:40: Error in sourced command file:
The program is not being run.
```
Make sure you are connected to Brown wifi. If you are unable to connect to Brown wifi, please use FastX instead.

* Make sure to close all QEMU windows before re-running Weenix as previous sessions can interfere.

* To avoid symlink issues that occur in VM for students who use Windows, it is recommended that files are pushed and pulled through GitHub rather than using WinSCP to transfer files from home computers to department machines.
-->

<!-- ## Cygwin -->
<!-- Cygwin may be used for editing the Weenix source files. However, we strongly recommend you **DO NOT** use it to transfer the Weenix source to your Windows computer. Doing so may cause issues with symbolic links. WinSCP and macOS users do not need to worry about this. If this happens, we recommend copying it from the department machines again using WinSCP. If this is impossible, you must manually copy all the files listed [here](/courses/cs167/content/cygwin_files_list.txt) from the location on the left to the one on the right. Similar symlink issues may arise if using SFTP on Linux. -->