# Terugleververgoeding en stekkerbatterij-opbrengst per energieleverancier (NL + BE)

Open dataset van [Stekkergids](https://stekkergids.nl/): wat je in 2027 netto krijgt voor teruggeleverde stroom bij elke grote Nederlandse energieleverancier, en wat een stekkerbatterij daardoor per jaar oplevert. Plus de gemiddelde Vlaamse injectievergoeding over 2025.

**Stand:** 11 december 2026 (NL) · heel 2025 (BE)
**Licentie:** [CC BY 4.0](LICENSE). Vrij te gebruiken, ook commercieel, met naamsvermelding: *Bron: Stekkergids (stekkergids.nl)*, met link.

## Waarom deze data

Op 1 januari 2027 stopt de salderingsregeling. Vanaf dan bepaalt je energieleverancier hoeveel een kWh die je teruglevert nog waard is, en daarmee of een thuisbatterij zichzelf terugverdient. Hetzelfde apparaat levert per jaar tot € 53 meer of minder op, puur door het contract.

## Bestanden

| Bestand | Inhoud |
|---|---|
| [`nl_terugleververgoeding_per_leverancier.csv`](nl_terugleververgoeding_per_leverancier.csv) | 12 leveranciers: netto terugleververgoeding 2027 (ct/kWh), besparing per jaar en terugverdientijd voor Marstek Venus E 3.0 en Zendure SolarFlow 2400 AC+ |
| [`nl_terugleververgoeding_per_leverancier.json`](nl_terugleververgoeding_per_leverancier.json) | Dezelfde data met aannames en bron |
| [`be_injectievergoeding_vlaanderen_2025.csv`](be_injectievergoeding_vlaanderen_2025.csv) | Gemiddelde injectievergoeding Vlaanderen 2025 per contracttype |
| [`be_injectievergoeding_vlaanderen_2025.json`](be_injectievergoeding_vlaanderen_2025.json) | Idem, met bron |

## Kolommen (NL)

| Kolom | Betekenis |
|---|---|
| `leverancier` | Energieleverancier |
| `netto_terugleververgoeding_2027_ct_per_kwh` | Terugleververgoeding minus eventuele terugleverkosten, in eurocent per kWh incl. btw, vast contract |
| `marstek_venus_e_3_0_besparing_eur_per_jaar` | Jaarlijkse besparing met een Marstek Venus E 3.0 (5,12 kWh) |
| `marstek_venus_e_3_0_terugverdientijd_jaar` | Terugverdientijd in jaren |
| `zendure_solarflow_2400_ac_plus_besparing_eur_per_jaar` | Jaarlijkse besparing met een Zendure SolarFlow 2400 AC+ |
| `zendure_solarflow_2400_ac_plus_terugverdientijd_jaar` | Terugverdientijd in jaren |

## Aannames

- Huishouden met 10 zonnepanelen en 2.300 kWh stroomafname per jaar
- Stroomprijs € 0,29 per kWh
- Saldering gestopt (situatie vanaf 1 januari 2027)
- Rendement en prijzen zoals in de [Stekkergids-rekentool](https://stekkergids.nl/stekkerbatterij/terugverdientijd/); methode: [zo vergelijken we](https://stekkergids.nl/zo-vergelijken-we/)

## Bronnen

- **NL:** tarievenbladen en modelcontracten van de leveranciers zelf (leidend), aangevuld met openbare vergelijkers. Volledige tabel met toelichting: [stekkergids.nl/stekkerbatterij/per-energieleverancier](https://stekkergids.nl/stekkerbatterij/per-energieleverancier/)
- **BE:** Vlaamse Nutsregulator, Prijzenrapport RAPP-2026-07 (p. 61-62 en 68). Toelichting: [stekkergids.be/stekkerbatterij/injectievergoeding](https://stekkergids.be/stekkerbatterij/injectievergoeding/). De waarden voor vast en variabel zijn afgeronde benaderingen.

## Actualiteit

Leveranciers passen hun tarieven regelmatig aan. De live tabel op stekkergids.nl is altijd de actuele versie; deze repository wordt bij elke tariefronde bijgewerkt. Fout gezien? Open een [issue](https://github.com/stekkergids/terugleververgoeding-data/issues).

## Citeren

> Stekkergids (2026). *Terugleververgoeding en stekkerbatterij-opbrengst per energieleverancier.* https://github.com/stekkergids/terugleververgoeding-data, CC BY 4.0.
