<p class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
line-height:normal;mso-outline-level:1'><b><span style='font-size:24.0pt;
font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
mso-font-kerning:18.0pt;mso-ligatures:none'>Lab 4-1: Small Enterprise Class Lab
(NET-330)<o:p></o:p></span></b></p>

<p class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
line-height:normal;mso-outline-level:2'><b><span style='font-size:18.0pt;
font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
mso-font-kerning:0pt;mso-ligatures:none'>Goal<o:p></o:p></span></b></p>

<p class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
line-height:normal'><span style='font-family:"Times New Roman",serif;
mso-fareast-font-family:"Times New Roman";mso-font-kerning:0pt;mso-ligatures:
none'>Build three hospital networks (West, Central, East) in Packet Tracer
using 3560 multilayer switches (MLS) and 2960 edge switches. Deliverable: the <b>West
Clinic PC</b> can ping the <b>East Admin PC</b>.<o:p></o:p></span></p>

<p class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
line-height:normal;mso-outline-level:2'><b><span style='font-size:18.0pt;
font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
mso-font-kerning:0pt;mso-ligatures:none'>Topology<o:p></o:p></span></b></p>

<p class=MsoNormal style='margin-bottom:0in;line-height:normal;tab-stops:45.8pt 91.6pt 137.4pt 183.2pt 229.0pt 274.8pt 320.6pt 366.4pt 412.2pt 458.0pt 503.8pt 549.6pt 595.4pt 641.2pt 687.0pt 732.8pt'><span
style='font-size:10.0pt;font-family:"Courier New";mso-fareast-font-family:"Times New Roman";
mso-font-kerning:0pt;mso-ligatures:none'><span style='mso-spacerun:yes'>    
</span>West-MLS ──────── Central-MLS ──────── East-MLS<span
style='mso-spacerun:yes'>      </span>(Backbone VLAN 50)<o:p></o:p></span></p>

<p class=MsoNormal style='margin-bottom:0in;line-height:normal;tab-stops:45.8pt 91.6pt 137.4pt 183.2pt 229.0pt 274.8pt 320.6pt 366.4pt 412.2pt 458.0pt 503.8pt 549.6pt 595.4pt 641.2pt 687.0pt 732.8pt'><span
style='font-size:10.0pt;font-family:"Courier New";mso-fareast-font-family:"Times New Roman";
mso-font-kerning:0pt;mso-ligatures:none'><span style='mso-spacerun:yes'>    
</span>/<span style='mso-spacerun:yes'>      </span>\<span
style='mso-spacerun:yes'>           </span>/<span
style='mso-spacerun:yes'>       </span>\<span
style='mso-spacerun:yes'>           </span>/<span
style='mso-spacerun:yes'>      </span>\<o:p></o:p></span></p>

<p class=MsoNormal style='margin-bottom:0in;line-height:normal;tab-stops:45.8pt 91.6pt 137.4pt 183.2pt 229.0pt 274.8pt 320.6pt 366.4pt 412.2pt 458.0pt 503.8pt 549.6pt 595.4pt 641.2pt 687.0pt 732.8pt'><span
style='font-size:10.0pt;font-family:"Courier New";mso-fareast-font-family:"Times New Roman";
mso-font-kerning:0pt;mso-ligatures:none'><span
style='mso-spacerun:yes'> </span>North-W<span style='mso-spacerun:yes'>  
</span>South-W<span style='mso-spacerun:yes'>  </span>North-C<span
style='mso-spacerun:yes'>   </span>South-C<span style='mso-spacerun:yes'>  
</span>North-E<span style='mso-spacerun:yes'>   </span>South-E<span
style='mso-spacerun:yes'>  </span>(2960 edge switches)<o:p></o:p></span></p>

