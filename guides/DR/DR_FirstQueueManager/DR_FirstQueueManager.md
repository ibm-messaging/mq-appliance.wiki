This guide will show you how to create a queue manager on the MQ Appliance and then configure it for Disaster Recovery involving a second appliance.

If you see something like

[[images/Figure1.png]]

when you are logged in to the Azure Portal, you need to switch to the new portal:

[[images/Figure2.png]]

# Create a new virtual machine including MQ

Once in the new portal, click [[images/Figure3.png]] then [[images/Figure4.png]]

Go to the full Azure Marketplace by clicking [[images/Figure5.png]]

The easiest way to find the IBM MQ image is to search for IBM which will return the images for the three IBM products:
[[images/Figure6.png]]

Select IBM MQ V8.0.0.1 then click [[images/Figure7.png]]

Enter a hostname and a user name and password. I used:
[[images/Figure8.png]]

It is not necessary to change any of the other values.

Click [[images/Figure9.png]] then [[images/Figure10.png]]

You will see [[images/Figure11.png]]

Once the virtual machine has been created you will see something like:
[[images/Figure12.png]]

# Connect to the new virtual machine

To connect to the virtual machine, click [[images/Figure13.png]]

When prompted, click to open the .rdp file

Click Connect

Log in with the user name and password you specified when you created the virtual machine

Click Yes to connect to the virtual machine

After a while you will be connected to the virtual machine and you should see the Server Manager Dashboard
# Validating the MQ installation
Start a PowerShell window

Create a queue manager and start it with the following commands:
````
crtmqm QM1
strmqm QM1
````

Start the MQ Explorer with the MQExplorer command and then start two instances of the Postcard application:
[[images/Figure14.png]]
and send messages between the two postcard users:
[[images/Figure15.png]]
# Shutting Down
When you are finished, close the Remote Desktop window and then Shutdown the virtual machine so you are not charged for it.
