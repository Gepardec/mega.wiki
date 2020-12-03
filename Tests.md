# Testsuites

## Zeiten
hin (1h)
hin(1h) --> NOK
xxxxx


hin(1h --> until midnight)
weiter(2h --> until 2am) --> ok
xxxxx


hin(1h --> until midnight)
hin(2h --> until 2am) --> nok
xxxxx


hin(1h A: Linz -> Wien)
arbeitszeit (AO: erste tätigkeitsstätte)
rück(1h A: Wien -> Linz) --> nok (ZEP: Die Reise endet 05.11.2020 07:30 Uhr, weil die nächste Buchung auf die erste Tätigkeitsstätte erfolgte, aber es fehlt eine Rückreise.)
xxxxx


hin(1h A: Linz -> Wien)
arbeitszeit (AO: inland)
rück(1h A: Wien -> Linz) --> ok
xxxxx


hin(1h A: Linz -> Wien)
arbeitszeit (AO: Portugal)
rück(1h A: Wien -> Linz) --> nok 
xxxxx


hin(1h A: Linz -> Wien)
arbeitszeit (AO: inland)
rück(1h Portugal: Wien -> Linz) --> nok  (Note: hinreise muss mit rückreise und den zugehörigen arbeitsort bei den arbeitszeiten übereinstimmen)


hin(1h A: Linz -> Wien)
arbeitszeit (AO: inland)
rück(1h A: Wien -> Linz)
arbeitszeit (AO: erste tätigkeitsstätte) --> ok
xxxxx


![](img/MEGA_Testszenarien.jpg)
