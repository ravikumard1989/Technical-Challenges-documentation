Azure to GCP traffic not working:


Currently we have connectivity between our multiple cloud Azure and GCP. We have connectivity via our Partner connect and we have Express route on Azure and Partner Interconnect on GCP side. Today devops team reported that they have created a new subnet on Azure infra for DB and from there they are unable to connect to GCP.

Troubleshooting steps :

1. Validated the routing for that vnet on both Azure and GCP side.
2. Make sure we have firewall policy in place to ensure traffic is allowed on both end.

All are in place correctly but still traffic is not working as expected.

To eliminate firewall policy issue we have enabled logging on the firewall policy and we could see that traffic is hitting that policy correctly and getting allowed.

From network team we did the test,

Souce - Azure
Destination -  GCP
Port - 443 & 80

When we do curl test on port 80 things shows as connected but where for 443 it stuck on the TLS.

Curl output for https traffic:

root@azure-test01 ~]# curl -v https://test.com
*   Trying xx.xx.xx.xx:443...
* Connected to test.com(xx.xx.xx.xx) port 443 (#0)
* ALPN, offering h2
* ALPN, offering http/1.1
*  CAfile: /etc/pki/tls/certs/ca-bundle.crt
* TLSv1.0 (OUT), TLS header, Certificate Status (22):
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* Operation timed out after 300527 milliseconds with 0 out of 0 bytes received
* Closing connection 0
curl: (28) Operation timed out after 300527 milliseconds with 0 out of 0 bytes received


Since this curl says as connected we have informed devops team that from Network prospective things are working as expected and this seems to be a Layer 7 issue.

To support them further we have asked team to capture on both Azure and GCP side and upon investigation we were able to figure out the issue,

Capture on GCP side :  Syn came from Azure -> GCP responded with Syn-ack and post that no response received so GCP is started doing TCP re-transmission.
Capture on Azure side:  San from Azure to GCP -> Syn-ack received from GCP -> Ack responded by Azure host -> No response packet from GCP after that  ->  PSH, ACK from Azure to GCP -> no response after that. Packets are getting re-transmitted.

We were confused with this  capture and traffic behaviour.

Solution:

Finally after so much discuss on whiteboard then we get to know the traffic flow completely for both forward and reverse from both GCP and Azure.

Since Azure is the initiator below the traffic flow,

Azure Spoke ==> Azure firewall ==> Azure HUB ==> Azure Express route gateway ==> Partner interconnection ==> Google interconnect ==> Google HUB ==> Google spoke host.

So forward path is working from only from return traffic is getting black hold some where on Azure and GCP fabric.                                                                                                                                                                                                                                                                                                                                                                                                                       

Sample traffic flow diagram:

￼
