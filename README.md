# Proiect C - Aprovizionare și stocuri, faza 2 (UiPath Studio, C#)

Robot clasic UiPath, cu reguli fixe, fără AI. Pornește de la șablonul `SablonFaza2CS`: proiect Process, Cross-platform, expresii C#, pachetele `UiPath.System.Activities` și `UiPath.WebAPI.Activities`. Lucrează doar prin API-ul hub-ului; primește doar `in_BaseUrl`.

## Dependențe

- UiPath Studio 2026.0 sau mai nou (proiectul a fost creat cu 26.10), pachetele din `project.json` (se restaurează singure la deschidere).
- Python 3.10+ pentru `bpa_runner.py`; opțional uip CLI pentru rularea din linia de comandă.

## Fluxul (Main.xaml)

1. `GET /context` (`run_id`, `business_date`) și `GET /config`.
2. `GET /items`, `/stock`, `/demand`, `/suppliers`, `/cost-centers`, `/fx-rates`, `/purchase-orders` (prin `Steps\HubGet.xaml`).
3. și 4. `Steps\DecideItems.xaml`: fiecare articol, în ordinea canonică (criticitate A, B, C, apoi sku, comparat ordinal), primește o decizie în memorie (`Rules\DecideItem.xaml`). Ofertele (`GET /offers?sku=`) se citesc doar pentru articolele care se comandă. `spent` este un `Dictionary<string, decimal>` pe centru de cost, pornit de la 0.
5. `Steps\CreatePurchaseOrders.xaml`: o comandă pe furnizor cu articole `ORDER_CREATED`, liniile sortate după sku, cheia `{supplier_id}:po`. CR-2 reține comanda dacă suma `total_cost_ron` depășește `max_order_value_ron`.
6. `Steps\RecordDecisions.xaml`: o decizie pe articol, cheia `{sku}:decision`, cu `po_number` al comenzii furnizorului sau `null` dacă CR-2 a reținut comanda.
7. `Steps\SendNotifications.xaml`: `po_created` pe comandă creată, `replenishment_review` pe fiecare `MANUAL_REVIEW`, `stockout_risk` pe `MANUAL_REVIEW` cu criticitate A.
8. `Steps\SendReport.xaml`: `POST /report`, cheia `report`, intrările în ordinea din `GET /items`.

## Unde stă fiecare regulă

| Regula | Fișier |
|---|---|
| C-R01 articol retras | `Rules\DecideItem.xaml`, If „C-R01: articol retras?” |
| C-R02, C-R11 poziția de stoc (comenzile OPEN cu alt `run_id` sau `null`, `eta <= data + horizon_days`) | `Rules\R02_StockPosition.xaml` |
| C-R03 punctul de reaprovizionare | `Rules\R03_ReorderPoint.xaml`; comparația în `Rules\DecideItem.xaml` |
| C-R04 cantitatea (`need`, ambalaj, MOQ) | `need` în `Rules\DecideItem.xaml`; cantitatea pe ofertă în `Rules\R04_OrderQuantity.xaml` |
| C-R05 eligibilitatea ofertei | `Rules\R05_OfferEligibility.xaml` |
| C-R06 prețul treptei, cursul, `total_cost_ron` | `Rules\R06_OfferCost.xaml` |
| C-R07 alegerea ofertei | `Rules\R07_ChooseOffer.xaml` |
| C-R08 scumpire mare | `Rules\R08_PriceIncrease.xaml` |
| C-R09 buget | `Rules\R09_Budget.xaml`; `spent` în `Steps\DecideItems.xaml` |
| C-R10, CR-2, C-R12 comenzile | `Steps\CreatePurchaseOrders.xaml`; `ORDER_VALUE_REVIEW` sau `PO_CREATION_FAILED` în `Steps\RecordDecisions.xaml` |
| C-R13 deciziile | `Steps\RecordDecisions.xaml` |
| C-R14 notificările | `Steps\SendNotifications.xaml` |

## Ipoteze și erori

