## Blackbox Master Machine Setup

Currently, no setup is needed on the master machine.

## Key Exchange

The public key `~cats/.ssh/id_rsa.pub` from the slave (where the test is run) must be copied to the master's `~cats/.ssh/authorized_keys` to allow for password-less copy from master to slave.

## Blackbox Slave Machine Setup

On the slave (if this is the same machine as master then the git repository is already cloned and that line should be skipped) verify environment for slave machine set up.
As user **cats** execute:

```
    source ~/.catsrc
    git lfs env
    # git lfs must be available
```

Symbolic link **/var/tmp/cats -> /apps** with write permissions must exists in order to install Oracle.

```
    cd
    git clone git@github.com:ctbtosa/cats.git   # if necessary
    cd cats/blackbox
    ln -s ${CATS_HOME} /var/tmp/cats            # if necessary
    ./setup-slave.sh
```

The above, amongst other things, installs an Oracle XE instance. Now reboot the slave because Oracle can get into a confused state after completing the above setup instructions. Before rebooting, it is advisable to ensure that Oracle is started automatically on bootup of the slave. One convenient way to do so is to add a crontab entry for user **cats**. This can be done with the `crontab -e` command. Add the following line:

    @reboot <value of $CATS_ETC_INITD>/oracle start

This has been done on all slaves currently running at the IDC in preference to using the `/apps/etc/init.d` mechanism since it does not require admin intervention to re-configure.

## Administering Oracle

The default configuration of Oracle should suffice to access the local Oracle XE instance. If you wish to configure access to other Oracle instances, the scripts in `$ORACLE_HOME/network/admin` will need adjustment. Note that `$ORACLE_HOME` is set by sourcing the `.catsrc` configuration script.

For example, to configure a slave VM to gain access to the IDC databases:

* Add content of devlan `tnsnames.ora` to `tnsnames.ora`.

    - In `/cots/oracle` it is managed by the DBAs, so it might get out-of-date.

* Add `sqlnet.ora` file from devlan.

    - Comment out the `NAMES.DEFAULT_DOMAIN` line with a '#'.

    - Modify to set SQLNET.WALLET_OVERRIDE = FALSE **unless** wallets from `~cats/.oracle` are going to be used.

* Add `ldap.ora` file from devlan.

The post-install `$ORACLE_HOME/network/admin` configuration is backed up to a tarball located in `$CATS_ORACLE_BACKUP`, so it is easy to revert to a functional state. The `$CATS_ORACLE_BACKUP` directory contains further tarballs that comprise a cold-backup of the initial Oracle state. These further tarballs are used to return Oracle to its initial state before the [Load Schema script](https://github.com/ctbtosa/cats/blob/master/oracle/load-schema.sh) loads a schema.