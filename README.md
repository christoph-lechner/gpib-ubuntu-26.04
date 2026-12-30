# Installation Notes
2026-12-11

Goal: Install **Ubuntu 26.04LTS** and **Linux GPIB v4.3.7** with **National Instruments PCI-GPIB** card to access test equipment via GPIB bus.

Status:
- Working
- TODO: pin version of Linux Kernel packages (automatic updates of Kernel packages may break Linux gpib modules).

## Preparing Ubuntu installation with remote access
Started with fresh Ubuntu 26.04LTS Desktop installation.

Installed `openssh-server` package to have SSH remote access, then logged into the machine.

## Installing linux-gpib
Downloaded source code package `linux-gpib-4.3.7.tar.gz`.
While this most recent version of Linux GPIB (as of December 2026) is for Linux Kernel versions up to 6.17 (and my Ubuntu 26.04LTS installation uses 7.0.0 Kernels), the compiled Kernel modules still appear to work (at least this is true for the `tnt4882` module required for the National Instruments PCI-GPIB card).

For the preparations, we follow the tutorial at https://www.gpibee.com/tutorials/linuxgpib.html .
```
sudo apt install git build-essential automake make libtool flex bison
sudo apt install python3-dev python3-setuptools python3-wheel python3-packaging
```

To build the user-space components:
```
cl@clmucpc:~/linux-gpib$ tar -xzf linux-gpib-4.3.7.tar.gz 
cl@clmucpc:~/linux-gpib$ cd linux-gpib-4.3.7/
cl@clmucpc:~/linux-gpib/linux-gpib-4.3.7$ tar -xzf linux-gpib-user-4.3.7.tar.gz
```
In the directory extracted from the tarball we run:
```
./configure --sysconfdir=/etc
make
sudo make install
```

For the Kernel drives/modules:
```
cl@clmucpc:~/linux-gpib/linux-gpib-4.3.7$ tar -xzf linux-gpib-kernel-4.3.7.tar.gz
cl@clmucpc:~/linux-gpib/linux-gpib-4.3.7$ cd linux-gpib-kernel-4.3.7/
```
Running `make` to build it.

Some warnings while building it (the build does not stop with an error, though):
```
[..]
warning: the compiler differs from the one used to build the kernel
  The kernel was built by: x86_64-linux-gnu-gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0
  You are using:           gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0
warning: pahole version differs from the one used to build the kernel
  The kernel was built with: 131
  You are using:             0
[..]
```
The machine is missing the `pahole` binary. Installing the `dwarves` package gives `pahole` version `v1.31` (which corresponds to "131" in above error message).

What remains are the messages of the type
```
Skipping BTF generation for tnt4882/tnt4882.ko due to unavailability of vmlinux
```
which we ignore, because we don't plan to debug the code.

To install the Kernel modules:
```
sudo make install
```

### Preparing for the test
I have a National Instruments PCI-GPIB card in the PC, to load the required Kernel module:
```
cl@clmucpc:~/linux-gpib/linux-gpib-4.3.7/linux-gpib-kernel-4.3.7$ sudo modprobe tnt4882
cl@clmucpc:~/linux-gpib/linux-gpib-4.3.7/linux-gpib-kernel-4.3.7$ sudo dmesg
[ 1430.763000] gpib_common: loading out-of-tree module taints kernel.
[ 1430.763007] gpib_common: module verification failed: signature and/or required key missing - tainting kernel
[ 1430.763813] gpib_common: Linux-GPIB 4.3.7 core driver loaded
```

Next, the GPIB configuration needs to be loaded. Because I use a National Instruments PCI-GPIB, I don't need to change the configuration file that came with linux-gpib:
```
cl@clmucpc:~$ md5sum /etc/gpib.conf
c1c664631752ca2111dc6afc908e0ff8  /etc/gpib.conf
cl@clmucpc:~$ sudo gpib_config
```

### Testing it
On GPIB address 6, I have connected a HP3478A multimeter. This device does not support `*IDN?`, so to demonstrate GPIB communication we send the model-specific command `D2HALLOWORLD` to display a message on the display.
```
cl@clmucpc:~$ sudo ibtest
Do you wish to open a (d)evice or an interface (b)oard?
	(you probably want to open a device): d
enter primary gpib address for device you wish to open [0-30]: 6
trying to open pad = 6 on /dev/gpib0 ...
You can:
	w(a)it for an event
	write (c)ommand bytes to bus (system controller only)
	send (d)evice clear (device only)
	change remote (e)nable line (system controller only)
	(g)o to standby (release ATN line, system controller only)
	send (i)nterface clear (system controller only)
	ta(k)e control (assert ATN line, system controller only)
	get bus (l)ine status (board only)
	go to local (m)ode
	change end (o)f transmission configuration
	end read on recei(p)t of EOS character
	(q)uit
	(r)ead string
	perform (s)erial poll (device only)
	change (t)imeout on io operations
	request ser(v)ice (board only)
	(w)rite data string
	send group e(x)ecute trigger (device only)
: w
enter a string to send to your device: D2HALLOWORLD
sending string: D2HALLOWORLD

gpib status is: 
ibsta = 0x2100  < END CMPL >
iberr= 0

ibcntl = 13
You can:
	w(a)it for an event
	write (c)ommand bytes to bus (system controller only)
	send (d)evice clear (device only)
	change remote (e)nable line (system controller only)
	(g)o to standby (release ATN line, system controller only)
	send (i)nterface clear (system controller only)
	ta(k)e control (assert ATN line, system controller only)
	get bus (l)ine status (board only)
	go to local (m)ode
	change end (o)f transmission configuration
	end read on recei(p)t of EOS character
	(q)uit
	(r)ead string
	perform (s)erial poll (device only)
	change (t)imeout on io operations
	request ser(v)ice (board only)
	(w)rite data string
	send group e(x)ecute trigger (device only)
: q
cl@clmucpc:~$
```

