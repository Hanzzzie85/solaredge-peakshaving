# SolarEdge piekregeling voor Home Assistant

🇬🇧 [English](README.md)

Hou je netafname onder een gekozen grens door de **SolarEdge-thuisbatterij** de pieken te laten opvangen.
Gemaakt voor het Belgische capaciteitstarief (maandpiek per kwartier), maar bruikbaar voor elk
"nooit meer dan X W van het net"-doel.

Alles zit in één Home Assistant-[package](https://www.home-assistant.io/docs/configuration/packages/)
plus een optionele dashboardpagina.

## Hoe het werkt

```
nodige ontlading = huisverbruik (gemiddelde over 1 min) − max netvermogen − zonneproductie
```

- Elke 10 s zet een automatisering de **ontlaadlimiet** van de SolarEdge op die waarde (0 … max van de batterij).
- Een **dode zone** (150 W) en een **minimale tussentijd** (60 s) voorkomen dat de omvormer overspoeld
  wordt met Modbus-schrijfacties.
- Onder de **minimale SOC** wordt de batterij niet ontladen.
- Zet je de piekregeling **uit**, dan gaat de ontlaadlimiet terug naar het maximum (ook na een herstart),
  zodat de batterij weer normaal werkt.

## Nodig

- [SolarEdge Modbus Multi](https://github.com/WillCodeForCats/solaredge-modbus-multi) met
  *Power Control Options → Storage Control* aan (geeft `number.solaredge_i1_storage_discharge_limit`)
- Een sensor voor huisverbruik en een voor zonneproductie, in W
- Optioneel voor het dashboard: een P1-meter met het kwartiergemiddelde en de maandpiek
  (bv. HomeWizard P1)

## Installatie

1. Zet packages één keer aan in `configuration.yaml`, onder je **bestaande** `homeassistant:`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

2. Kopieer [`packages/solaredge_peakshaving.yaml`](packages/solaredge_peakshaving.yaml) naar `/config/packages/`.
3. Pas de regels met `ADJUST` aan:
   - `sensor.solar_house_consumption_w` → jouw sensor voor huisverbruik
   - `sensor.solar_panel_production_w` → jouw sensor voor zonneproductie
   - `5000` → het maximale ontlaadvermogen van je batterij
4. *Ontwikkelaarstools → YAML → Configuratie controleren* en herstarten.
5. Optioneel: voeg [`dashboards/piekregeling_view.yaml`](dashboards/piekregeling_view.yaml) toe als nieuwe
   weergave (*dashboard bewerken → + → ⋮ → In YAML bewerken*) en pas bovenaan de namen van de P1-sensors aan.
6. Stel **Max netvermogen** in (iets onder de piek waaronder je wilt blijven) en **Minimale SOC**,
   en zet **Piekregeling** aan.

> Heb je al `input_number:`, `template:` of `automation:` in `configuration.yaml`? Met een package is dat
> geen probleem, alles wordt samengevoegd. Plak je de blokken rechtstreeks naast die van jou, dan worden
> de jouwe zonder foutmelding overschreven.

## Instellen

In de automatisering (`variables:`): `drempel` (dode zone, W), `min_interval` (s), `max_ontlading` (W).
Kleinere waarden reageren sneller, maar schrijven vaker naar de omvormer.

## Zie ook

- [Solaredge-AC-night-charge](https://github.com/Hanzzzie85/Solaredge-AC-night-charge) – de batterij 's nachts
  of tijdens een goedkoop uur van het net laden, zonder een netgrens te overschrijden.

MIT-licentie. Gebruik op eigen risico; niet verbonden met SolarEdge.
