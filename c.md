c development, what I want to be doing in my head when I say I'm a developer.

# Configure environment
* install tools
```bash
sudo apt update
sudo apt-get dist-upgrade
sudo apt autoremove
sudo apt install build-essential
sudo apt install splint
sudo apt autoremove
```

* prebuild
```bash
# lint
splint main.c
```

* build
```bash
# build with header in current
gcc main.c dweightfunc.c -I.
```

* environment
```bash
# show gcc library locations
`gcc -print-prog-name=cpp` -v
```