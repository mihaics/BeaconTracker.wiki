Welcome to the BeaconTracker wiki!


Aplicația este un demo cu scopul de a determina dacă detecția obiectelor pierdute cu ajutorul unui beacon BTLE atașat este fiabilă în practică. 

Referințe:

https://www.csie.ntu.edu.tw/~yysu/BikeTrack_phonesense11.pdf
https://google.github.io/physical-web/

https://developers.google.com/beacons/

https://en.wikipedia.org/wiki/Eddystone_(Google)

Despre idee am discutat prima dată aici:

https://www.facebook.com/groups/bicicletefuratestolenbike/permalink/873886209428183/


Arhitectura:


Aplicația citește periodic (folosind un service intent) beaconurile disponibile la un moment dat, atașează înformația de localizare și trimite datele pe protocolul mqtt la un server pe un topic specific.