- Sume și cursuri: `decimal`, citite cu `CultureInfo.InvariantCulture`; `total_cost_ron` se rotunjește o singură dată, half-up (`MidpointRounding.AwayFromZero`), C-R08 se calculează exact, fără rotunjire. `unit_price` se trimite exact cum vine din treaptă.
- CR-2: lipsa sau `null` pentru `max_order_value_ron` înseamnă fără limită. Se însumează `total_cost_ron` deja rotunjit pentru articolele `ORDER_CREATED` ale furnizorului; doar suma strict mai mare decât limită reține comanda (`>`), egalitatea permite POST. Grupul reținut nu trimite `POST /purchase-orders`; fiecare articol devine `MANUAL_REVIEW` cu singurul cod `ORDER_VALUE_REVIEW` și `po_number: null`. Bugetul `spent` nu se modifică.
- Cursul EUR: cel din data de lucru sau din cea mai recentă zi anterioară (data de lucru poate fi în weekend).
- C-R12 se aplică doar când toate cele 3 încercări au primit 500 (`out_Only500` din `HubRequest.xaml`; 429 nu contează). Un 503, un timeout sau orice alt eșec la `POST /purchase-orders` oprește robotul (comanda poate exista deja), la fel un 422 de validare (bug în C-R04/C-R05).
- `POST /notifications` cu 500 la toate cele 3 încercări: notificarea se sare și se scrie în log (Warn); robotul continuă.
- 422 `IDEMPOTENCY_KEY_REUSED`: la comenzi, robotul citește comanda acestei rulări din `GET /purchase-orders?supplier_id=`; la decizii și notificări, scrie în log și continuă. Nu ar trebui să apară, fiindcă deciziile sunt deterministe.
- Orice alt eșec după politica de reîncercare: robotul se oprește cu excepție (cod diferit de 0), fără să mai trimită scrieri.

## Reporniri

Robotul nu ține nimic local. La fiecare pornire recitește tot, decide din nou toate articolele, în ordinea canonică, cu `spent = 0`, și ignoră comenzile cu `run_id`-ul propriu (C-R11). Corpurile sunt aceleași, deci fiecare scriere se retrimite cu aceeași cheie și același corp, iar hub-ul răspunde cu replay (o comandă primește aceeași `po_number`). La 503 `RUN_PAUSED`, `HubRequest.xaml` oprește robotul.

## HubRequest.xaml

| Argument | Ce este |
|---|---|
| `in_Method` | `GET` sau `POST` |
| `in_Url` | URL-ul complet, de exemplu `baseUrl + "/inbox"` |
| `in_Body` | corpul JSON al unui POST, ca text: `corp.ToString(Formatting.None)` (gol la GET) |
| `in_IdempotencyKey` | cheia din enunț, la fiecare POST |
| `out_StatusCode` | statusul final; 0 dacă nu a venit niciun răspuns |
| `out_Failed` | True când politica a renunțat: 3 încercări eșuate sau peste 10 așteptări la 429 |
| `out_Body` | corpul răspunsului, ca text (JSON sau XML) |
| `out_Json` | corpul ca `JToken`; datele și sumele rămân text, exact ca în răspuns |
| `out_FilePath` | fișierul descărcat când răspunsul este un PDF (în `%TEMP%\bpa-documente`), altfel gol |
| `out_Only500` | True când politica a renunțat și toate încercările au primit 500 (429 nu contează): cazul C-R12 |

Reîncearcă singur 500, 502, 503, 504, timeout-ul și eroarea de rețea (cel mult 3 încercări) și 429 (cel mult 10 așteptări), după `Retry-After`, cu aceeași cheie și același corp. Fiecare reîncercare apare în log ca Warn; liniile „Reincercare dupa 429” apar și în rulările fără erori, fiindcă robotul trimite peste 20 de cereri pe secundă. Oprește robotul la 429 `RUN_REQUEST_LIMIT` și la 503 `RUN_PAUSED` (testul de repornire). Orice alt status îl întoarce: verificați `out_StatusCode` după fiecare apel.

Argumentele de care nu aveți nevoie (de exemplu `out_FilePath`) pot rămâne nelegate: Studio afișează avertismentul „Missing argument”, nu o eroare.

## Capcane în expresiile C#

Verificate în UiPath Studio 2026.0, pe un proiect Cross-platform.

- `int / int` taie zecimalele fără nicio eroare: `7 / 2` dă 3. Pentru rotunjirea în sus scrieți `Math.Ceiling((decimal)a / b)`.
- Sume: `decimal.Parse(s, CultureInfo.InvariantCulture)`, nu `Convert.ToDecimal(s)`: pe Windows în română, `Convert.ToDecimal("1234.50")` dă 123450. Formatați cu `x.ToString("0.00", CultureInfo.InvariantCulture)`; `$"{x}"` folosește cultura calculatorului.
- Câmpurile: `x.Value<string>("cheie")`; un câmp `null` dă `null`. Comparați text cu text: `x.Value<string>("sku") == "B"`, nu `x["sku"] == "B"` (eroarea CS0019).
- Expresiile sunt arbori de expresii, deci nu merg: `?.`, `out var`, `x switch { ... }`, `is null`, lambda cu acolade (`t => { return ...; }`) și argumentele opționale omise. `"a,b".Split(',')` nu compilează: scrieți `"a,b".Split(new[] { ',' })`.
- Merg: LINQ pe `JToken` și `JArray` (`First(t => ...)`, `Count(t => ...)`), `??`, `new JObject(new JProperty("sku", "A")).ToString(Formatting.None)`.
- Adăugați într-o listă sau într-un `JArray` cu Append Item to List.

