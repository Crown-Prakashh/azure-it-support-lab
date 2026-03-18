Azure IT Support Lab – Notes

1.	Project Overview
This project demonstrates how to deploy and manage a secure virtual machine in Microsoft Azure using networking and access control mechanisms.
The main objectives are:
Deploy a Windows virtual machine
Configure network access using a Network Security Group (NSG)
Restrict access using Azure IAM roles
Validate both successful and failed access scenarios

2.	Architecture Summary
The deployed environment includes:
Virtual Machine (Windows Server)
Virtual Network (VNet)
Subnet
Network Interface (NIC)
Public IP Address
Network Security Group (NSG)
The VM is connected to the VNet through a NIC.
The NSG is associated with the network to control inbound and outbound traffic.
The public IP allows external access to the VM.

3. Network Security Configuration (NSG)
An inbound rule was created to allow Remote Desktop Protocol (RDP) access.
Rule configuration:
Port: 3389
Protocol: TCP
Source: Specific public IP address
Action: Allow
Priority: 100

This ensures only a trusted IP can access the VM.
All other inbound traffic is denied by default.
To test security:
The rule was later modified to Deny
RDP connection attempts failed with error code 0x204
This confirms that NSG rules effectively control network access.

4. Identity and Access Management (IAM)
A user named lab.user was assigned the Reader role on the resource group.
Reader role permissions:
Can view resources
Cannot create, modify, or delete resources
When the user attempted to create a resource group, the operation failed due to insufficient permissions.
This demonstrates RoleBased Access Control (RBAC) and the principle of least privilege.

5. Virtual Machine Access (RDP)

The VM was accessed using Remote Desktop Protocol (RDP) via its public IP address.

Successful connection confirms:
VM is running
Network configuration is correct
NSG rule allows access
When the NSG rule was changed to Deny:
Connection failed
Confirms security enforcement at the network level

6. Key Observations
NSG controls network level access to resources
IAM controls what users are allowed to do
Both must be configured correctly for secure systems
Restricting source IP significantly improves security
Least privilege prevents unauthorized changes
Blocking RDP immediately prevents external access

7. Conclusion
This project demonstrates how Azure networking and identity access management work together to secure cloud infrastructure.
NSG provides traffic control, while IAM enforces user permissions.
Proper configuration of both ensures a secure and controlled environment for cloudbased systems.
