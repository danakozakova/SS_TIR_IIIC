# Hlásenie porúch v škole

## Účel

Stránka eviduje poruchy hlásené učiteľmi alebo študentmi. Dá sa cez ňu, cez formulár zadať nová požiadavka. Taktiež na nej môže administrátor (školník) zmeniť stav požiadavky.

## Používatelia

- bežný užívateľ: učiteľ, študent - zadáva požiadavky, dostáva emaily
- správca: školník - mení stav požiadaviek

## User stories

1. Ako študent/učiteľ chcem zadať požiadavku na opravu (poruchu) prostredníctvom webovej stránky.
2. Ako študent/učiteľ po úspešnom zadaní požiadavky dostanem notifikáciu na zadaný email.
3. Ak ako študent/učiteľ nesprávne vyplním formulár, na webe mi to hlási chybu.
4. Ako správca/školník môžem zmeniť stav požiadavky.

## Sekcie stránky

- [] Hlavička - logo, názov, dva odkazy: Ako to funguje, Nahlásiť poruchu
- [] Hero 
    - silný nadpis "Niečo sa pokazilo? Nahlás to", krátky popis problému, ktorý stránka rieš
    - karta posledne hlásenej poruchy
    - CTA Nahlásiť poruchu
- [] sekcia Ako to funguje
    - krok 1: vyplň hlásenie
    - krok 2: príde ti potvrdenie
    - krok 3: správca vyrieši, potvrdí, príde ti email
- [] Zoznam hlásení - TBD
- [] Pätička - TBD

## Údaje vo formulári

- TBD

## Limitácie/Mimo rozsah
- na začiatku len fronted: len html, Tailwind, npm, node.js
- žiadne prihlasovanie, žiaden Javascript/Typescript
- len sekcie, ktoré sú definované a nie sú TBD