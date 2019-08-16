Cats supports running the DFX Blackbox tests with Valgrind for detecting memory management issues in DFX and the associated libraries. The Blackbox tests that support Valgrind are the following:
* DFX-detection
* DFX-evch
* DFX-noiseamp
* DFX-origamp
* DFX-recall

## Installation
No additional installation step is necessary for running DFX Blackbox tests using Valgrind. Valgrind is included in the IDC baseline and in the installation script for CentOs packages.

## Configuration
The  Valgrind tests can be switched on for all DFX Blackbox tests using the environmental variable RUN_VALGRIND_TESTS. This will execute the DFX binary via Valgrind. Due to the very long run time compared to calling an application without Valgrind a new reduced time interval has been defined which is 15 minutes duration instead of 60 minutes for the standard quick Blackbox tests. There is no distinction between quick and extended Blackbox tests using Valgrind, this means the variable RUN_EXTENDED_TESTS has no effect for the DFX Blackbox tests if RUN_VALGRIND_TESTS is set to 1. The time interval can be changed using the environmental variables according to the table below. 
It is also possible to specify command line parameters for Valgrind by setting the environmental variable VALGRIND_PARAMETERS. For details see the table below. Since there are many memory related issues in the code of the local Oracle database, there are two suppression files present in the dfx repository that are added to the Valgrind parameters by default. These two files suppress errors in the Valgrind output that are known or cannot be fixed because they are in code not maintained by the CTBTO, as it is the case for the Oracle database.  

 environment variable                             purpose                                                              
 ------------------------------------------------ ----------------------------------------------------------------------
 RUN_VALGRIND_TESTS                               If set, the DFX applications are called using Valgrind in the CATS.<br>Blackbox tests and a reduced time interval is used.
 CATS_BLACKBOX_PIPELINE_STARTTIME_VALGRIND_QUICK  start of the reduced time interval for Valgrind CATS tests,defined in .catsrc
 CATS_BLACKBOX_PIPELINE_STARTTIME_VALGRIND_QUICK  end of the reduced time interval for Valgrind CATS tests, defined in .catsrc
 VALGRIND_PARAMETERS                              specifies parameters for Valgrind, if empty default parameters are used. The following parameters are added anyway and must not be present in the variable: 
                                                 \--suppressions=\${WORKSPACE}/dfx/valgrind/DFX.supp 
                                                 \--suppressions=\${WORKSPACE}/dfx/valgrind/system.supp 
                                                 \--log-file=valgrind_logname-valgrind-result.txt

## Testing
The Blackbox tests can be run as usual (using the generic-build-and-test-launcher.sh). If the environmental variable RUN_VALGRIND_TESTS is set, the Valgrind tests are executed instead of the normal Blackbox tests (only for DFX). 
The Valgrind results are written to logfiles located in the log directories for the present DFX blackbox tests. After executing a DFX test, these files are grepped for the Valgrind error summary and using the Robot framework it is checked if the number of errors has increased compared to the target results. For that an additional function is implemented in RoboTest.py (Grep File and Compare to Limit).
## Known Issues
The default Valgrind installation on CentOs 6.10 fails if it is executed in a VM. This can be solved by downloading, compiling and installing a more recent version (3.15.0 was tested successfully).

  Right     Left     Center     Default
-------     ------ ----------   -------
     12     12        12            12
    123     123       123          123
      1     1          1             1

Table:  Demonstration of simple table syntax.

-------------------------------------------------------------
 Centered   Default           Right Left
  Header    Aligned         Aligned Aligned
----------- ------- --------------- -------------------------
   First    row                12.0 Example of a row that
                                    spans multiple lines.

  Second    row                 5.0 Here's another one. Note
                                    the blank line between
                                    rows.
-------------------------------------------------------------

Table: Here's the caption. It, too, may span
multiple lines.

----------- ------- --------------- -------------------------
   First    row                12.0 Example of a row that
                                    spans multiple lines.

  Second    row                 5.0 Here's another one. Note
                                    the blank line between
                                    rows.
----------- ------- --------------- -------------------------

: Here's a multiline table without a header.

: Sample grid table.

+---------------+---------------+--------------------+
| Fruit         | Price         | Advantages         |
+===============+===============+====================+
| Bananas       | $1.34         | - built-in wrapper |
|               |               | - bright color     |
+---------------+---------------+--------------------+
| Oranges       | $2.10         | - cures scurvy     |
|               |               | - tasty            |
+---------------+---------------+--------------------+

| Right | Left | Default | Center |
|------:|:-----|---------|:------:|
|   12  |  12  |    12   |    12  |
|  123  |  123 |   123   |   123  |
|    1  |    1 |     1   |     1  |

  : Demonstration of pipe table syntax.
  
| One | Two   |
|-----+-------|
| my  | table |
| is  | nice  |