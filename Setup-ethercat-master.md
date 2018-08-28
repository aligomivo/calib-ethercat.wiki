## EtherLab description :

EtherLab is an open source toolkit for rapid real time code generation under
Linux. It enables compiling MATLAB/Simulink models and running on a real
time Linux system. Given that the computer an Ethernet port available, the
computer can become a master device for several slaves using the EtherCAT
communication protocol. This manual gives step-by-step instruction on how to
set up a real time control framework using EtherCAT master-slave communication.
The hardware setup used for this manual consists of a PC
that will be configured as EtherCAT master device. The EtherCAT slave
device that will be connected to the master is a Pelvis Board. This manual
gives installation instruction for the following software components:
  - OpenSUSE 13.1 x64
  - Kernel desktop
  - EtherLab 2.1.0. including MATLAB integration
  - IgH EtherCAT Master 1.5.2

>you can use any distribution of linux in next updates I will use an Ubuntu distribution to install etherlab (stay tuned :p)

This manual will not include how to install a linux distribution neither the real
time kernel.

### Using EtherCat without Real Time kernel:

Ethercat master can run with a non real time kernel, to do so u have to check
what’s the currently active kernel on the pc by typing `uname -r` then get the
sources by typing :

For OpenSuse:

`sudo zypper -n install kernel-desktop-devel=<version returned by unam -r>`

>For Ubuntu:(to check)
>sudo apt-get install kernel-desktop-devel=<version returned by unam -r>

### Install Master Software

Install all packages at once from the command line by typing (one command
which is divided over two lines):

`sudo zypper -n install java-1_7_0-openjdk cmake autoconf
automake gcc gcc-c++ log4cplus-devel \
commoncpp2-devel libyaml-devel libX11-devel fftw3-devel
fltk-devel doxygen`

### Installing EtherLab 2.1.0

First, set up the installation directory and permissions for etherlab

`cd /usr/local/
sudo mkdir etherlab
sudo chown <username>:users
sudo chmod 775 ./etherlab/
cd ./etherlab
mkdir src
cd ./src
./etherlab/`

>((<username>:your Linux login user name))

Now, download and extract the etherlab tar files:

`cd /usr/local/etherlab/src
wget http://www.etherlab.org/download/etherlab/etherlab-2.1.0.tar.bz2
tar xjf etherlab-2.1.0.tar.bz2`

Proceed with the installation:

`mkdir etherlab-2.1.0-build
cd etherlab-2.1.0-build/
cmake -DPREFIX=/usr/local/etherlabmake
make install
../etherlab-2.1.0`

### Installing the IgH EtherCAT master 1.5.2 (current version)

Download the ethercat master source files:

`cd /usr/local/etherlab/src
wget http://www.etherlab.org/download/ethercat/
ethercat-1.5.2.tar.bz2
tar xjf ethercat-1.5.2.tar.bz2`

The next part is hardware specific, so before continuing to the installation, the
driver of the Ethernet port of the system should be known, supported drivers
are *8139too, e100, e1000, r8169*. In the next commands, make sure that the
proper driver is selected (use: --enable-<driver> and —disable-<driver>)

`cd ./ethercat-1.5.2/
./configure --prefix=/usr/local/etherlab --disable-8139too —enable-(your driver)`

If your driver is not in the list or after entering the command line you get some errors
about The availability of EtherCAT drivers that’s not supported by the kernel version, u can use the generic driver:

`./configure --prefix=/usr/local/etherlab --disable-8139too —enable-generic`

After that, you have to install your module

`
make
make modules
make doc
sudo make install
sudo make modules_install
sudo /sbin/depmod`

Make a symbolic link to the ethercat master:
`
sudo ln -s /usr/local/etherlab/bin/ethercat /usr/local/bin/`

The EtherCAT Master should be run as a service.So the init script and the
sysconfig file (after modification) have to be copied (or linked) to the
appropriate locations.
so we have to customize the sysconfig file /etc/sysconfig/ethercat first:
`
cd /usr/local/etherlab/
sudo nano etc/sysconfig/ethercat`

The minimal customization is to set the
MASTER0_DEVICE variable to the MAC address of the Ethernet device
and selecting the driver(s) to load via the DEVICE_MODULES variable.
Like the configuration below:

![image](/uploads/2278a927bacada3da0d027720e949b0d/image.png)

>if u have used the generic driver u should put `generic` in DEVICE_MODULES.

Now, the files can be copied to the folders and start the service:

`cd /usr/local/etherlab/
sudo cp etc/sysconfig/ethercat /etc/sysconfig/
sudo ln -s /usr/local/etherlab/etc/init.d/ethercat /etc/init.d/
insserv ethercat`

The EtherCAT master service can now be started using:

`sudo /etc/init.d/ethercat start`

To check the status of the master u can do

`sudo /etc/init.d/ethercat status`

To run the ethercat service without root, a rule file has to be created:

`cd /etc/udev/rules.d/
Sudo kwrite 99-EtherCAT.rules`

In the file add the line:

`“KERNEL==“EtherCAT[0-9]* “ , MODE=”0664” , GROUP=”users”`

Or you can simply type the command line :smile: 

`echo 'KERNEL=="EtherCAT[0-9]*" , MODE="0664" , GROUP ="users"' | sudo tee /etc/udev/rules.d/98-EtherCAT.rules`

And now you can start your master just by typing :rocket: 

`Ethercat start`

And to check the state of your master :

`Ethercat master`

To have the full list of the command line that u can type
to communicate with your slave and access the EtherCAT
bus, to retrieve the slave's configuration information,
the slave's status, to transmit/receive SDOs(service data
objects), and the like. You have to type or check the [Igh EtheCAT master documentation](https://www.etherlab.org/download/ethercat/ethercat-1.5.2.pdf)

`ethercat`

![image](/uploads/d90b27f788fab198c848ec77d46db0ad/image.png)

### set the slave to the ‘OP’

To set the slave to the ‘OP’ mode you have to run an application, to do this u have to configure your file with a bus configuration,an example from the installation tree that I have modified by the configuration of my network,can be found with the files [main.c] (depends on your installation, in my case I have just one slave connected to the master).Refer to the examples and the doxygen source code documentation for information, if interested.


Constructing an EtherCAT application requires the following elements : 

 - Include “ecrt.h”, the user-space real-time interface library. Other interfaces are available and documented in the doxygen html reference.

 - Declaration of all global variables relating to the ethercat master and the application's implementation of the interface to the hardware.
 - Either explicit declaration of the PDOs of the hardware to be used, or applying the PDO configuration data at run time.
 - Requesting a master instance from the master kernel module. You can have more than
one master instance that share access to the master module, but locking the resource to
prevent conflicts is up to you.
 - Registration of the PDO entries, and collecting the relevant data into domains.
 - Activating the master and filling in the domain data.
 - Applying the configuration specified.
 - Cyclically exchanging the data with the slaves through the domain and relevant calls to the ecrt library.
 - Releasing the master when finished.



As said before,in files I have put a complete example that reads an input module and print the input data. Relevant comments are inserted.
To run the application u have to modifie the file with your configuration and replace `ethercat/example/user/main.c` with your file and type `make` then run `./ec_user_example` . enjoy !
