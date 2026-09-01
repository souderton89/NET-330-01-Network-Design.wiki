Tech Journal Entry for Lab 2-1 Subnet Design

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-46285d2e-7fff-db56-615e-c23ec31928b8"><br /><br /><div dir="ltr" style="margin-left:0pt;" align="left">
VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address
-- | -- | -- | -- | -- | --
1 | Management | 250 | 10.9.14.0 | 255.255.255.0 | 10.9.14.1
100 | FacStaff | 200 | 10.9.15.0 | 255.255.255.0 | 10.9.15.1
110 | Student | 450 | 10.9.12.0 | 255.255.254.0 | 10.9.12.1
130 | StuLab1 | 35 | 10.9.16.128 | 255.255.255.192 | 10.9.16.129
140 | StuLab2 | 65 | 10.9.16.0 | 255.255.255.128 | 10.9.16.1
200 | StuWireless | 1024 | 10.9.0.0 | 255.255.248.0 | 10.9.0.1
210 | FSWireless | 650 | 10.9.8.0 | 255.255.252.0 | 10.9.8.1

</div><br /></b><!--EndFragment-->
</body>
</html>