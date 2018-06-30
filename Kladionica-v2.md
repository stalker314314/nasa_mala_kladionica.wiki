Prvo treba izbaciti /results i grupe i sve sto je tu. Izbaciti i ekipe (možda to postani friendovi).

# poolovi

Poolovi su definisani sa:
* brojem kola (definiše se unapred)
* sistemski ili korisnički
* u pare ili besplatno (i koliko para)
* imenom
* maksimalnim brojem učesnika

Posle, on top of that, treba videti ostale feature, kao što je automatski poolovi, shuffle-ovanje ljudi u poolu, kao i "lige".

Sadašnja kola treba da su refaktorisana da imaju pool.

## Predefinisane lige

Nad poolovima treba da postoji još jedan sloj, a to je da spaja poolove i lige, tako da svake nedelje se dodaje novo kolo u predefinisani pool, a da se svakog meseca dodaje novi pool za datu ligu. Ovaj sloj treba da ima i igru na koju se klade ljudi, ako je samo jedna igra u pitanju.

## Lige

Ideja liga je da postoji par poolova i da pobednici jednog poola prelaze u veći rang (pool), a ovi na dnu da ispadaju u niži rang. Verovatno bi ovo bilo besplatno, a nagrada ne znam šta je - bedž neki, možda igranje u pare



# ingestion rezultata

Rezultati se povlače iz nekog online servisa koji se odabere.
Neka kombinacija celery-ja i rabbitmq-a, kontam, ali ne mora.
Kada se rezultat unese, nalaze se svi poolovi u kojima je ta utakmica
i preračunavaju se poeni. Ne bi bilo loše napraviti signal na update meča.

Treba još jedan signal na insert meča, a to je da se doda u predefinisani pool ili
da se napravi novi pool.

Ingestion verovatno treba sa vraća ligu, meč (ne znam da li držati timove u bazi ili ih ostaviti kao strigove), sve igre i podigre i kvote.
