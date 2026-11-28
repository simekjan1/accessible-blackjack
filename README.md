# Blackjack

Přístupná česká karetní hra Blackjack pro nevidomé, slabozraké i vidící hráče.

Blackjack je bezplatná hra s otevřeným zdrojovým kódem, vytvořená s důrazem na přístupnost, jednoduché ovládání, zvukové zpracování a možnost hraní bez připojení k internetu.

## Hlavní vlastnosti

- Kompletní české uživatelské rozhraní.
- Ovládání pomocí klávesnice i myši.
- Podpora odečítačů obrazovky.
- Kontrastní uživatelské rozhraní.
- Dva samostatné herní režimy.
- Nastavitelná rychlost hry.
- Zvukové efekty s nastavitelnou hlasitostí.
- Možnost úplného vypnutí zvuku.
- Podrobné herní statistiky a historie.
- Ukládání a načítání rozehrané hry.
- Zpětná kompatibilita se staršími uloženými hrami.
- Provoz bez instalace, registrace a externích knihoven.

## Herní režimy

### Volná hra

Klasický Blackjack bez sázek a virtuálních žetonů. Tento režim je vhodný pro odpočinkové hraní, seznamování s pravidly a procvičování herních postupů.

### Kasino

Hráč začíná s kapitálem 1 000 virtuálních žetonů a sám si volí výši sázky.

Po vyčerpání kapitálu lze obnovit jeho počáteční hodnotu a pokračovat ve hře.

Žetony nemají žádnou skutečnou peněžní hodnotu.

## Pravidla a herní možnosti

Cílem hry je získat hodnotu karet co nejblíže číslu 21, nepřekročit ji a porazit dealera.

Hra podporuje:

- Vzetí další karty (Hit).
- Ukončení tahu (Stand).
- Zdvojnásobení (Double Down).
- Rozdělení karet až do čtyř rukou (Split).
- Pojištění proti blackjacku dealera (Insurance).
- Běžnou výplatu výhry v poměru 1:1.
- Výplatu přirozeného blackjacku v poměru 3:2.
- Výplatu úspěšného pojištění v poměru 2:1.

Dealer bere další karty, dokud nedosáhne hodnoty alespoň 17. Na hodnotě 17 zůstává.

Hodnota 21 dosažená po rozdělení karet se nepovažuje za přirozený blackjack.

Podrobnější pravidla jsou dostupná přímo ve hře prostřednictvím nápovědy.

## Přístupnost

Přístupnost patří mezi hlavní priority tohoto projektu.

Hra nabízí:

- Plnohodnotné klávesové ovládání.
- Sémantickou strukturu uživatelského rozhraní.
- Přístupné popisky ovládacích prvků.
- Automatické oznamování herních událostí odečítačem obrazovky.
- Řízené přesouvání fokusu.
- Zvýraznění aktuálně vybraného prvku.
- Pomalý herní režim poskytující více času pro čtení oznámení.
- Samostatné zvukové efekty pro různé herní události.
- Respektování systémového nastavení omezeného pohybu.

Hra byla prakticky testována při používání odečítače obrazovky. Pokud narazíte na problém s přístupností, můžete jej nahlásit prostřednictvím sekce Issues tohoto repozitáře.

## Ovládání

| Klávesa | Funkce |
| --- | --- |
| Tab | Přechod na další ovládací prvek |
| Shift + Tab | Přechod na předchozí ovládací prvek |
| Enter | Aktivace vybraného tlačítka |
| Mezerník | Aktivace vybraného tlačítka |
| Šipky | Pohyb mezi tlačítky jedné skupiny |
| Escape | Zavření nápovědy |

## Spuštění hry

### Hraní online

Po nasazení na GitHub Pages bude možné hru spustit přímo ve webovém prohlížeči.

### Hraní offline

1. Stáhněte soubor `index.html` z tohoto repozitáře.
2. Uložte jej do libovolné složky svého počítače.
3. Otevřete jej ve webovém prohlížeči.
4. Začněte hrát.

Není potřeba nic instalovat ani nastavovat.

Po stažení hra funguje kompletně bez připojení k internetu.

## Ukládání hry

Herní stav lze uložit do souboru ve formátu JSON a později jej znovu načíst.

Ukládá se například:

- Aktuální herní stav.
- Virtuální kapitál a sázky.
- Rozehrané karty a rozdělené ruce.
- Herní statistiky.
- Historie partií.
- Uživatelská nastavení.

Uložené hry je možné přenášet mezi počítači.

## Statistiky

Hra eviduje počet odehraných partií, výhry, prohry, remízy, procentuální úspěšnost, nejdelší série výher a proher, dosažené blackjacky, kasinovou bilanci, nejvyšší dosažený kapitál a historii partií.

## Použité technologie

- HTML5
- CSS3
- JavaScript
- Web Audio API
- WAI-ARIA
- JSON

Hra nepoužívá externí frameworky, knihovny ani síťová rozhraní.

Zvukové efekty jsou generovány přímo prostřednictvím Web Audio API.

## Soukromí

Hra nevyžaduje uživatelský účet a její herní kód neshromažďuje ani neodesílá osobní údaje.

Herní logika probíhá přímo ve webovém prohlížeči. Uložené herní soubory má hráč pod vlastní kontrolou.

## Stav projektu

Projekt je vydáván jako dokončená a samostatně hratelná hra.

Případné další aktualizace se mohou zaměřit především na opravy chyb, kompatibilitu a přístupnost.

## Upozornění

Blackjack je pouze bezplatná počítačová hra a simulace karetní hry.

Neumožňuje sázení skutečných peněz, nákup virtuálních žetonů za peníze ani jejich směnu za skutečnou měnu nebo jiné hodnoty.

## Autor

Jan Šimek

Projekt vznikl s využitím nástrojů umělé inteligence ChatGPT a OpenAI Codex.

## Licence

Projekt je vydán pod licencí MIT.

Podrobnosti naleznete v souboru LICENSE.

© 2026 Jan Šimek
