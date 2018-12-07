Dagbók fyrir lokaverkefni

Dagur 1(22.11.2018):<br>
Kæra dagbók <br>
Í dag setti ég allar tölvur,switcha,routera og servera inn og bætti ports eftir þörf á routerana (PT-Empty) og tengdi allt saman

Dagur 2(26.11.2018):<br>
Kæra dagbók <br>
Í dag bjó ég til öll vlön á vörðuskóla switchunum (nema Varða-X.Hæð, það kemur seinna) og assignaði þeim á viðkomandi ports og configuraði trunking á milli switcha, einnig skipti ég út Varða-X.Hæð switchunum fyrir PT-Empty og setti inn Gigabit tengingu á þá til að hafa á milli switchana.

Dagur 3(29.11.2018)<br>
Kæra dagbók <br>
Í dag kláraði ég að búa til öll vlönin á management switchinum og viðeigandi vlön á Varða.x hæð switchunum, einnig configuraði ég inter vlan routing á Varða-Main switchinum (öll subinterface tilbúinn með encapsulation og ip address). Ég setti líka default gateway á alla switchana og ip á managament vlan á öllum switchunum. Einnig configuraði ég trunking á öllum switchum

Dagur 4(2.12.2018)<br>
Kæra dagbók <br>
Í dag configuraði ég öll vlön, á öllum switchum á háteigsvegi, switchport mode access og trunk á viðeigandi port, management vlan ip addressur á alla switchana og öll subinterfaces á háteigsvegi-edge og default gateway á alla switcha þar. Nema að það virkar ekki að pinga frá tölvum á switchum: Há-S1-Tölvu og Há-Skrifstofa og Bókasafn. Get ekki fundið út af hverju, búinn að reyna allt.

Dagur 5(3.12.2018)<br>
Kæra dagbók <br>
Í dag:<br>
laga vlan þannig hægt se að pinga a milli allstaðar a hateigsvegi, route var buið til á skolavörðu-edge, hateigsvegi main og hafnafirði-main (bara default route og eitt route sem fer inn á háteigsveg). Einnig setti ég ip tölur á interfaces á milli routera

Dagur 6(4.12.2018)<br>
Kæra dagbók <br>
Í dag kláraði ég öll vlön,trunking,access,allt sem tengist vlönum á hafnarfirði sem gerir öll vlön 100% kláruð í öllum byggingum. Ég gerði static routes í skólavarða edge fyrir öll networkin á háteigsvegi og hafnarfirði, einnig RIPv2 á Skólavarða-Edge, network, passive-interface, redistribute static og allan pakkann þar, RIPv2 á Skólavarða-Internal, redistribute static (það kemur static route seinna fyrir skólavarða-Servers og Skrifstofa), passive-interface, network og allan pakkann. Varða-main, passive-interface, öll networkin sem hann kann, no auto-summary og allt það (nenni ekki að skrifa inn öll commandin), dhcp virkar fyrir allar tölvur (thank god) og það virkar að pinga allt hvaðan sem er.

Dagur 7(6.12.2018)<br>
Kæra dagbók<br>
Í dag byrjaði ég á og kláraði allt sem tengist ssh með username "admin" og password "cisco",<br> crypto key % 1024, enable secret cisco, og slökkti á öllum ónotuðu portum á öllum switchum. Allar tölvur geta tengst með ssh hvaðan sem er í hvaða switch sem er (nema Skólavarða-Skrifstofa og Servers), ip address er 192.168.99.0/26, varða: .0-.63, háteigsvegur: .64-.127, hafnarfjörður: .128-.191

Dagur 8(7.12.2018)<br>
Kæra dagbók<br>
Í dag configuraði ég vlans á skólavörðu-servers og skrifstofu og allt sem tengist því, ssh og serverana sjálfa, bætti inn dns-server í öll dhcp-poolin, setti service password-encryption og enable secret cisco á alla switcha og routera. Allar tölvur geta pingað alla servera nema starfsmenn, einungis tölvur á starfsmanna vlani geta tengst honum. Einnig configuraði ég port security á switchum: S1-1 og S2-1<br><br>
Verkefni klárað samkvæmt verkefnalýsingu - 7.12.2018.