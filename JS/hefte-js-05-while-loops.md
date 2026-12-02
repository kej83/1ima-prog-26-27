# JavaScript 5: While-løkker – elevhefte

2. desember 2026

## Eksempel 1: Doblingen

Lag filen `dobling.html`. Skriv `!` og trykk Tab, og skriv dette inni `<body>`:

```html
  <script>
    let tall = 1;

    while (tall < 1000) {
      document.write(tall + "<br>");
      tall = tall * 2;
    }

    document.write("Over tusen!");
  </script>
```

Lagre og kjør. Tallet dobler seg helt til det passerer tusen.

### De fire delene

En `while`-løkke har alltid disse fire delene, og alle fire må være på plass:

| Del | I koden | Hva den gjør |
| --- | --- | --- |
| Startverdi | `let tall = 1;` | Verdien løkka begynner med. Står **før** løkka. |
| Vilkåret | `while (tall < 1000)` | Et logisk uttrykk fra hefte 2. Så lenge det er `true`, gjentas blokka. |
| Blokka | `{ ... }` | Linjene som skal gjentas |
| Endringen | `tall = tall * 2;` | Flytter `tall` nærmere at vilkåret blir `false` |

Les vilkåret høyt som en setning: **«så lenge tall er mindre enn 1000, gjenta blokka».** Det er nøyaktig det `while` betyr.

### Følg løkka med blyant

Fyll ut tabellen for hånd, **uten PC**. De to første radene er gjort for deg.

| Runde | `tall` før runden | Er `tall < 1000`? | Skrives ut | `tall` etter runden |
| --- | --- | --- | --- | --- |
| 1 | 1 | `true` | 1 | 2 |
| 2 | 2 | `true` | 2 | 4 |
| 3 |  |  |  |  |
| 4 |  |  |  |  |
| 5 |  |  |  |  |

Hvor mange runder kjører løkka til sammen før den stopper, og hvilken verdi har `tall` når «Over tusen!» skrives ut?

Svar: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Legg merke til at vilkåret sjekkes **før** hver runde. Når det er `false`, hopper programmet rett forbi hele blokka og fortsetter på linja under.

### Kortformer

Endringen kan skrives kortere. Du kjenner `++` fra hefte 1.

| Lang form | Kortform |
| --- | --- |
| `tall = tall + 1;` | `tall++;` |
| `tall = tall - 1;` | `tall--;` |
| `tall = tall + 5;` | `tall += 5;` |
| `tall = tall * 2;` | `tall *= 2;` |

Bytt ut endringslinja i koden din med `tall *= 2;`. Kjør, og sjekk at det ble likt.

### Undersøk 1 – når løkka aldri kjører

Endre startverdien til `let tall = 2000;`. Kjør.

Hva ble skrevet ut, og hvorfor ble det slik?

Svar: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

En løkke kan altså kjøre **null** ganger. Sett startverdien tilbake til 1.

### Undersøk 2 – den uendelige løkka

Nå skal du med vilje lage den feilen alle gjør minst én gang.

**Lagre filen først.** Slett så linja som endrer `tall`, og kjør.

Siden henger. Den blir hvit eller grå, og nettleseren svarer ikke. Det er fordi `tall` fortsatt er 1, vilkåret er fortsatt `true`, og løkka kommer aldri til å stoppe.

**Slik stopper du den:** Lukk fanen med krysset, eller `CTRL` + `W`. Får du meldingen «Siden svarer ikke», velg **Avslutt side**. Legg så endringslinja inn igjen.

> **Pass på:** Når en side henger, er det nesten alltid en løkke som mangler endringen sin. Før du kjører, sjekk alltid: *endrer noe inni blokka seg, slik at vilkåret en gang blir `false`?*

### Endre løkka

Endre programmet slik tabellen sier. Noter hva du endret.

| | Endre programmet slik at ... | Hva jeg endret |
| --- | --- | --- |
| a) | det stopper ved 100 i stedet for 1000 |  |
| b) | det starter på 3 i stedet for 1 |  |
| c) | tallet tredobles i stedet for å dobles |  |
| d) | det starter på 1024 og halveres til det er nede i 1 |  |
| e) | det også teller og skriver ut hvor mange runder løkka kjørte |  |

