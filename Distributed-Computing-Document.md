## Page Links
[Install singularity on a local linux machine](https://github.com/c-to-the-fazzy/cardiathena/wiki/Distributed-Computing-Document#installing-singularity-on-a-local-linux-machine)
<br></br>
[MySQL server on ARGO](https://github.com/c-to-the-fazzy/cardiathena/wiki/Distributed-Computing-Document#mysql-server-on-argo)
<br></br> 
[MySQL server in singularity container](https://github.com/c-to-the-fazzy/cardiathena/wiki/Distributed-Computing-Document#mysql-server-within-singularity)
<br></br> 
[MySQL connector for python](https://github.com/c-to-the-fazzy/cardiathena/wiki/Distributed-Computing-Document#mysql-connector-for-python)


# GMU ARGO
The Argo cluster consists of 84 nodes with over 1600 CPU cores and 44 GPUs. Preinstalled software is managed by a system called environment modules. 

## Slurm
Slurm is Argo's resource manager/job scheduler. Programs that users want to run are submitted to slurm as jobs on the head node. Slurm is able to schedule the jobs to run on the nodes using a shell script.

## Parameters 
Partition: Specify priority level by length of time to run, type of node (normal or big mem (>=40GB)), and gpu.
Priority level : LoPri = up to 5 days, HiPri = up to 12 hours

## Parallelism
Array Job: A program is ran independently many times. Example that was given was 30000%50 = 50 jobs at a time and up to 30000 times (not a limit).
Parallel processes: Allows multiple programs to communicate with each other through sockets. Multiple MPI libraries available.

## Storage
Two options here: Home directory(on the head node) can store up to 50GB with no time limit. %SCRATCH directory available with unlimited storage however a 120 day time limit is imposed. Jobs can not write to home from a compute node.

## Containers and Orchestrators
Singularity container system installed on Argo. Singularity is able to run and pull images from docker hub. A simple docker image was created, pushed to docker hub, and imported into GMU Argo successfully. 
There isn't a container orchestrator available on Argo. Attempts were made to install kubernetes/docker on Argo but requires root privileges. 

## Installing Singularity on a local Windows machine
Currently not recommended as Singularity is only available up to version 2.4 via Vagrant.
Argo currently does not support Singularity version 2.4.

## Installing Singularity on a local Linux machine
(Optional but can be helpful for testing, skip this section if done only on Argo)

### Install Go

Singularity 3.3.0 requires go lang version 1.11 or above:
<br/><br/>
`wget https://dl.google.com/go/go1.13.6.linux-amd64.tar.gz`
<br></br>

Extract the tarball:
<br/><br/>
`sudo tar -C /usr/local -xzf go1.13.6.linux-amd64.tar.gz`

Add /usr/local/go/bin to the environment variable PATH:
<br/><br/>
`export PATH=$PATH:/usr/local/go/bin`

### Testing GO is installed properly
Make a workspace directory for go and set the GOPATH environment variable:
<br></br>
`mkdir go`
<br/><br/>python database program added port number
`go env -w GOPATH=$HOME/go`

Create a hello world program named hello.go:
<br></br>
`package main`

`import "fmt"`

`func main() {`
<br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;`fmt.Printf("hello, world\n")`
<br/><br/>
`}`

Next go to the Go workspace directory and build the hello world program:
<br></br>
`go build hello`

Run it with ./go

### Install Singularity
Download Singularity 3.3.0:
<br/><br/>
`wget https://github.com/singularityware/singularity/releases/download/v3.3.0/singularity-3.3.0.tar.gz`

Extract the tarball:
`tar xvf singularity-3.3.0.tar.gz`

Go into the extract directory:
`cd singularity`

These packages libssl and libuuid are required for this to work:
<br></br>
`sudo apt install libssl-dev uuid-dev`

Configure the singularity install with:
`./mlocal`

Now cd into builddir:
<br/><br/>
`cd builddir`
<br></br>
`make`
<br></br>
`sudo make install`

Skip to section:
[MySQL server in singularity container](https://github.com/c-to-the-fazzy/cardiathena/wiki/Distributed-Computing-Document#mysql-server-within-singularity)

## MySQL server on ARGO
These modules need to be loaded at login
<br></br>
module load singularity/3.3.0
<br></br>
module load  python/3.6.7

It might be helpful to modify .bashrc (located in the home directory) so that you don’t have to load the modules every time you log on.
Add those two lines at the end of the .bashrc file, the modules will automatically be loaded on next the login.

### Create a symlink to the home directory

Next we need to create a symlink from the scratch directory to the home directory. This is done so that singularity can write some cache data to the scratch directory.
<br></br>
`cd $SCRATCH`
<br></br>
`mkdir singularity`
<br></br>
`ln -s /scratch/yourusername/singularity /home/yourusername/.singularity `

Check that your symlink has been created correctly
<br></br>
`ls -la /home/username/.singularity | grep “\->”`

Continue on to the next section.

## MySQL server within singularity
Pull the the singularity image from singularity hub:
<br></br>
`singularity pull shub://ISU-HPC/mysql`
<br></br>
Download the config files, and edit the relevant password fields in .mysqlrootpw and .my.cnf to change the root password from the default:
<br></br>
`curl https://raw.githubusercontent.com/ISU-HPC/mysql/master/my.cnf > ${PWD}/.my.cnf`
<br></br>
`curl https://raw.githubusercontent.com/ISU-HPC/mysql/master/mysqlrootpw > ${PWD}/.mysqlrootpw`
<br></br>
On Argo symlinks need to be created:
<br></br>
`ln -s /scratch/username/.my.cnf /home/username/.my.cnf`
<br></br>
`ln -s /scratch/username/.mysqlrootpw /home/username/.mysqlrootpw`

Create the necessary directories (from within the scratch directory if on ARGO or the same directory the container .sif or .simg container image is in) needed by MySQL:
<br></br>
`mkdir -p ${PWD}/mysql/var/lib/mysql ${PWD}/mysql/run/mysqld`

If on Argo run salloc, which will reserve a node to interact with:
`salloc`

Start the singularity instance of the mysql container:
<br></br>
`singularity instance start -e -c --bind ${PWD}/mysql/var/lib/mysql/:/var/lib/mysql --bind ${PWD}/mysql/run/mysqld:/run/mysqld mysql_latest.sif mysql_container`

Create a remote user. A random password will be generated to allow log-ins remotely. Record this password.
<br></br>
`singularity exec instance://mysql_container create_remote_admin_user.sh`

Next run the instance, this command runs the start script to start mysqld in the container:
<br></br>
`singularity run instance://mysql_container`

Now connections can be made to the MySQL container.

### Stop singularity instance:
To stop the singularity instance:
<br></br>
`singularity instance stop mysql_container`
<br></br>
To check running Singularity instances:
<br></br>
`singularity instance list`

*When you stop the instance or an error occurs its best to check if the lock on the socket has been released. Delete ./mysql/run/mysqld/mysqld.sock.lock
or a clean up script is available which will also clean up Argo logs
<br></br>
`wget https://raw.githubusercontent.com/c-to-the-fazzy/cardiathena/mysql-on-argo/argo/clean_argo_logs.sh`

Continue on to the next section to connect python programs to the MySQL server.

## MySQL connector for python
mysql-connector-python is required to interact with the database.

Some required packages may need to be installed (only for local machines):
<br></br>
`sudo apt-get install python3-pip python3-distutils python3-setuptools`

### Install mysql-connector-python

On linux:
<br></br>
`sudo pip3 install mysql-connector-python`
<br></br>
On Argo:
<br></br>
`pip3 install mysql-connector-python`

Download the python program:
<br></br>
On Argo or linux:
<br></br>
`wget https://raw.githubusercontent.com/c-to-the-fazzy/cardiathena/mysql-on-argo/database/mysql_database.py`

Run the program:
On Argo open up a second terminal and log in. 
<br></br>
`salloc`
<br></br>
`python3 mysql_database.py`


References:
<br></br>
https://github.com/sylabs/singularity/releases/tag/v3.3.0
<br></br>
https://golang.org/doc/
<br></br>
https://www.hpc.iastate.edu/guides/containers/mysql-server