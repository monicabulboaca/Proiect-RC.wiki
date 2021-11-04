# 2.3 Multicast DNS (mDNS)

Multicast DNS face parte din setul de tehnologii Zero-configuration networking (zeroconf) concepute pentru a permite dispozitivelor să funcționeze în rețele fără configurare manuală.

mDNS oferă abilitatea de a efectua operații DNS într-un domeniu local în absența oricărui alt DNS unicast convențional. Protocolul mDNS utilizează pachete IP multicast UDP(User Datagram Protocol) și este implementat de Apple Bonjour și open source Avahi software packages, fiind inclus în mai toate distribuțiile Linux. 

Beneficiile primare ale utilizarii mDNS sunt:
*        nu necesita administrare sau configurare ; 	
*        functioneaza atunci cand nu exista infrastructura;
*        functioneaza in timpul defectiunilor de infrastructura.