**Tenk over:** I oppgave d) teller løkka **nedover**. Hvilke to av de fire delene måtte du snu på?

Svar: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

<!-- side -->

## Eksempel 2: Lag elementer med JavaScript

Lag filen `elementer.html`.

### Steg 1 – Problemet med `document.write`

Skriv dette inni `<body>`:

```html
  <h1>Lag elementer</h1>
  <button onclick="skriv()">Skriv</button>

  <script>
    function skriv() {
      document.write("Hei!");
    }
  </script>
```

Kjør siden, og trykk på knappen.

**Undersøk:** Hva skjedde med overskriften og knappen?

Svar: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Hele siden ble borte. Når siden er ferdig lastet, betyr `document.write` nemlig **«slett alt som står her, og begynn på nytt»**. Derfor kan vi ikke bruke den sammen med knapper.

### Steg 2 – Lag – Fyll – Heng på

Den voksne måten er å lage elementet selv. Det er tre linjer, og de gjør én ting hver.

Legg til et tomt element i HTML-en, under knappen:

```html
  <div id="utskrift"></div>
```

Bytt så ut innholdet i funksjonen:

```javascript
    function skriv() {
      let linje = document.createElement("p");
      linje.textContent = "Hei, jeg er helt ny!";
      utskrift.appendChild(linje);
    }
```

| Linje | Hva den gjør |
| --- | --- |
| `document.createElement("p")` | **Lag:** lager et helt nytt `<p>`-element. Det finnes bare i minnet — ingenting vises ennå. |
| `linje.textContent = "..."` | **Fyll:** fyller elementet med innhold, akkurat som du har gjort før |
| `utskrift.appendChild(linje)` | **Heng på:** henger elementet inn på siden, nederst i `utskrift` |

Kjør, og trykk på knappen noen ganger. Nå blir overskriften og knappen stående, og du får ett nytt avsnitt for hvert trykk.

**Undersøk 1:** Fjern linja med `appendChild`. Kjør. Hva vises på siden nå, og hvorfor?

Svar: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Undersøk 2:** Legg linja tilbake, og bytt `"p"` med `"h2"`. Kjør. Prøv også `"li"` og `"button"`.

**Undersøk 3:** Legg linja `utskrift.textContent = "";` øverst i funksjonen, før de tre andre. Trykk på knappen flere ganger. Hva gjør den linja?

Svar: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

> **Oppskriften – lær den utenat:** **Lag** elementet med `document.createElement`, **fyll** det med `textContent`, og **heng det på** med `appendChild`. Tøm beholderen først hvis knappen kan trykkes flere ganger.

<!-- side -->

## Eksempel 3: Temperaturtabellen

Nå setter vi løkka og elementene sammen. Programmet lager en tabell som regner om fra celsius til fahrenheit, fem grader om gangen.

<div class="side-by-side">
<div>

Lag filen `temperatur.html`.

**Slik skal det se ut** ►

</div>
<div>

```text
+--------------------------+
|  Fra [-10] til [ 40 ]    |
|     [Lag tabellen]       |
|    -10 °C = 14 °F        |
|     -5 °C = 23 °F        |
|      0 °C = 32 °F        |
|      5 °C = 41 °F        |
|          ...             |
+--------------------------+
```

</div>
</div>

### Steg 1 – HTML-en

```html
  <h1>Fra celsius til fahrenheit</h1>
  <p>Fra <input type="number" id="inpFra" value="-10">
     til <input type="number" id="inpTil" value="40"></p>
  <button onclick="lagTabell()">Lag tabellen</button>
  <div id="utskrift"></div>
```

Attributtet `value` gjør at feltene har en verdi allerede når siden åpnes. Det sparer deg for mye skriving når du tester.

### Steg 2 – Løkka

```javascript
    function lagTabell() {
      utskrift.textContent = "";
      let grader = Number(inpFra.value);
      let til = Number(inpTil.value);

      while (grader <= til) {
        let fahrenheit = grader * 1.8 + 32;

        let linje = document.createElement("p");
        linje.textContent = `${grader} °C = ${fahrenheit} °F`;
        utskrift.appendChild(linje);

        grader += 5;
      }
    }
```

