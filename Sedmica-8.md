U danima nakon odbrane, pokušana je ispravka zamerki iskazanih na odbrani. Izmene su sledeće:
* poboljšano stanje kada je u pitanju efikasnost i čitljivost koda [profesor]:
  * voidovan argument (C stil) sada je anoniman (C++ stil),
  * neefikasna kombinacija foreacha i binda zamenjena kolekcijskom petljom,
  * konstruktori sada alociraju vektore samo jednom umesto više puta,
  * unikat je sada siguran za niti, koristi statički pokazivač u dohvataču,
  * previše generička imena alijasa zamenjena sugestivnim,
  * imenom parametra naglašeno da je ugao u stepenima [Nemanja],
  * razdvojeno zaglavlje od 600 linija na nekoliko manjih [svi],
* obogaćen skup podržanih događaja miša [Nemanja]:
  * praćenje položaja miša kako bi se znale koordinate,
  * pomeranje pogleda na scenu prevlačenjem miša,
  * uveličavanje i umanjivanje vrtenjem točka miša,
* ostala poboljšanja na grafičkom korisničkom interfejsu:
  * sada se primenjuju sve odabrane transformacije istovremeno [Nikola],
  * implementirani serijalizacija i deserijalizacija scene [Nemanja].

Vizuelno stanje programa suštinski je nepromenjeno u odnosu na ono iz prethodnog izveštaja.