<p class=MsoNormal style='margin-bottom:0in;line-height:normal;tab-stops:45.8pt 91.6pt 137.4pt 183.2pt 229.0pt 274.8pt 320.6pt 366.4pt 412.2pt 458.0pt 503.8pt 549.6pt 595.4pt 641.2pt 687.0pt 732.8pt'><span
style='font-size:10.0pt;font-family:"Courier New";mso-fareast-font-family:"Times New Roman";
mso-font-kerning:0pt;mso-ligatures:none'><span style='mso-spacerun:yes'>   
</span>|<span style='mso-spacerun:yes'>         </span>|<span
style='mso-spacerun:yes'>        </span>|<span
style='mso-spacerun:yes'>         </span>|<span
style='mso-spacerun:yes'>         </span>|<span style='mso-spacerun:yes'>  
</span><span style='mso-spacerun:yes'>      </span>|<o:p></o:p></span></p>

<p class=MsoNormal style='margin-bottom:0in;line-height:normal;tab-stops:45.8pt 91.6pt 137.4pt 183.2pt 229.0pt 274.8pt 320.6pt 366.4pt 412.2pt 458.0pt 503.8pt 549.6pt 595.4pt 641.2pt 687.0pt 732.8pt'><span
style='font-size:10.0pt;font-family:"Courier New";mso-fareast-font-family:"Times New Roman";
mso-font-kerning:0pt;mso-ligatures:none'><span
style='mso-spacerun:yes'> </span>W-Clinic<span style='mso-spacerun:yes'> 
</span>W-Admin<span style='mso-spacerun:yes'>  </span>C-Clinic<span
style='mso-spacerun:yes'>  </span>C-Admin<span style='mso-spacerun:yes'> 
</span>E-Clinic<span style='mso-spacerun:yes'>  </span>E-Admin<span
style='mso-spacerun:yes'>   </span>(PCs)<o:p></o:p></span></p>

<p class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
line-height:normal;mso-outline-level:2'><b><span style='font-size:18.0pt;
font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
mso-font-kerning:0pt;mso-ligatures:none'>VLAN Assignments<o:p></o:p></span></b></p>


VLAN Name | VLAN # | Network | Default Gateway
-- | -- | -- | --
West Clinic | 100 | 192.168.10.0/24 | 192.168.10.1
West Admin | 110 | 192.168.11.0/24 | 192.168.11.1
Central Clinic | 200 | 192.168.20.0/24 | 192.168.20.1
Central Admin | 210 | 192.168.21.0/24 | 192.168.21.1
East Clinic | 300 | 192.168.30.0/24 | 192.168.30.1
East Admin | 310 | 192.168.31.0/24 | 192.168.31.1
Backbone | 50 | 192.168.50.0/24 | West .1 / Central .2 / East .3



<p class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
line-height:normal;mso-outline-level:2'><b><span style='font-size:18.0pt;
font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
mso-font-kerning:0pt;mso-ligatures:none'>Troubleshooting Notes<o:p></o:p></span></b></p>

