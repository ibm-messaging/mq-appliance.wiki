There are now example expect scripts available on the github. These are to assist MQ Appliance users with basic functions that may need to be carried out. The scripts can be found in the mq-appliance/config/samples/ directory.

The scripts available and how to use them:

**1. updatefirmware.exp**
run using: expect updatefirmware.exp -appliance_password <appliance password>

A script to upgrade the firmware of an MQ Appliance to the
required level. 

The script takes 1 argument: -appliance_password <appliance password>

You must change the variables: applianceIP, applianceLogin and firmwareSourceLocation to suit your appliance. applianceLogin is the username for your appliance and the firmwareSourceLocation is the remote location of your *.scrypt3 upgrade file.

You will be prompted for the password to the remote location of your *.scrypt3 file.

**2. qm_log.exp**
run using: expect qm_log.exp -appliance_password <appliance password>

A script to download a specific queue manager error log file from
an MQ appliance to the local machine.

The script takes 1 argument: -appliance_password <appliance password>

You must change the variables: applianceIP, applianceLogin, qmName and qmLogFileName to suit your appliance. applianceLogin is the username for your appliance, qmName is the name of the Queue Manager that you wish to download an error log file from and the qmLogFileName is the name of the error log. You can leave this as the default AMQERR01.LOG to download the most recent error log.

You can view an entire list of the error logs on the appliance by opening an ssh session and typing:
# config
# dir mqerr:/qmgrs/<QMGR NAME>   

The error log file will be downloaded into the current working directory, and you will be prompted for the password to the current machine.

3. backup.exp

An example script to backup configuration data from MQ appliance.
## The files will be downloaded to the machine where script is        ##
## executed into a new folder in current working directory named:     ##
##      'applianceBackup<timestamp>'                                  ##
##                                                                    ##

##                                                                    ##
########################################################################