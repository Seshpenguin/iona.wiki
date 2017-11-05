# Creating an FCIona Development VM

Spinning up you're very own FCIona development VM is easy! (maybe.)

The base of the VM is:
* Fedora (installed using the minimal netinst ISO)
* XOrg
* Budgie (the DE)
* LightDM (the Display Manager)
* lightdm-webkit2-greeter (The greeter/locker, installed from the Copr repo)

As for preinstalled software:
* FireFox
* Kodi
* Standard GNOME apps (Nautilus, GNOME Terminal, etc)
* Arc Theme
* Paper Icons
* Iona Modules (Stuff in this repo!)

It's that simple! For running the VM, we use QEMU-KVM with the following command:
```bash
$ qemu-system-x86_64 -enable-kvm -localtime -m 2G -vga qxl -cpu host -hda FCI.qcow2 -device virtio-net,netdev=net0 -netdev user,id=net0 -smp 8,cores=4,threads=2 -usbdevice tablet -usbdevice keyboard  -device virtio-serial-pci -device virtserialport,chardev=spicechannel0,name=com.redhat.spice.0 -chardev spicevmc,id=spicechannel0,name=vdagent -spice unix,addr=/tmp/vm_spice.socket,disable-ticketing -soundhw hda
```
...with a HDD Image created using the following command:
```bash
$ qemu-img create -f qcow2 FCI.qcow2 64G
```
...and connecting to the VM using this command:
```bash
remote-viewer spice+unix:///tmp/vm_spice.socket
```
Finally, sprinkle on some visual tweaks, desktop background, settings and...

**And that's it!**
You should have something that looks like this:
![](https://i.imgur.com/CSMNJpu.png)

As an aside, a pre-built VM image may come out soon, but it'll be remotely hosted and quite large (>15GB).