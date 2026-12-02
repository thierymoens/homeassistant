# Home Assistant configuratie

Repository voor mijn Home Assistant-configuratie, te beginnen met de Node-RED EMS-flow (Thiery EMS v7.5).

## Thiery EMS v7.5 - prijsbewust doelladen

`thiery-ems-v7.5-flows.json` bevat de volledige Nord Pool EMS-flow. Basis is v7.4 (standbyKw-fix, prijs-cache, schrijf-reductie); nieuw in v7.5 is het prijsbewuste doelladen:

- **Prijsplafond**: laden gebeurt enkel als de actuele afnameprijs lager is dan wat één batterij-kWh 's avonds uitspaart: p75 van de Nord Pool-avondprijzen (17:00-23:00) × 92% rendement, minus 1 ct marge. Zonder bekende avondprijzen geldt een absoluut plafond van 25 ct/kWh.
- **Geen noodladen meer in dure uren**: `DOELLADEN 17U` (noodladen tegen 17:00) respecteert hetzelfde plafond. Is de hele namiddag duurder dan de avond, dan wordt de lading uitgesteld (status `WACHT OP GOEDKOOPUREN`) in plaats van duur bijgekocht.
- **Vooruithalen**: zakt de prijs onder de goedkoopste avondprijs, dan wordt boven het dagdoel geladen tot 100% (`VOORUITHALEN DAGPRIJS`). 100% om 15:00 en afgezakt naar 90% om 17:00 is prima.
- **Dynamisch PV-krediet**: resterende Forecast.Solar-productie minus het verwachte basisverbruik tot 17:00 verlaagt de nog benodigde grid-lading; valt het saldo negatief uit, dan stijgt de behoefte net.
- **Instelbaar basisverbruik**: het verwachte basisverbruik wordt gelezen uit `input_number.ems_base_load_kw` (in kW, bv. 0,7). Ontbreekt de helper of staat hij op `unknown`, dan valt de motor terug op 0,7 kW. Maak de helper aan als number met min 0, max 5 en stap 0,05.

Import: zelfde node-ID's als v7.4 — in Node-RED importeren en de bestaande tab vervangen.
