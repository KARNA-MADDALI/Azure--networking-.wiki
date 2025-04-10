✅ Task: Secure Communication Between Two VMs Using NSG and ASG
🎯 Goal:
Create two virtual machines in the same VNet.

Use ASG to group the VMs.

Use NSG with ASG to allow only specific traffic (e.g., HTTP) between them.

🛠️ Steps:
1. Create a Virtual Network and Subnet
Name: myVNet

Address Space: 10.0.0.0/16

Subnet: mySubnet with 10.0.1.0/24

2. Create Two Application Security Groups
ASG 1: webAsg

ASG 2: appAsg

3. Create Two Virtual Machines
VM1:

Name: webVM

In Subnet: mySubnet

Add to ASG: webAsg

VM2:

Name: appVM

In Subnet: mySubnet

Add to ASG: appAsg

4. Create a Network Security Group
Name: myNSG

Attach it to the subnet mySubnet

5. Add NSG Rule Using ASG
Priority: 100

Source: webAsg

Destination: appAsg

Port: 80

Protocol: TCP

Action: Allow

Name: Allow-HTTP-From-WebToApp

This rule allows HTTP traffic only from VMs in webAsg to VMs in appAsg.

6. Testing the Setup
SSH into webVM

Try to run:

bash
Copy code
curl http://<Private_IP_of_appVM>
You should get a response only if HTTP is allowed.

Try ping or other ports—it should be blocked.

