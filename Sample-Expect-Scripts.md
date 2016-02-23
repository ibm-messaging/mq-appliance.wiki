# Sample Expect Scripts
In this project you will find a number of 'expect' scripts, which assist MQ Appliance users with automating basic administration tasks. The scripts can be found in the **mq-appliance/config/samples/** directory.

Please remember that these scripts are intended to provide education and examples of automating such tasks - feel free to take them and modify for your environment, extend as appropriate, or create your own for other similar tasks.  Pull requests for modifications or samples which may be useful to the wider community are welcome.  All are shared under the Eclipse Public license.

Expect is an extension of the scripting language Tcl and is intended to be used for automation of tasks. More information can be found here:  
[Expect Homepage](http://expect.sourceforge.net/)

Overview of scripts currently available and how to use them:

## 1. updatefirmware.exp

_run using: expect updatefirmware.exp -appliance_password appliance-password_

**What it does:** A script to upgrade the firmware of an MQ Appliance to the
required level. 

**What arguments it takes:** The script takes 1 argument: -appliance_password appliance-password

**More information:** You must change the variables: applianceIP, applianceLogin and firmwareSourceLocation to suit your appliance. applianceLogin is the username for your appliance and the firmwareSourceLocation is the remote location of your *.scrypt3 upgrade file.

You will be prompted for the password to the remote location of your *.scrypt3 file.

## 2. qm_log.exp

_run using: expect qm_log.exp -appliance_password appliance-password_

**What it does:** A script to download a specific queue manager error log file from
an MQ appliance to the local machine.

**What arguments it takes:** The script takes 1 argument: -appliance_password appliance-password

**More information:** You must change the variables: applianceIP, applianceLogin, qmName and qmLogFileName to suit your appliance. applianceLogin is the username for your appliance, qmName is the name of the Queue Manager that you wish to download an error log file from and the qmLogFileName is the name of the error log. You can leave this as the default AMQERR01.LOG to download the most recent error log.

You can view an entire list of the error logs on the appliance by opening an ssh session and typing:
config
dir mqerr:/qmgrs/<QMGR NAME>   

The error log file will be downloaded into the current working directory, and you will be prompted for the password to the current machine.

## 3. backup.exp

_run using: expect qm_log.exp -appliance_password appliance-password_

**What it does:** An example script to backup configuration data from MQ appliance.

**What arguments it takes:** The script takes 1 argument: -appliance_password-appliance password

**More information:**  
_List of files backed up:_
*               System config: autoconfig.cfg
*               Users: user_backup  
*               _Per Queue Manager:_ QM INI file: QM_NAME.ini
*               _Per Queue Manager:_ QM Config file: QM_NAME.cfg
*               _Per Queue Manager:_ QM Key Repos and Password: QM_NAME_keyrepos.tar.gz & <QM_NAME>keybackup_password.txt 

The files will be downloaded to the machine where script is executed into a new folder in current working directory named: 'applianceBackup<timestamp>'. Information about how to restore an appliance from these files can be found in the MQ Appliance infocenter.

## 4. createmqm.exp

_run using: expect createmqm.exp appliance-ip userid password qmgrname_

**What it does:** An example script to create a queue manager on the specified appliance with the specified name

**What arguments it takes:** The script takes 4 arguments in this order:  
1. appliance IP address  
2. appliance user name  
3. appliance password  
4. desired queue manager name  
  
**More information:**  The queue manager will be created with the default filesystem size. 

