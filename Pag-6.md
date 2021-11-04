# 2.4.3 Inregistrarea unui serviciu

Înregistrarea unui serviciu este un proces în doi pași. În primul rând, o instanță de Poco::DNSSD::Service trebuie creată și inițializată corespunzător. Trebuie specificate cel puțin următoarele informații:
 
* tipul serviciului (de exemplu, „_http._tcp”)
* numărul portului serviciului.


Pot fi specificate si alte informatii, cum ar fi:


* numele serviciului, care este implicit numele mașinii gazdelor locale
* interfața de rețea (prin indexul său de interfață), pe care va fi anunțat serviciul. Anunțarea serviciului pe toate interfețele este implicit (indicele interfeței este zero).
* domeniul pe care va fi anunțat serviciul.
*  numele de domeniu al gazdei care furnizează serviciul.
