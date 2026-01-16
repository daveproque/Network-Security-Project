<h1>Network Security Project</h1>

<h2>Description</h2>
Implemented extended ACLs to secure VLAN traffic, preventing unauthorized access between guest and internal networks.
<br />


<h2>Languages and Utilities Used</h2>

- <b>Cisco Packet Tracer</b> 
  

<h2>Environments Used </h2>

- <b>Windows 11</b> 

<h2>Program walk-through:</h2>

<p align="center">
Create Extended ACL rules to deny access from VLan30 to Vlan 10 also from vlan 30 to Vlan 20 and a ACL to allow all other traffic<br/>
<img src="https://i.imgur.com/wZpnYlv.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Apply ACL to Guest Vlan (I made a typing mistake and typed the wrong IP address I had to delete ACL and start over. if you look closer you can see the mistake) <br/>
<img src="https://i.imgur.com/6yr9pCI.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Test Security by pinging Vlan 10 & 20 from Guess Vlan 30 <br/>
<img src="https://i.imgur.com/lwdyrl3.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Show list of ACLs   <br/>
<img src="https://i.imgur.com/ClndcgZ.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
