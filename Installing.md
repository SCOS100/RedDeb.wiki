```
-* WARNING!!! *-

This tutorial involves modifying
patitions and working with Linux
as a whole.
I am not responsible for any
damage made to said device,
and I will not take responsibility.

-* WARNING!!! *-
```
# Part 1: What we'll do
In this tutorial I'll show you how we can install RedDeb, aka Redmi Debian, on a device. This tutorial is able to install, but not limited to: Ubuntu, Debian, Alpine and more, all on your phone (Altought we will be installing Alpine). To do this, you'll need:

1. Your Redmi phone (we'll cover the Redmi Note 11 here).

2. An USB hub with charging capabilities for the Redmi Phone.

3. A USB keyboard and mouse (you can use a wireless dongle if you have one). 

# Part 2: The setup
To start, you'll need Termux. You should already be comfortable using it, or at least be comfortable using Linux.

First, type in this command:
```
apt update && apt upgrade && apt install exfatprogs root-repo && apt install lxc
```
This will install mkfs.exfat and LXC, which will be needed.
```
-* WARNING!!! *-

The following repo we will be using
has a chance of freezing the
device after exiting Termux,
this is not the kernel's fault,
and it will not break your device.
A forced-reboot by holding the power
button until the screen turns black
should be enough to un-freeze it.
This is because of CGroups2,
the thing that Android uses
by default, but this repo
automatically unmounts it.

-* WARNING!!! *-
```