That worked:
![HP 3478A HalloWorld](./halloworld.png)

### Finishing it
For the first test, we ran `ibtest` as root, this has to be fixed.

Let's add a new system group and add the user to the group (don't forget to log in again afterwards for this change to become effective):
```
sudo groupadd --system gpib
sudo usermod -aG gpib $USER
```
The `linux-gpib` installation procedure already created the needed `udev` rules in `/etc/udev/rules.d/98-gpib-generic.rules`. They had no effect because the group `gpib` was missing.

Finally, let's reboot the machine.

We still have to run `sudo gpib_config`
after booting the machine, but we can now access the GPIB hardware without `sudo`:
```
cl@clmucpc:~$ ibtest
[... as above ...]
```

As final step, we configure `systemd` to run `gpib_config` every time the system is booted.
```
cl@clmucpc:/etc/systemd/system$ cat gpib-config.service
[Unit]
Description=Configure Linux GPIB interfaces
After=systemd-modules-load.service
Wants=systemd-modules-load.service

[Service]
Type=oneshot
# make sure kernel driver is loaded
ExecStartPre=/usr/sbin/modprobe tnt4882
ExecStart=/usr/local/sbin/gpib_config
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
cl@clmucpc:/etc/systemd/system$
```


```
cl@clmucpc:/etc/systemd/system$ sudo systemctl daemon-reload
cl@clmucpc:/etc/systemd/system$ sudo systemctl enable gpib-config.service
Created symlink '/etc/systemd/system/multi-user.target.wants/gpib-config.service' → '/etc/systemd/system/gpib-config.service'.
cl@clmucpc:/etc/systemd/system$ sudo systemctl start gpib-config.service
```

If successful, the status of the service will be `Active: active (exited)`.

### Preparing remote access
**Remark: This is not needed for normal installations. I did this because I am going to ship the PC to a different city and the remote access will be needed for the project.**

Installed `autossh`.

Create SSH key for user `cl` using `ssh-keygen`.

Transfer the **public** key to the file `~/.ssh/authorized_keys` on the target account on the target machine. For extra security add `no-pty,command="/sbin/nologin" ` before the actual public key.

Place your the `autossh` startup script into `/etc/systemd/system`.

For this machine I used port 22100 as port on the remote end of the SSH tunnel.

```
cl@clmucpc:~$ sudo systemctl daemon-reload
cl@clmucpc:~$ sudo systemctl start autossh
cl@clmucpc:~$ sudo systemctl status autossh
● autossh.service - autossh
     Loaded: loaded (/etc/systemd/system/autossh.service; disabled; preset: enabled)
     Active: active (running) since Fri 2026-12-11 20:28:20 CET; 8s ago
 Invocation: 2671f464c8254fcdb5f8110634351bb7
   Main PID: 28041 (autossh)
      Tasks: 2 (limit: 6193)
     Memory: 2M (peak: 2.6M)
        CPU: 70ms
     CGroup: /system.slice/autossh.service
             ├─28041 /usr/lib/autossh/autossh -N -oStrictHostKeyChecking=no -M 0 -o "ServerAliveInterval 1>
             └─28045 /usr/bin/ssh -N -oStrictHostKeyChecking=no -o "ServerAliveInterval 15" -o "ServerAliv>

Dec 11 20:28:20 clmucpc systemd[1]: Starting autossh.service - autossh...
Dec 11 20:28:20 clmucpc systemd[1]: Started autossh.service - autossh.
Dec 11 20:28:20 clmucpc autossh[28041]: port set to 0, monitoring disabled
Dec 11 20:28:20 clmucpc autossh[28041]: starting ssh (count 1)
Dec 11 20:28:20 clmucpc autossh[28041]: ssh child pid is 28045
```
After verifying that the SSH forwarding works and we can log in from remote through this tunnel, it is time to enable the `autossh` service.
```
cl@clmucpc:~$ sudo systemctl enable autossh
Created symlink '/etc/systemd/system/multi-user.target.wants/autossh.service' → '/etc/systemd/system/autossh.service'.
cl@clmucpc:~$
```

