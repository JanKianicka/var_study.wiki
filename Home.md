To configure a slave machine for running CATS, perform the following.

## Software Installation

* As the user **cats** (which must have read access to github - you may need to configure ssh keys as described in https://help.github.com/articles/generating-ssh-keys), clone ``cats`` repository:

    ```
    git clone git@github.com:ctbtosa/cats.git
    ```

* As the user **cats**, run the install scripts (if there are errors, try re-running the script - it can run multiple times without repeating successful steps):
    * install ``git lfs`` into local git installation
    
        ```
        pushd cats/git-lfs
        ./install-git-lfs.sh
        popd
        ```
    
    * setup local python virtual environment and install Robot Framework

        ```
        pushd cats/blackbox
        ./install-robot-slave.sh
        popd
        ```
    
    * install Coverage into local python virtual environment

        ```
        pushd cats/coverage
        ./install-gcovr.sh
        popd
        ```
    
    * verify local python installation
    
        ```
        which python
        /apps/bin/python/bin/python
        python
        >>> import gcovr
        >>> import robot
        >>> import argparse
        >>> import RoboTest
        ```

### Setup For Testing Interactive Applications 

If the slave machine is intended to run tests of interactive applications the installation of the following software is needed. This is not automated via scripts yet.

* operational system dependencies - as **root** execute:
  
    ```
    yum install epel-release wmctrl xdotool tesseract-devel tigervnc-server metacity
    ```
  
* opencv, sikulix and xvnc server are installed by the script - as **cats** execute:

    ```
    pushd cats/interactive
    ./install-interactive-depends.sh
    popd
    ```

## Jenkins Setup

Slave machines can run tests under the control of the master Jenkins installation.  When a new machine (or VM) is made available, Jenkins must be configured to use it.  This process is described below.

Set up password-less SSH access:

* Ensure you have already created the SSH keys on the Master (for the GitHub access) and that the key is password-less

* From the master, copy (or append) the content of ``~cats/.ssh/id_rsa.pub`` to the slave machine's ``~cats/.ssh/authorized_keys``, this will allow password-less access from the cats account on the master to the cats account on the slave

* Ensure that the `authorized_keys` file is read and write-able only by the cats account.

* Test SSH by connecting from the master to the slave.  This should work without entering a password.

* If there are still problems with password-less access after the previous step, try those tricks 
(from http://www.linuxproblem.org/art_9.html)
    * Put the public key in .ssh/authorized_keys2
    * Change the permissions of .ssh to 700
    * Change the permissions of .ssh/authorized_keys2 to 640

Inside Jenkins (Manage Jenkins):

* If testing interactive applications is desired, install the Xvnc plugin (Manage Plugins)
* Add the remote machine as a node (for each node).  Select "Manage Nodes"

    * Select "New Node", enter the name (eg., `slave1`), and select "dumb slave" (and press OK)

    * For \# of executors: same as the number of cores/CPUs in machine

    * For "Remote root directory", enter ``/tst/software/cats/data/jenkins`` replacing `/tst/software/cats/data/jenkins` with your `${CATS_DATA_JENKINS}`

    * For labels, enter appropriate labels (used to tie jobs to machines).  For now, we would recommend one or more of `triggered` and `continuous`, depending on how the slave will be used.

    * For "Launch method", select "Launch slave agents on Unix machines via SSH"

        * For "Host", enter the slave address (eg, ``192.168.56.51`` in a [[VirtualBox Setup]] or ``dlv022.idc.ctbto.org`` at the CTBTO)

        * For "Credentials", only if the dropdown is empty (i.e., not saying *cats*), then click Add, and select "Jenkins", and then:

            * Select "Kind" of "SSH Username with private key"

            * Select "Private Key" of "From the Jenkins master ~/.ssh"

            * and Add

        * If your default version of Java is not 1.7 or higher (check by typing `java -version` in a shell on the slave), then you need to set the path to Java in the "Advanced" settings, so press "Advanced":

            * In "JavaPath" enter the same value as used for `CATS_JAVA_HOME` plus `/bin/java`

        * and Save

The remote node should now start.  Selecting the node (from "Manage Nodes") and displaying the log should show something like below. It should indicate that Java 1.7 or higher was used when launching the slave client.

```
[09/13/16 15:08:22] [SSH] Opening SSH connection to 192.168.56.51:22.
[09/13/16 15:08:23] [SSH] Authentication successful.
[09/13/16 15:08:23] [SSH] The remote users environment is:
[...]
[09/13/16 15:08:23] [SSH] Checking java version of java
[09/13/16 15:08:23] [SSH] java -version returned 1.7.0_111.
[09/13/16 15:08:23] [SSH] Starting sftp client.
[09/13/16 15:08:23] [SSH] Copying latest slave.jar...
[09/13/16 15:08:23] [SSH] Copied 526,844 bytes.
Expanded the channel window size to 4MB
[09/13/16 15:08:23] [SSH] Starting slave process: cd "/cats/data/jenkins" && java  -jar slave.jar
<===[JENKINS REMOTING CAPACITY]===>channel started
Slave.jar version: 2.59
This is a Unix slave
Evacuated stdout
Slave successfully connected and online
```

The second step above can be repeated for multiple nodes.

## Access configurations
In order to run currently implemented black-box tests it is necessary to have the following access items available.
For the user `cats` add to `~/.ssh/known_hosts` entries for:

* localhost - `cats-workerXX,<IP> ssh-rsa ...`
* github - `github.com,<IP> ssh-rsa ...`
* CTBTO internal git server - `git.ctbto.org,<IP> ssh-rsa ...`
