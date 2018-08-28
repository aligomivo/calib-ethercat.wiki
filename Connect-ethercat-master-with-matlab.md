### Description

To connect your slaves with MATLAB using EtherCAT you can use the etherlab library. This manual gives installation instruction to set up your Matlab etherlab library :

### Installing MATLAB

If u have MATLAB already installed skip this section to the *symbolic link to the MATLAB* one.
Make an installation folder with the proper permissions:

`cd /usr/local/
sudo mkdir ./MATLAB
sudo chown <username>:users /usr/local/MATLAB/`
>((<username>:your Linux login user name))

Download the installer for MATLAB from the [Mathworks webpage](https://www.mathworks.com/downloads/) using a MathWorks account. Put the zip file in the “Downloads” directory. Unzip and start the installer by:

`cd ~/Downloads/
unzip matlab_<version>cd ./matlab_<version>/
./install -d ./matlab_<version>`

### symbolic link to the MATLAB

Now, follow the installation wizard. Make sure the installation folder is set to “/
usr/local/MATLAB/”. After successfully finishing the installation and activating
make a symbolic link to the MATLAB executable:

`sudo ln -s /usr/local/MATLAB/R2014b/bin/matlab /usr/local/bin/`

Just the `matlab` command will start a Matlab session from the terminal.
Set the permissions to MATLAB search paths:

`sudo chown <user>:users /usr/local/MATLAB/<version>/toolbox/local/pathdef.m
sudo chmod 664 /usr/local/MATLAB/<version>/toolbox/local/pathdef.m`
>don't forget to change <version> to your MATLAB version :zipper\_mouth: 

Now you have to continue the installation in the command line inside MATAB:

`>> cd /usr/local/etherlab/rtw/`

`>> setup_etherlab`

### The EtherLab Library

The EtherLab library `etherlab_lib` was designed to allow the creation of
EtherLab models. It contains blocks for all supported EtherCAT slaves, plus a
generic slave block for slaves that are not (yet) in the library, and this is the
block that'll use and configure. To show the library window , the commands
below have to be entered in MATLAB:

`>> etherlab lib`


### Creating, Building and Running a Real-time Model

#### Setting up Simulink Models

At Code Generation → Interface, choose options "Classic call interface". Also
make sure that "Support for non-finite numbers is unchecked. For higher
Matlab versions (>=2017?) the "classic call interface" setting is hidden in the
"Commonly used parameters". Instead, look for it in the "all parameters" tab.
For detailed configuration please take a look on [this](https://etherlab.org/download/etherlab/etherlab-2.1.0.pdf)


#### Configuration of the generic slave block:

we have to make it support our specific EtherCAT slave (the pelvis board in this case), so we have to provide a Slave File, which is a Matlab script/function (i.e., a .m file) which returns a struct containing all configuration data. The name of this function is entered as one of the parameters of the Generic Slave block (on compilation, the
function is executed and the returned struct is used by the Generic Slave
block for further configuration). 
Below is is described how to make the Slave

##### Creating a Slave File
in your shell type:

`ethercat slaves`

you will have a list of the connected slaves.Here I have just one slave connected.

>put the screen shot

You should be able to see your slave in this list, there's an index that tells you which slave has which number.
Now this number is available you can enter:

`ethercat pdos --position <index> --skin etherlab > <file_name>.m`

You'll have to replace <index> with the index you found above, and use a
good descriptive name for your slave on the position of <file_name>. For example:

`ethercat pdos --position 0 --skin etherlab > pelvis_config.m`

If you use this file directly with the Generic Slave block, it will get as many
inputs and outputs as there are on the actual slave. However, the variable
types may be wrong (which needs manual adjustment) and further (manual)
configuration can improve the usability of the block.

Below, some possibilities for configuration are explained shortly. To
understand in detail what is described in the generated .m file, take a look at
[this](https://www.symbitron.eu/wiki/images/4/44/EtherLAB_SlaveHelp3.odt)

>#### Create settings / SDO objects(loading...)