Legg merke til at `til` **ikke** endrer seg inni løkka. Det er bare `grader` som flytter seg — og det er derfor løkka stopper.

**Forutsi:** Fyll ut før du tester.

| Fra | Til | Hvor mange linjer? | Hva står på siste linje? |
| --- | --- | --- | --- |
| −10 | 40 | 11 | 40 °C = 104 °F |
| 0 | 20 |  |  |
| 0 | 3 |  |  |
| 20 | 10 |  |  |

**Undersøk:** Den siste raden gir ingen linjer i det hele tatt. Hvorfor? Sammenlign med Undersøk 1 i eksempel 1.

Svar: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

### Utvidelser til Temperaturtabellen

**★ Egne steg.** Lag et tredje input-felt der brukeren velger hvor mange grader det skal gå mellom hver linje.

**★ Rund av.** Noen omregninger gir mange desimaler. Rund av med `Math.round`.

**★★ Fargelegg.** Gi linjene under 0 °C blå tekst og linjene over 25 °C rød. Hint: `linje.style.color = "blue";`

**★★ Punktliste.** Lag en `<ul>` med `createElement` før løkka, heng `<li>`-elementer inn i den inni løkka, og heng til slutt hele lista inn i `utskrift`.

**★★★ Den farlige utvidelsen.** Hva skjer hvis brukeren skriver `0` i steg-feltet fra den første utvidelsen? Prøv — og sørg så for at programmet aldri henger, uansett hva som skrives inn.

<!-- side -->

## Øvingsoppgaver: les løkka

Les koden, og skriv ned hva som blir skrevet ut. **Ikke bruk PC** før du har svart på alle fem. Test etterpå, og se hvor mange du traff.

**1**

```javascript
let n = 2;
while (n < 10) {
  document.write(n + " ");
  n += 3;
}
```

**2**

```javascript
let n = 10;
while (n > 10) {
  document.write(n + " ");
  n--;
}
document.write("Ferdig");
```

**3**

```javascript
let n = 1;
let sum = 0;
while (n <= 4) {
  sum = sum + n;
  n++;
}
document.write(sum);
```

**4**

```javascript
let n = 1;
while (n < 20) {
  n = n * 3;
}
document.write(n);
```

**5**

```javascript
let n = 5;
while (n > 0) {
  document.write(n + " ");
}
```

| Nr | Hva skrives ut? |
| --- | --- |
| 1 |  |
| 2 |  |
| 3 |  |
| 4 |  |
| 5 |  |

**Tenk over:** Nummer 2 og nummer 5 er to motsatte feil man kan gjøre med et vilkår. Beskriv begge med egne ord.

Svar: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

<!-- side -->

## Oppgave A: Sparegrisen

Du setter penger i banken og får renter hvert år. Hvor mange år tar det før du når sparemålet ditt? Lag filen `oppgave-a-sparegrisen.html`.

**Slik skal det se ut**

```text
+--------------------------------------------------+
|                   Sparegrisen                    |
|   Beløp [ 5000 ]  Rente [ 3 ]  Mål [ 10000 ]     |
|                   [Regn ut]                      |
|                 År 1: 5150 kr                    |
|                 År 2: 5304 kr                    |
|                      ...                         |
|          Du nådde målet etter 24 år.             |
+--------------------------------------------------+
```

Renter betyr at beløpet vokser med en viss prosent hvert år. Med 3 % rente blir 5000 kroner til 5150 kroner etter ett år.

**Krav – kryss av når du er ferdig**

- [ ] Tre input-felt: startbeløp, rente i prosent og sparemål.
- [ ] Programmet skriver ut beløpet for hvert år fram til målet er nådd.
- [ ] Hvert år er et eget element, laget med `createElement` og `appendChild`.
- [ ] Til slutt står det hvor mange år det tok.
- [ ] Trykker du på knappen flere ganger, hoper ikke årene seg opp.
- [ ] Programmet henger **aldri**, uansett hva brukeren skriver inn.
- [ ] Siden har CSS som gjør den pen og lett å lese.

