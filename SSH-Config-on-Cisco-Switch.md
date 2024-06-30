<p>&nbsp;</p> <table> <tbody> <tr> <td width="252"> <p><strong><u>Required for SSH:</u></strong></p> <ol> <li>Change hostname to anything but the default.</li> <li>The device must have an IP address.</li> <li>Config a DNS domain name</li> <li>Generate RSA key pair</li> <li>Config an enable secret for &lsquo;enable mode&rsquo;.</li> <li>Config a Username/PW for SSH login</li> <li>Config the VTY lines</li> </ol> </td> <td width="468"><img src="https://github.com/Aaronus-Gracus/Computer-Networking-Configurations-and-Labs/blob/main/Cisco%20Network%20Configurations/images/SSH%20diagram.png" alt="" /></td> </tr> </tbody> </table>)


<table>
<tbody>
<tr>
<td width="461">
<p>Switch&gt;<strong>enable</strong></p>
</td>
<td width="259">
<p>Moves you into privileged mode.</p>
</td>
</tr>
<tr>
<td width="461">
<p>Switch#<strong>conf t</strong></p>
</td>
<td width="259">
<p>Moves you into global configuration mode on.</p>
</td>
</tr>
<tr>
<td width="461">
<p>Switch(config)#<strong>hostname SW2</strong></p>
</td>
<td width="259">
<p>Changes the hostname from Switch to SW2.</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config)#<strong>enable secret ccna</strong></p>
</td>
<td width="259">
<p>Configure an enable password in the most secure method supported with a password of&nbsp;<strong>ccna</strong></p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config)#<strong>username aaron secret ccna</strong></p>
</td>
<td width="259">
<p>Configure a user named&nbsp;<strong>aaron</strong>&nbsp;with a secret password of&nbsp;<strong>ccna</strong></p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config)#<strong>interface vlan 1</strong></p>
</td>
<td width="259">
<p>Create an SVI for remote access</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config-if)#<strong>ip address 192.168.2.253 255.255.255.0</strong></p>
</td>
<td width="259">
<p>Config an IP address and mask for SVI</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config-if)#<strong>no shut</strong></p>
</td>
<td width="259">
<p>Enable the SVI</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config-if)#<strong>exit</strong></p>
</td>
<td width="259">
<p>Exit to global config mode</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config)#<strong>ip default-gateway 192.168.2.254</strong></p>
</td>
<td width="259">
<p>Give the Switch a default gateway</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config)#<strong>line console 0</strong></p>
<p>SW2(config-line)#<strong>login local</strong></p>
</td>
<td width="259">
<p>Move into console line configuration mode and configure it to require login using the local user database.</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config-line)#<strong>exec-timeout 5</strong></p>
</td>
<td width="259">
<p>Config the console to disconnect if idle 5 min</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config)#<strong>ip domain-name aaronguild.net</strong></p>
</td>
<td width="259">
<p>Configure a domain-name of&nbsp;<strong>aaronguild.net</strong></p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config)#<strong>crypto key generate rsa</strong></p>
</td>
<td width="259">
<p>Generate an RSA key pair using a 2048 bit key.</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config)#<strong>ip ssh version 2</strong></p>
</td>
<td width="259">
<p>Enable SSH version 2</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config)#<strong>access-list 1 permit 192.168.1.1</strong></p>
</td>
<td width="259">
<p>Configure a standard ACL 1 permitting the management server IP address 192.168.1.1</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config-line)#<strong>line vty 0 15</strong></p>
<p>SW2(config-line)#<strong>login local </strong></p>
</td>
<td width="259">
<p>Move into terminal line configuration mode and also configure it to require a login using the local user database</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config-line)#<strong>exec-timeout 5</strong></p>
</td>
<td width="259">
<p>Config the VTY lines to disconnect if idle 5 min</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config-line)#<strong>transport input ssh</strong></p>
</td>
<td width="259">
<p>Configure the lines to only support SSH logins</p>
</td>
</tr>
<tr>
<td width="461">
<p>SW2(config-line)#<strong>access-class 1 in</strong></p>
</td>
<td width="259">
<p>Configure the lines to only allow access from the address specified in ACL 1.</p>
</td>
</tr>
</tbody>
</table>