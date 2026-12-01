## Media rules

| Pravidlo | Co se mění a proč |
|---|---|
| Šířka okna (`min-width`, 40em / 60em / 80em) | Navigace se na úzkém displeji skládá pod sebe a projekty se řadí do 1, 2 nebo 3 sloupců, aby stránka fungovala od mobilu po široký monitor bez vodorovného posuvníku. |
| Tmavý režim (`prefers-color-scheme: dark`) | Přepisují se CSS proměnné na tmavé schéma, aby stránka odpovídala nastavení systému a byla příjemná při slabém osvětlení. |
| Vyšší kontrast (`prefers-contrast: more`) | Text je černý na bílém (úroveň WCAG AAA), okraje jsou silnější a odkazy podtržené, aby byla stránka čitelná i pro lidi se zhoršeným zrakem. |
| Omezený pohyb (`prefers-reduced-motion: reduce`) | Vypíná se animace karet, přechody i plynulé rolování, protože pohyb může některým lidem způsobovat nevolnost. |
| Průhlednost (`prefers-reduced-transparency: reduce`) | Poloprůhledná pozadí a rozostření se nahrazují plnou barvou, aby text nebyl špatně čitelný na proměnlivém pozadí. |
| Vynucené barvy (`forced-colors: active`) | Okraje a fokus se kreslí systémovými barvami (`CanvasText`, `Highlight`), protože stíny v tomto režimu zmizí. |
| Kombinace: tmavý režim a vyšší kontrast (`prefers-contrast: more` a `prefers-color-scheme: dark`) | Stránka je černá s bílým textem a bílými okraji, aby vyšší kontrast nepřebil tmavé schéma a nezpůsobil nechtěně bílou stránku. |   