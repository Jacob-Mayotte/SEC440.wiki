1. Lack of MFA. For the majority of our systems there is no multi-factor authentication in place:

Solution: Implement MFA on the low hanging fruit / systems without MFA. This could look like google MFA, or the plethora of MFA solutions. 

2. Internal traffic is not encrypted or secured:

Solution: On the environment currently there is no encryption on traffic between services such as Mysql replication or PHP to MySql transfer. This leaves data that can be intercepted and viewed by malicious actors. Implementing changes to the config file and adding any packages/services/verification and key security could mitigate the amount of unencrypted traffic. 

3. Default ports used. Currently services in our network are using default ports to perform essential functions: 

Solution: This is definitely due to ease of configuration on these services. While it has been easy to configure things with defaults, this leaves a great starting point for threat actors. If they know we are using a specific services/tool they can leverage the default port. Changing these ports could prevent this, it may take more time, but it will secure the environment much more. 

Reflection: 

These last few weeks have been extremely informative in regard to redundancy and availability. I have heard these words often and have always been left to my imagination to try and connect the dots, but these labs are a great way to actually understand how this concept of avail/redundancy is possible and what is actually happening, "under the hood."  