**Tenk over før du koder:** Hva skjer med løkka di hvis brukeren skriver `0` i rentefeltet? Hva med et sparemål som er lavere enn startbeløpet? Begge deler må programmet tåle.

Svar: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Hjelp til å komme i gang**

- Her er det ikke en teller som styrer løkka, men beløpet. Vilkåret handler om målet.
- Du trenger likevel en teller, til å holde styr på årene.
- Ørene blir stygge. Rund av beløpet med `Math.floor` før du skriver det ut.

**Test programmet.**

| Beløp | Rente | Mål | Antall år |
| --- | --- | --- | --- |
| 5000 | 3 | 10000 |  |
| 1000 | 10 | 2000 |  |
| 5000 | 0 | 10000 |  |
| 5000 | 3 | 1000 |  |

**Ekstra utfordring**

- **★** Vis hvor mye du har tjent i renter til slutt, ikke bare sluttbeløpet.
- **★★** Legg til et felt for hvor mye du sparer ekstra hvert år.
- **★★** Fargelegg det året du passerte halvveis til målet.
- **★★★** Snu oppgaven: brukeren oppgir hvor mange år hun har, og programmet finner hvilken rente som trengs. Prøv deg fram med en løkke som øker renta litt om gangen.

<!-- side -->

## Oppgave B: Tre kron på rad

Programmet kaster en mynt om og om igjen til det får **tre kron etter hverandre**. Lag filen `oppgave-b-tre-kron.html`.

**Slik skal det se ut**

```text
+--------------------------------------------------+
|                 Tre kron på rad                  |
|                     [Start]                      |
|              Kast 1: kron  (1 på rad)            |
|              Kast 2: mynt  (0 på rad)            |
|              Kast 3: kron  (1 på rad)            |
|              Kast 4: kron  (2 på rad)            |
|              Kast 5: kron  (3 på rad)            |
|           Du klarte det på 5 kast!               |
+--------------------------------------------------+
```

**Krav – kryss av når du er ferdig**

- [ ] En knapp starter forsøket.
- [ ] Hvert kast gir tilfeldig `kron` eller `mynt`, og vises som et eget element.
- [ ] Hver linje viser hvor mange kron du har på rad akkurat da.
- [ ] Løkka stopper når du har tre kron på rad.
- [ ] Til slutt står det hvor mange kast du brukte totalt.
- [ ] Siden har CSS som gjør den pen og lett å lese.

**Tenk over før du koder:** Du trenger to tellere som gjør helt forskjellige ting. Den ene teller alle kastene. Den andre teller kron på rad — og den skal ikke bare øke. Hva må skje med den når mynten lander på mynt?

Svar: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Hjelp til å komme i gang**

- Et myntkast er et tilfeldig tall som bare kan bli 1 eller 2. Bruk oppskriften fra hefte 3.
- Vilkåret i løkka handler om telleren for kron på rad, ikke om hva mynten viste sist.
- Inni løkka trenger du en `if`/`else` fra hefte 2.

**Test programmet.** Kjør det ti ganger, og noter hvor mange kast du trengte hver gang.

| Forsøk | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Antall kast |  |  |  |  |  |  |  |  |  |  |

Hva var det laveste antallet mulig, og hva var det høyeste du fikk?

Svar: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Ekstra utfordring**

- **★** La brukeren velge hvor mange kron på rad som skal til.
- **★** Gi kron-linjene grønn tekst og mynt-linjene rød.
- **★★** Vis rekorden: det laveste antallet kast noen har klart på denne siden.
- **★★** Legg til en sikkerhetsgrense på 100 kast, og en melding hvis den nås.
- **★★★** Kjør hele forsøket tusen ganger uten å skrive ut linjene, og vis bare gjennomsnittlig antall kast. Hint: du trenger en løkke inni en løkke.

---

**Husk:** En `while`-løkke trenger alle fire delene — startverdi, vilkår, blokk og endring. Glemmer du endringen, henger siden. Og nye elementer lager du med **Lag – Fyll – Heng på**.