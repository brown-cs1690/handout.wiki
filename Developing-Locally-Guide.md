# Developing Locally
You will need to run and compile code for this class in a Linux-based environment. This means you can either use department machines to work, or you can install Vagrant, a way to manage virtual machines. Note that as of right now, VirtualBox does not support virtualization for ARM processors, thus we recommend that you run your code on department machines. Please see the section on department machines below.

## Connecting to Department Machines 
There are a couple of options with working from department machines: 

- Connecting to department machines using [SSH](https://cs.brown.edu/about/system/connecting/ssh/). You can develop locally, but you will have to `ssh` through a terminal window locally to run your code. 
- One option that we recommend is to using VSCode to connect to the department machines through `ssh`, more instructions of which can be found [here](https://cs.brown.edu/about/system/connecting/). Note that if developing Weenix (or any project that needs X11 Forwarding), you will need a separate SSH window when trying to run weenix (`./weenix -n`).
- Using [FastX](https://cs.brown.edu/about/system/connecting/fastx/) to develop remotely and locally on department machines. 
- You can also use Fuse/SSHFS, a guide for which can be found [here](https://docs.google.com/document/d/1QMgbCEEKDnsVgMhX90ZmLSi68JsaU3lr3Oyt39zRWcI/edit#heading=h.gjdgxs).

### VSCode SSH Example Config
If using VSCode to ssh into the department, we suggest you use an example config file
```
Host BrownCS
  HostName fastx-cluster.cs.brown.edu
  User <cs_login>
  ConnectTimeout 60
```

## Virtual Machines
 
### What is virtualization?
You’ll no longer have to create an ssh connection or depend on the department machines to run your code. After setting up your VM, you’ll be able to edit files locally and then compile them in your VM with ease.

### Setup
Follow the instructions to [setup Vagrant here](https://docs.google.com/document/d/1smtXZF_3lgogzD4JJzcsmnHJaxJcw2w9UDjidpJNKRM/edit#heading=h.dgsllnq0w6fa)—provided from cs33. This process will take less than thirty minutes and save you a lot of time!

**Software Used**

* Download [Vagrant](https://developer.hashicorp.com/vagrant/downloads) 
* Download [VirtualBox](https://www.virtualbox.org/wiki/Downloads) 

Please use this cs1670-specific [Vagrantfile](https://gist.githubusercontent.com/ess476/321a1da04061d8dec24c9f1e9624a2bd/raw/28ebfb144a4f0b3a8d0d6f38388bb40e0e8a78f7/Vagrantfile) (also in every assignment stencil!), instead of the one provided in the guide. Note that when you are setting up a VM for Weenix, there is also a Vagrantfile in the stencil. When running Weenix, it is important that when you ssh, you enable X forwarding with the following command: `vagrant ssh -- -Y`, see [[Getting Started with Weenix]] for more information. 

**Using the VM**

The commands that you will mostly frequently use are the following: 
* `vagrant up` will turn on your VM
* `vagrant halt` will turn off your VM (you will have to run `vagrant up` in order to use your VM)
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
