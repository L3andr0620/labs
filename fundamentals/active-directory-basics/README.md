# Active Directory Basics (TryHackMe)

Active Directory manages users, machines and policies in a Windows domain. Users can be people or services, and each one has the privileges of its role. Machines are also objects in AD, and their account names end with a dollar sign, like DC01$. Devices are usually split into Workstations, Servers and Domain Controllers.

OUs (Organizational Units) are containers used to classify users and machines and to apply policies to them. Security Groups are different: they grant permissions over resources. A user belongs to only one OU, but can be in many groups. I delegated control over an OU so a user could reset passwords, and used PowerShell (`Set-ADAccountPassword` and `Set-ADUser`) to reset a password and force a change at next logon.

For policies, I created a GPO and linked it to an OU. Security Filtering lets me apply it to specific users or computers, and by default it applies to Authenticated Users. GPOs are distributed through the SYSVOL share on the Domain Controller, and `gpupdate /force` syncs them immediately.

On authentication, Kerberos uses tickets: the client gets a TGT from the KDC and uses it to request a TGS for a specific service. NetNTLM uses a challenge and response, so the password is never sent over the network.

A tree is a group of domains that share the same namespace, and a forest is a union of trees with different namespaces. In a trust relationship, if Domain A trusts Domain B, users from B can access resources in A.

![OU structure in Active Directory Users and Computers](images/ou-structure.png)

![GPO linked to an OU in Group Policy Management](images/gpo-linked.png)

Room: https://tryhackme.com/room/winadbasics