<ul type=disc>
 <li class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
     line-height:normal;mso-list:l0 level1 lfo2;tab-stops:list .5in'><b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>VLAN names can't have spaces.</span></b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> </span><span style='font-size:
     10.0pt;font-family:"Courier New";mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>name West Clinic</span><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> failed; used </span><span
     style='font-size:10.0pt;font-family:"Courier New";mso-fareast-font-family:
     "Times New Roman";mso-font-kerning:0pt;mso-ligatures:none'>West-Clinic</span><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> instead.<o:p></o:p></span></li>
 <li class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
     line-height:normal;mso-list:l0 level1 lfo2;tab-stops:list .5in'><b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>Can't assign a network address to
     an interface.</span></b><span style='font-family:"Times New Roman",serif;
     mso-fareast-font-family:"Times New Roman";mso-font-kerning:0pt;mso-ligatures:
     none'> </span><span style='font-size:10.0pt;font-family:"Courier New";
     mso-fareast-font-family:"Times New Roman";mso-font-kerning:0pt;mso-ligatures:
     none'>192.168.10.0</span><span style='font-family:"Times New Roman",serif;
     mso-fareast-font-family:"Times New Roman";mso-font-kerning:0pt;mso-ligatures:
     none'> gave &quot;Bad mask&quot;; the gateway needs a host address like </span><span
     style='font-size:10.0pt;font-family:"Courier New";mso-fareast-font-family:
     "Times New Roman";mso-font-kerning:0pt;mso-ligatures:none'>192.168.10.1</span><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>.<o:p></o:p></span></li>
 <li class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
     line-height:normal;mso-list:l0 level1 lfo2;tab-stops:list .5in'><b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>Slash notation isn't accepted.</span></b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> </span><span style='font-size:
     10.0pt;font-family:"Courier New";mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>ip address 192.168.10.0/24</span><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> failed; the full mask </span><span
     style='font-size:10.0pt;font-family:"Courier New";mso-fareast-font-family:
     "Times New Roman";mso-font-kerning:0pt;mso-ligatures:none'>255.255.255.0</span><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> is required.<o:p></o:p></span></li>
 <li class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
     line-height:normal;mso-list:l0 level1 lfo2;tab-stops:list .5in'><b><span
     style='font-size:10.0pt;font-family:"Courier New";mso-fareast-font-family:
     "Times New Roman";mso-font-kerning:0pt;mso-ligatures:none'>no shutdown</span></b><b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> doesn't work in VLAN config
     mode.</span></b><span style='font-family:"Times New Roman",serif;
     mso-fareast-font-family:"Times New Roman";mso-font-kerning:0pt;mso-ligatures:
     none'> VLANs are active once created; </span><span style='font-size:10.0pt;
     font-family:"Courier New";mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>no shutdown</span><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> is only for interfaces.<o:p></o:p></span></li>
 <li class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
     line-height:normal;mso-list:l0 level1 lfo2;tab-stops:list .5in'><b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>Exporting a config copies MAC
     addresses.</span></b><span style='font-family:"Times New Roman",serif;
     mso-fareast-font-family:"Times New Roman";mso-font-kerning:0pt;mso-ligatures:
     none'> Loading one MLS's exported config onto another copied its SVI MAC
     addresses and IPs, which would cause conflicts. Rebuilt the second switch
     from commands instead.<o:p></o:p></span></li>
 <li class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
     line-height:normal;mso-list:l0 level1 lfo2;tab-stops:list .5in'><b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>Duplicate gateways across MLSs.</span></b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> All three MLSs originally had
     SVIs for every VLAN. Fixed so each MLS is only the </span><span
     style='font-size:10.0pt;font-family:"Courier New";mso-fareast-font-family:
     "Times New Roman";mso-font-kerning:0pt;mso-ligatures:none'>.1</span><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> gateway for its own hospital's
     VLANs.<o:p></o:p></span></li>
 <li class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
     line-height:normal;mso-list:l0 level1 lfo2;tab-stops:list .5in'><b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>No path between hospitals.</span></b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> The lab doesn't define a link
     between the MLSs, so the West → East ping had no route. Used the Backbone
     VLAN 50 (192.168.50.0/24) to connect the MLSs and added static routes.<o:p></o:p></span></li>
 <li class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
     line-height:normal;mso-list:l0 level1 lfo2;tab-stops:list .5in'><b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>Ports showing &quot;Down.&quot;</span></b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> Normal until a device is cabled
     to the port.<o:p></o:p></span></li>
 <li class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
     line-height:normal;mso-list:l0 level1 lfo2;tab-stops:list .5in'><b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>Vlan1 shut down on edge switches.</span></b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> Normal; edge switches don't need
     an IP.<o:p></o:p></span></li>
 <li class=MsoNormal style='mso-margin-top-alt:auto;mso-margin-bottom-alt:auto;
     line-height:normal;mso-list:l0 level1 lfo2;tab-stops:list .5in'><b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>Trunk ports don't appear in </span></b><b><span
     style='font-size:10.0pt;font-family:"Courier New";mso-fareast-font-family:
     "Times New Roman";mso-font-kerning:0pt;mso-ligatures:none'>show vlan brief</span></b><b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'>.</span></b><span
     style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman";
     mso-font-kerning:0pt;mso-ligatures:none'> Expected, since that command
     only lists access ports.<o:p></o:p></span></li>
</ul>