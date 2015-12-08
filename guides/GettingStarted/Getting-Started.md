This guide will show you how to set up an IBM MQ Appliance.

Assuming you will be using the level of firmware installed on the appliance
during the manufacturing process, the configuration of an appliance is
split into three phases:

1. Startup Wizard
2. Accept license
3. Final configuration

# Startup Wizard

The startup wizard can only be accessed from the appliance console. There are a
number of ways you can access the console:

1. you can plug in a computer to the physical console port on the appliance
2. you can use a KVM switch if you have one in the rack where the appliance
is installed
3. if you have the appropriate software you can access the KVM switch over a LAN

The main things you have to do in the startup wizard are:

1. answer a question about whether the appliance is licensed for enterprise
use, if it is licensed as an M2000A appliance which uses all of the CPU capacity,
or if it is licensed as an M2000B appliance which uses a subset of the CPU
capacity
2. choose a new password for the admin user
3. run the Install Wizard and set up at least one network interface for the
Web UI; I suggest one of the management ports, either mgt0 or mgt1
4. enter a unique system identifier for the appliance; this is not strictly
necessary for a standalone appliance but it is required to use DR or HA on the
appliance so it is good practice to define a unique identifier for each
appliance
5. configure remote management access for at least the Web UI as that is
necessary to accept the license for the appliance

I usually configure the HA or DR interface(s) in the wizard but if you do not
yet have that information then they can be defined later, either in the CLI
or in the Web UI.

I recommend that you do not use DHCP on any of the appliance interfaces.

I recommend that you use unique subnets for the DR or HA interface(s) but
you may not have a choice depending on how the interfaces are cabled.

I recommend that you define a DNS server as this can speed up some operations.

# Accept license

You must use the Web UI to accept the license. The URL to use is output
at the end of the Startup Wizard.

# Final configuration

If you have configured all the network interfaces during the startup
wizard then the final configuration consists of setting the timezone (if
necessary) and configuring an NTP server, which I strongly suggest you do if
you are going to connect two appliances together for DR or HA.

You should then reboot the appliance otherwise you will see a message when
you go into the MQ CLI telling you that the timezone change will not fully
take effect until the appliance is rebooted.
