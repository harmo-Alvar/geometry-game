# CI kontrollimine

| Katse | Oodatav tulemus | Tegelik tulemus | Selgitus |
|-------|-----------------|-----------------|----------|
| Korrektne programm |Läbib (roheline) |Läbis |	Koodis vigu pole ja programm töötab. |
| Süntaksiviga | Ebaõnnestub (punane)| Ebaõnnestus| 	Kood on valesti kirjutatud (nt puudub sulg) ja ei käivitu.|
| Käitusaegne viga | Ebaõnnestub (punane)| Ebaõnnestus| Programm jookseb töötamise ajal kokku (nt nulliga jagamine).|
| Loogikaviga | Peaks ebaõnnestuma| Läbis| Programm töötab, aga arvutab vale vastuse (nt liidab lahutamise asemel).|

## Järeldused

1. Milliseid vigu suudab meie CI tuvastada?
CI tuvastab süntaksivigu (kood ei lähe käima) ja käitusaegseid vigu (programm jookseb kokku).
2. Milliseid vigu meie CI veel ei tuvasta?
CI ei tuvasta loogikavigu, sest programm töötab tehniliselt ilusti, kuigi annab vale tulemuse.
3. Miks on vaja üksusteste?
1. Üksusteste on vaja selleks, et kontrollida, kas programm arvutab õigeid vastuseid, ning et uus kood ei lõhuks vana koodi ära.