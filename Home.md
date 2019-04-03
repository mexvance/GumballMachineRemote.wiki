Welcome to the GumballMachineRemote wiki!

To run this code,
Pull down to your device,
Go to src folder in terminal,
compile GumballMachineTestDrive
and GumballMonitorTestDrive with javac
rmic GumballMachine
open another terminal go to src and run 
rmiregistry
Run GumballMachineTestDrive in a different terminal = java GumballMachineTestDrive localhost 200
then run 
java GumballMonitorTestDrive localhost
This will return your rmi item and tell you what is going on on the gumballmachine