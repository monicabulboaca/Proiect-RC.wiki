# Context

## Cerință	

Sa se implementeze o aplicație de tip Zero-config bazată pe mDNS și DNS-SD. 

### Constrângeri:

Aplicația va include două moduri de lucru: resolver și responder  
Mod responder:

* 	Prin intermediul interfeței se va putea configura numele echipamentului (folosind domeniul .local) 
* 	Prin intermediul interfeței vor putea fi adăugate/șterse diferite servicii oferite (intrari de tip SRV) 

Mod resolver:

* 	Va putea determina adresa IP a unui echipament pe baza numelui din domeniul .local 
* 	Va putea determina toate serviciile disponibile pe un echipament
* 	Va putea determina toate echipamentele din rețeaua locală care oferă un anumit serviciu