## Rulare

Din Studio: `python bpa_runner.py --project C --suite public --manual`, puneți `BASE_URL` ca valoare implicită a lui `in_BaseUrl`, rulați `Main.xaml`, apoi apăsați Enter.

Din linia de comandă, cu [uip CLI](https://docs.uipath.com/coding-agents/standalone/latest/user-guide/install-and-set-up) instalat (Node.js 22 sau mai nou, apoi `npm install -g @uipath/cli`) și `uip login` făcut, runner-ul pornește robotul singur:

```bash
python bpa_runner.py --project C --suite public -- uip rpa run --file-path Main.xaml --project-dir "CALEA_PROIECTULUI" --input-arguments "in_BaseUrl={base_url}"
```

`CALEA_PROIECTULUI` este calea completă a dosarului proiectului. Fiecare pornire compilează întâi proiectul (20-100 s). La testul de repornire puneți înainte de `--`: `--kill-after-writes 5 --invocations 2 --stop-command "uip rpa execution cancel --project-dir 'CALEA_PROIECTULUI'"` (în `--stop-command` calea stă între apostrofuri, nu între ghilimele). Robotul se oprește singur la `RUN_PAUSED`, iar `--stop-command` îl oprește și dacă runner-ul ajunge primul: fără el, un robot oprit de runner continuă să ruleze în UiPath.

## Comenzi de test (macOS / Linux, zsh sau bash)

Rulați din dosarul proiectului, cu UiPath Studio deschis pe proiect. Cheia nu se scrie în fișiere din repository.

```bash
cd "/Users/stoicaeduard/Documents/UiPath/apb-faza2"
export BPA_HUB=https://apb.majordom.tech
export BPA_KEY=cheia-personala
PROJ="$PWD"

# 0. Verificare locală, fără hub: validare și compilare
uip rpa validate --file-path Main.xaml --project-dir "$PROJ" --output json
uip rpa build "$PROJ" --output json

# 1. Suita publică (12 scenarii, 44 de articole); logul se salvează pentru predare
python3 bpa_runner.py --project C --suite public \
  -- uip rpa run --file-path Main.xaml --project-dir "$PROJ" --input-arguments "in_BaseUrl={base_url}" \
  2>&1 | tee logs/public-run.log

# 2. Sandbox: aceleași scenarii, alte valori și identificatori
python3 bpa_runner.py --project C --suite sandbox --seed 42 \
  -- uip rpa run --file-path Main.xaml --project-dir "$PROJ" --input-arguments "in_BaseUrl={base_url}"

# 3. Testul de repornire: hub-ul se oprește după a 5-a scriere, robotul e pornit de încă 2 ori
python3 bpa_runner.py --project C --suite public \
  --kill-after-writes 5 --invocations 2 \
  --stop-command "uip rpa execution cancel --project-dir '$PROJ'" \
  -- uip rpa run --file-path Main.xaml --project-dir "$PROJ" --input-arguments "in_BaseUrl={base_url}"

# 4. Doar câteva scenarii (de exemplu după o corectură)
python3 bpa_runner.py --project C --suite public --scenarios C-P01,C-P02 \
  -- uip rpa run --file-path Main.xaml --project-dir "$PROJ" --input-arguments "in_BaseUrl={base_url}"

# 5. Urma unei rulări (run_id îl afișează runner-ul)
curl -H "Authorization: Bearer $BPA_KEY" "$BPA_HUB/v1/runs/<run_id>/trace"
```

Rulare manuală din Studio: `python3 bpa_runner.py --project C --suite public --manual`, copiați `BASE_URL` afișat ca valoare implicită a lui `in_BaseUrl` în `Main.xaml`, rulați `Main.xaml` din Studio, apoi apăsați Enter în terminal.

În PowerShell (Windows): `$env:BPA_KEY = "..."`, `$env:BPA_HUB = "https://apb.majordom.tech"`, `python` în loc de `python3`, `"{base_url}"` între ghilimele și fără `\` la capăt de linie.

Predare, după o rulare publică bună:

```bash
git add -A && git commit -m "Proiect C faza 2" && git tag phase2-submission && git push && git push --tags
```
