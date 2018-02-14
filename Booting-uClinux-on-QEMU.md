### Booting uClinux with QEMU
```bash
$ qemu-system-arm -M versatilepb -kernel images/zImage --append "console=ttyAMA0,115200" -nographic
```
=> Booting log ^^: [boot.log](../blob/master/boot.log)

### Dump the memory from QEMU

After booting uClinux on QEMU, on the console, press `Ctrl + a` then `c` to switch to QEMU monitoring console. 

#### With dump-guest-memory?
```
(qemu) dump-guest-memory -p ./guest-mem.dump
```

#### With pmemsave

Dump the memory (256M):
```
(qemu) pmemsave 0 0x0fffffff mem.dump