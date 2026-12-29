# MODEL-CATALOG-02 – rozšířený katalog modelů

Vygenerováno 2026-12-29 nástrojem `tools/katalog_v2/katalog_v2.sh` z knihovny editoru (`assets/pirati/katalog.json`).
Hra, modely, mapy ani APK se nemění; katalog vzniká mimo export.

## Souhrn

| | počet |
|---|---|
| modelů celkem | 902 |
| se 4 náhledy | 895 |
| animovaných / s pohyblivými částmi | 72 |
| stavebnicových dílů | 294 |
| v kolekci MINE-HUB | 498 |
| s GLB (Three.js) | 498 |
| použitých aspoň v jedné mapě | 628 |
| map prohledaných | 22 |

### MINE-HUB podle skupin

- Starobylá civilizace V1/V2: 180
- Jeskynní skály, převisy a suť: 135
- Kamenná architektura a dlažba: 117
- Osvětlení a dekorace: 56
- Vodní kola, kanály a stavidla: 35
- Dřevěné konstrukce a zábradlí: 31
- Mechanické převody: 30
- Použito v mapách dolu: 24
- Kovárny, výhně a nářadí: 19
- Důlní vozíky a koleje: 18
- Energetické rozvody a krystaly: 12

### Stavebnice podle druhu

- skály: 78
- stěny: 68
- dlažba: 55
- dřevěné konstrukce: 38
- pilíře: 29
- schody: 8
- koleje: 8
- energetické kanály: 5
- zábradlí: 5

## Soubory

- `index.html` – celý obrazový katalog, hledání a filtry (offline, otevřít dvojklikem).
- `mine_hub.html` – kolekce MINE-HUB s filtrem skupin.
- `models.json`, `mine_hub.json` – kompletní data; `models.csv` – přehled technických parametrů.
- `previews/<id>_persp|front|top|side.jpg` – náhledy 256 px.
- `models/<id>.glb` – 3D modely s materiály a texturami pro Three.js (zatím kolekce MINE-HUB); `ukazka_threejs.html` – ukázka sestavení.

## Jak se údaje získaly

- **Skutečné rozměry** (`rozmery_m`) = obálka herního meshe × výchozí měřítko; údaj knihovny je v `rozmery_katalog_m` (u 42 modelů se liší o víc než 1 cm). Modely bez meshe mají rozměry z knihovny.
- Měřítko, kolize, sockety, světla, pohyby (motions), otevírání a klipy: katalog knihovny.
- Trojúhelníky, vrcholy, materiálové sloty, materiály a textury (rozlišení, formát): načtený mesh `.res`, tak jak ho editor dává do hry.
- Animace a jejich délky, animované uzly, značky (uzly s názvem marker/socket/light/fx/water/energy…): scéna animovaného modelu (`AnimationPlayer`).
- Sdílení materiálu/textury: kolik dalších modelů používá stejný soubor materiálu, shaderu nebo textury.
- Použití v mapách: všechny `maps/**/*.adventure.json` editoru (bez záloh), pole `asset` objektů.
- Stavebnice a MINE-HUB: podle kitu, socketů a klíčových slov v id a názvu; kompatibilní díly = stejný profil socketu, jinak stejný kit a druh.

## Chybějící údaje a omezení

