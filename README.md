# Osobní stránka

Osobní webová stránka Petra Pospíchala: úvod, sekce O mně, tři projekty, přehled projektů, dovednosti a kontakt. Stránka je přístupná podle WCAG 2.2 (úroveň AA) a přizpůsobuje se nastavení prohlížeče.

## Odkazy

- Nasazená stránka (GitHub Pages): https://Cosmo-Pete.github.io/osobni-stranka/
- Repozitář: https://github.com/Cosmo-Pete/osobni-stranka
- Zpráva o přístupnosti: [ACCESSIBILITY.md](ACCESSIBILITY.md)

## Nasazení

Stránka je nasazená na GitHub Pages pomocí GitHub Actions (workflow `.github/workflows/pages.yml`) při každém pushi na větev `main`.

## Media rules

| Pravidlo | Co se mění a proč |
|---|---|
| Šířka okna (`min-width`, 40em, 60em, 80em) | Rozvržení roste od telefonu po široký monitor (navigace v řádku, projekty ve třech sloupcích), aby obsah vždy seděl na obrazovku bez vodorovného posuvníku. |
| Tmavý režim (`prefers-color-scheme: dark`) | Stránka má světlé i tmavé schéma pomocí CSS proměnných a `color-scheme`, aby se přizpůsobila nastavení uživatele, šetřila oči i posuvníky a text měl v obou schématech dostatečný kontrast. |
| Vyšší kontrast (`prefers-contrast: more`) | Text má kontrast na úrovni AAA, okraje jsou výraznější, odkazy podtržené a pozadí plné bez přechodů a stínů, aby byla stránka čitelná i pro uživatele se slabším zrakem. |
| Omezený pohyb (`prefers-reduced-motion: reduce`) | Vypíná animaci karet, přechod odkazů a plynulé rolování, aby stránka nezpůsobovala nevolnost ani nepohodlí uživatelům citlivým na pohyb, a žádná informace se nepřenáší jen pohybem. |
| Průhlednost (`prefers-reduced-transparency: reduce`) | Poloprůhledná pozadí karet a rozostření pozadí se nahrazují plnou barvou, aby byl text dobře čitelný i pro uživatele, kterým průhlednost a rozostření zhoršují čitelnost. |
| Vynucené barvy (`forced-colors: active`) | Karty, tabulky a skip link mají viditelné okraje v systémových barvách (`CanvasText`, `LinkText`) a fokus je tlustý obrys `Highlight`, protože při vysokém kontrastu ve Windows zmizí stíny a vlastní barvy. |
| Kombinace (`prefers-color-scheme: dark` a `prefers-contrast: more` zároveň) | Při tmavém režimu s vyšším kontrastem je stránka bílá na černé s bílými okraji, protože samotné pravidlo vyššího kontrastu by jinak uživateli tmavého režimu vrátilo světlé barvy. |
