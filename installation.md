This wiki page will guide you through getting ewm working on your system.

### Dependencies
 ewm is 
- `xlib` (*usually `libX11`*) dependent , make it available then you can install it as follows ...

### Installation from source

 ```sh
 $ git clone --depth=1 https://github.com/pwnwriter/ewm.git
 $ cd ewm
 $ make
 $ sudo/doas make clean install
 ```
### Arch/Artix Linux < Arch based >
with yay:
``` sh
$ yay -Syy ewm
```
with paru:
``` sh
$ paru -Syy ewm 
```

### Metis Linux 
``` sh
$ sudo/doas pacman -Syyy ewm
```

