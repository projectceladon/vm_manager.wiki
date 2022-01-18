**Verified on:**  
>Hardware: KBL-NUC/CML-NUL  
>OS: Ubuntu18.04/Ubuntu20.04


## Tutorial
### 1. Prerequisites setup for Host Environment
Download [celadon release](https://github.com/projectceladon/celadon-binary), e.g.: [CIV_00.20.02.24_A10](https://github.com/projectceladon/celadon-binary/blob/master/CIV_00.20.02.24_A10/caas-releasefiles-userdebug.tar.gz)
```bash
$ mkdir ~/setup/
$ #Put release tarball under ~/setup/.
$ cd ~/setup
$ tar zxvf caas-releasefiles-${build_variant}.tar.gz
$ sudo -E ./scripts/setup_host.sh
```
### 2. Create a new folder to hold guest specified resources
```bash
$ mkdir ~/caas1
$ cp ~/setup/OVMF.fd ~/caas1/
$ mkdir -p ~/caas1/vtpm0
```

### 3. Install vm-manager
#### Method 1 -- Download [release package](https://github.com/projectceladon/vm_manager/releases)
```bash
$ sudo apt-get install ./vm-manager_vx.y.z_$OS_VER.deb #or sudo dpkg -i vm-manager_vx.y.z_$OS_VER.deb && sudo apt-get -f install
```

#### Method 2 -- Build and install from source:
```bash
$ #Get source code from https://github.com/projectceladon/vm_manager.git
$ sudo apt-get install --yes make libglib2.0-dev libncurses-dev libuuid1 uuid-dev libjson-c-dev devscripts build-essential lintian debhelper
$ debuild -b -uc -us
$ sudo dpkg -i ../vm-manager-x.y.z_*.deb #or sudo apt-get install ../vm-manager-x.y.z_*.deb
```

### 4. Usages
```bash
civ@civ-NUC7i7DNHE:~$ vm-manager -h
Usage:
        vm-manager [-c] [-i config_file_path] [-d vm_name] [-b vm_name] [-q vm_name] [-f vm_name] [-m vm_name] [-l] [-v] [-h]
Options:
        -c, --create
                Create a new CiV guest
        -i, --import
                Import a CiV guest from existing config file
        -d, --delete
                Delete a CiV guest
        -b, --start
                Start a CiV guest
        -q, --stop
                Stop a CiV guest
        -f, --flash
                Flash a CiV guest
        -u, --update
                Update an existing CiV guest
        -l, --list
                List existing CiV guest
        -v, --version
                Show CiV vm-manager version
        -h, --help
                Show this help message
```

### 5. Create a new CiV
There are two options to create/configure a CiV instance
#### Option 1 -- TEXT based UI:
```bash
$ vm-manager -c
```
Fill all required fields and save. (currently flashfiles and extra fields are optional, all other fields must be filled)
Example:
![TUI](https://user-images.githubusercontent.com/35018399/91111424-17bcb900-e6b3-11ea-8b45-a9e6a1f1a3f0.png)

After **SAVE**, a ini file will be created under ~/.intel/.civ/civ-1.ini

#### Option 2 -- create/modify ini file directly:
* create folder to store civ config file
```bash
$ mkdir -p ~/.intel/.civ/
```
* create config file

For example, you want to name your civ instance as **civ-1**,
then you need to create **civ-1**.ini under ~/.intel/.civ/
```bash
$ touch ~/.intel/.civ/civ-1.ini
```
* modify config file as your wish

Follow the sample ini to config your civ instance: [guest01.ini](https://github.com/projectceladon/vm_manager/blob/master/sample/guest01.ini)

### 6. Flash virtual disk if required
>If the virtual disk image is already flashed, you can skip this step.
```bash
$ vm-manager -f civ-1
```
### 7. Start Guest
```bash
$ sudo vm-manager -b civ-1
```

### 8. List Guests
```bash
$ sudo vm-manager -l
```

### 9. Stop Guest
This command will force to quit the guest
```bash
$ sudo vm-manager -q civ-1
```

### 10. Other useful commands
##### Import an existing config file
```bash
$ vm-manager -i civ2.ini
```

##### Delete a CiV config
```bash
$ vm-manager -d civ-1
```

##### Update/Modify a CiV config
```bash
$ vm-manager -u civ-1
```