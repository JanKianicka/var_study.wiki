## CATS Java

CATS requires Java 1.7 or higher for Jenkins and Jira. You may need to install this manually on a RHEL 6.x machine. On CentOS 6.x, this is done by CATS script `centos/install-baseline-centos-6.sh`. On RHEL 6.x you can as **root** run the command:

`yum install -y java-1.7.0-openjdk-devel`

Ensure `CATS_JAVA_HOME` in your `.catsrc` points to the right place. If Java 1.7.0 is installed as described above, then `CATS_JAVA_HOME` should be set to `/usr/lib/jvm/java-1.7.0`.

## CATS IDC Java

`CATS_IDC_JAVA_HOME` in `.catsrc` should point to the Java used by IDC software. This is probably the default Java 1.6 on a RHEL 6.x system. Then `CATS_IDC_JAVA_HOME` should be set to `/usr/lib/jvm/java-1.6.0`.

In CATS production VMs it is not permitted to install different Java versions directly into the operational system.
JDK is installed into ``/apps/bin/jdk<version>`` and linked by symbolic link ``/apps/bin/JAVA_HOME -> jdk<version>``.
Local installation is done by the following procedure:

* download Oracle JDK installation package (e.g. https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html , jdk-8u202-linux-x64.tar.gz) into 
  ``/apps/bin``
  
* execute script ``centos/install-java.sh`` which install local JDK and creates necessary symbolic link

* modify `CATS_JAVA_HOME` accordingly