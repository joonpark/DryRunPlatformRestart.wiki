Welcome to the DryRunPlatformRestart wiki!

Completed 3/20/2017;

Prerequisites: Access to the #platform-team slack

1. Send notification to the #platform-team slack channel that you will be performing a Platform restart in LB2. (note that this is a private channel; engage ChrisB if you don't have access)  

2. Upon confirmation from members of the Platform Team, proceed with the restart.  

3. Connected to WA1 MFA

4. Connectivity to LB2 can be established by connecting to the LB2T3NCCNOC02 from WA1 NOC server. However, this is not necessary to perform the platform restart in LB2.

5. There isn't a separate instance for LB2 (unless named differently) for haproxy, elasticsearch, couchbase, rabbitmq, kibana. As a result, I am not seeing the pre-checks for lb2, but I have full access to other DC's precheck items.

6. To run the Restart Platform Octopus: 
   a. Select the latest release of the target DC
   b. Click on Deploy to.. option on the upper right hand corner. 
   c. Select the DC and click "deploy now" 
  
note: Adv options shows the ability to select/deselect certain processes  from the operation, however per consult with Platform, it is not recommended. 