- **Přední strana modelu:** knihovna ji neukládá, u všech modelů je `nedostupné`. Náhled „Zepředu“ je pohled od +Z, „Z boku“ od +X.
- **Počet meshů:** knihovna ukládá model jako jeden sloučený mesh (1); původní dělení z Blenderu se nezachovalo.
- **Názvy materiálů:** jen tam, kde je materiál pojmenovaný nebo uložený v souboru; vložené materiály bez jména jsou `nedostupné`.
- **Formát textur:** formát na tomto počítači (desktop, většinou S3TC/DXT). V APK pro telefon jsou tytéž textury v ETC2/ASTC.
- **LOD:** jen podle dvojic `*_lodN` v knihovně; automatické LOD, které Godot dělá při importu, se z uloženého meshe zjistit nedají.
- **Osy a pivoty pohyblivých částí:** známé jen u modelů s `motions` v katalogu; u klipů z Blenderu je uveden animovaný uzel, osa `nedostupné`.
- **Stavy zařízení:** jen ze zjistitelných dat (otevírání truhel, svítí/zhasnuto u světel). Stavy řízené herním skriptem podle id modelu (např. vodní kolo, stavidla) katalog nezná, jsou `nedostupné`.
- **„shader (materiál používá TIME)“** znamená jen, že shader materiálu obsahuje čas (vlnění, záře); nemusí jít o viditelnou animaci.
- **Elias v perspektivě** je skutečný model `char_elias.glb` ze hry, zmenšený na 1,25 m, bez textur (světlá figurka). Stojí vlevo od modelu, aby ho nezakrýval.
- **Náhledy:** původní náhledy knihovny jsou jen jeden průhledný pohled bez měřítka, proto byly všechny čtyři pohledy vyrenderovány znovu (stejné světlo, stejné pozadí, herní materiály).
- **Stavebnice a MINE-HUB** jsou určené automaticky podle názvů; mohou obsahovat i méně vhodné modely, nebo naopak některé vhodné vynechat. Doporučený rozestup = šířka X rovného dílu.

## GLB pro Three.js (zatím jen kolekce MINE-HUB)

- `models/<id>.glb`: 498 modelů, 75.0 MB; cesta je v `models.json` v poli `glb` (relativně k `models.json`).
- 356 převzato ze zdrojového GLB (rozměry i poloha sedí s herním meshem na 1 cm a měřítko 1); geometrie a materiály z Blenderu, textury převedené na WebP.
- 142 exportováno z herního meshe: geometrie, rozměry, pivot a měřítko přesně jako ve hře, textury uvnitř GLB.
- 20 modelů má aspoň jeden přibližný materiál (pole `glb_materialy_priblizne`): ve hře používají procedurální shader (pískovec s rýhami, skály dolu, záře), který formát glTF neumí; GLB má místo něj PBR materiál v hlavní barvě shaderu, s barvami vrcholů a září. Vzhled je proto jednodušší než ve hře.
- Textury jsou v GLB jako WebP (rozšíření `EXT_texture_webp`, Three.js `GLTFLoader` ho načte sám; starší prohlížeče bez WebP nezobrazí textury). Každý GLB je samostatný, sdílené textury jsou proto v několika souborech.
- Pomocné značky editoru (prvky Rokliny `rk_*`, `mc_*`, skokový bod, sestavy `sestava_*`) nejsou samostatné modely, v MINE-HUB ani mezi GLB nejsou.
- Souřadnice: +Y nahoru, metry, pivot = počátek GLB (stejný jako ve hře). Umístění podle mapy editoru: `position = (pos[0], y, pos[1])`, `rotation.y = -rot_deg·π/180`, `scale`. Přední strana modelu je nedostupná.
- Ověřeno: rozměry každého GLB po zpětném načtení (`glb_rozmery_m`) se porovnávají s herními (`rozmery_m`); rozdíly: žádné nad 1 cm.
- `ukazka_threejs.html` načte GLB kolekce do jedné scény. GLB se v prohlížeči nenačtou z disku přes file://; spustit ve složce katalogu `python3 -m http.server` a otevřít http://localhost:8000/ukazka_threejs.html (Three.js se stáhne z CDN unpkg.com). Obrazový katalog `index.html` funguje offline i bez serveru.

Modely bez čtyř náhledů (7): enemy_guard, npc_barnabas, npc_silas, npc_roderick, npc_tobias, training_dummy, roderick_klobouk

Modely bez dat meshe (24, jen údaje z katalogu): enemy_guard, npc_barnabas, npc_silas, npc_roderick, npc_tobias, training_dummy, animal_turtle, animal_lizard, animal_gull, enemy_zbrojmistr, enemy_crab, enemy_rock_crab, enemy_hermit_crab, enemy_rock_guardian, enemy_desert_scorpion, enemy_scorpion_king, enemy_tide_guardian, enemy_rohac, roderick_klobouk, enemy_monkey, enemy_monkey_thrower, enemy_monkey_king, enemy_mole, enemy_mole_armored

Aktuální modely nepoužité v žádné mapě editoru: 261
