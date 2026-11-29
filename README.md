# kovaniprosklo – vlastní kód pro Shoptet

Vlastní CSS a JavaScript pro e-shop. Kód se spravuje zde v GitHubu a do Shoptetu
se vkládají jen krátké odkazy, takže nenarážíme na limit znaků v administraci.

## Struktura

- `css/custom.css` – vlastní styly
- `js/custom.js` – vlastní skripty

## Vložení do Shoptetu

Administrace → Vzhled a obsah → Editor → HTML kód

Odkazy míří na **konkrétní verzi (commit)**, ne na `@main`. Změna se tak projeví
hned a všem návštěvníkům – bez purge a bez čekání na cache (jsDelivr u `@main`
drží soubory až 12 h na CDN a až 7 dní v prohlížeči; `?v=` na konci nepomáhá).

Aktuální verze na webu: **`0b4dad0`**

**Záhlaví (head):**

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Hind+Mysuru:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/softema/kovaniprosklo@0b4dad0/css/custom.css">
```

**Zápatí (před `</body>`):**

```html
<script src="https://cdn.jsdelivr.net/gh/softema/kovaniprosklo@0b4dad0/js/custom.js"></script>
```

Repozitář musí být **veřejný**, jinak jsDelivr soubory nenačte.

## Po změně kódu

1. Změnu commitnout a pushnout do `main`.
2. Zjistit krátký kód nového commitu (`git log --oneline -1`, prvních 7 znaků).
3. V editoru HTML kódu přepsat kód verze na **obou** řádcích (CSS v záhlaví,
   JS v zápatí) a uložit.
4. Ověřit web na desktopu i mobilu (anonymní okno).
5. Aktualizovat „Aktuální verze na webu“ v tomto README.

**Vrácení zpět:** v editoru přepsat kód verze na předchozí (viz `git log --oneline`).

## Poznámky ke Shoptetu

- **Související produkty:** produkt s hlavní kategorií přímo v kořeni
  (např. „Sprchové kouty“) a bez ručně nastavených vazeb dostane od Shoptetu
  náhodný blok „Související produkty“. Hlavní kategorie má být vždy podkategorie
  a související produkty se nastavují ručně (záložka Související).
