Use case: Used if you do not have access to root password on a kali box

1. Reboot the device 

2. During reboot press space to open bios

3. Press e while hovering over "Kali GNU/Linux"

4. Run `mount -rw -o remount /` 

5. Run 'passwd' and set your password of choice

6. Run `sync` and `umount` commands and then powercycle the device