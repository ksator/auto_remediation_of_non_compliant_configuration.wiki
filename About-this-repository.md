This repository uses Junos devices, SaltStack, JSNAPy and Request Tracker.  
At each Junos commit, SaltStack is notified with a syslog message, and runs a JSNAPy test to audit the new Junos configuration.  
If the Junos configuration is not compliant with the JSNAPy rules, SaltStack updates the ticketing system (Request Tracker), fixes the issue and reports this activities on the ticketing system.  
The ticket id is indicated in the Junos commit message.  

