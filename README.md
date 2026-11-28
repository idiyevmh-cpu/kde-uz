# KDE Trunk6 O‘zbekcha Tarjima Loyihasi (Yangi Lotin Alifbosi)

Ushbu loyiha KDE `trunk6/messages` interfeys matnlarini o‘zbek tiliga (**yangi lotin alifbosi**: `ö`, `ğ`, `ş`, `ç`) tarjima qilish, tekshirish va sinov kompyuteriga (`192.168.0.78`) o‘rnatish uchun mo‘ljallangan.

---

## 1. Papka tuzilmasi

- **Tarjima fayllari (`.po`)**: `/home/idiyevm/Documents/shablon/uz/trunk6/messages`
- **Asl shablonlar (`.pot`)**: `/home/idiyevm/Documents/shablon/l10n-templates/trunk6/messages`
- **Qo‘shimcha lug‘atlar**: `/home/idiyevm/Documents/shablon/Template Özbekça luğat`

---

## 2. Tarjima qoidalari va imlo

1. **Alifbo**: Yangi o‘zbek lotin alifbosi ishlatiladi:
   - `ö` (o‘), `ğ` (g‘), `ş` (sh), `ç` (ch) — masalan: `qöşiş`, `özgartiriş`, `töğri`, `çastota`.
2. **Ko‘plik shakli (`Plural-Forms`)**:
   - `Plural-Forms: nplurals=2; plural=(n != 1);`
3. **Texnik belgilar**:
   - Barcha joy egallovchilar (`%1`, `%2`, `%3`, `%s` va h.k.), HTML teglari (`<b>`, `<i>`, `<br>`, `<shortcut>`, `<interface>` va h.k.) va yangi qator belgilari (`\n`) **o‘zgarishsiz** saqlanishi shart.
   - `.po` fayllardagi qo‘shtirnoqlar `\"` shaklida ekranlanishi kerak.
4. **Tekshiruv (har bir tahrirdan keyin majburiy)**:
   ```bash
   msgfmt -c --statistics -o /dev/null <fayl.po>
   msgcmp --use-untranslated <fayl.po> <shablon.pot>
   ```
   Ikkala buyruq ham `0` ta xato bilan yakunlanishi kerak.
5. **Ish jarayoni va sifat nazorati**:
   - **Partiyalab (batch) tarjima**: Katta fayllar bir safarda **~150–175 ta satrdan** qismlarga bölib tarjima qilinadi; har bir qism yakunlangach tekshiruv natijasi körsatilib, davom etish söriladi.
   - **Belgi va imlo nazorati**: Özigaruvchilar (`%1`, `%n`), tezkor tugmalar (`&`), HTML/XML teglar saqlanadi; kirillcha (`[А-Яа-яЁёЎўҚқҒғҲҳ]`), eski lotin (`sh`, `ch`, `o'`, `g'`, `o‘`, `g‘`) hamda begona belgilar (`š`, `č`, `ș`, `ı`, `İ`) qolmasligi tekshiriladi (URL, kod va asl xorijiy ismlar bundan mustasno).
   - **Tizimli javob**: Yangi lotin (`ö`, `ğ`, `ş`, `ç`) alifbosida qisqa hisobot beriladi.

---

## 3. Joriy holat (2026-11-20)

- **Jami `.po` fayllar**: `1855` ta
  - **100% tarjima qilingan**: `1209` ta
  - **Tarjima qilinmagan satrlari bor**: `646` ta
- **Jami xabarlar (satrlar)**:
  - Tarjima qilingan: **`86 095`** ta
  - Tarjima qilinmagan: **`134 123`** ta
  - Fuzzy (noaniq): **`0`** ta

### To‘liq yakunlangan asosiy bo‘limlar va dasturlar:
- Tizim sozlamalari (KCMs — 23 ta fayl)
- Tizim va ish stoli (`kwin.po`, `discover/*`, `plasma-nm/*`, `powerdevil`, `bluedevil`, `plasma-pa`, `plasma-systemmonitor`, `kdeconnect-kde`)
- Asosiy KDE ilovalari (`dolphin.po`, `konsole.po`, `ark.po`, `spectacle.po`, `gwenview.po`, `okular/*`, `kate` va plaginlari, `kio-extras`)
- Disk va tizim vositalari (`kpmcore`, `partitionmanager`, `ksystemlog`, `kcron`)
- `k3b` (`k3b.po`, `libk3b.po`, `libk3bdevice.po`, `kio_videodvd.po`)
- `kdenlive` — **100% yakunlangan**:
  - `kdenlive.po` (7113/7113)
  - `kdenlive._desktop_.po` (23/23)
  - `org.kde.kdenlive.appdata.po` (50/50)
  - `kdenlive._json_.po` (1/1)
  - `kdenlive_xml_mimetypes.po` (3/3)
- **2026-11-22 sessiyasida 100% yakunlanganlar**:
  - `kajongg/kajongg.po`, `kalzium/kalzium.po`, `kasts/kasts.po`, `kcachegrind/kcachegrind_qt.po`, `kdepim-addons/akonadimcpprotocol.po`, `kdepim-addons/messageviewer_text_calendar_plugin.po`, `kxmlgui/kxmlgui6.po`, `kio/kio6.po`, `kdesvn/kdesvn.po`, `kdev-valgrind/kdevvalgrind.po`, `kgeotag/kgeotag.po`, `kgoldrunner/kgoldrunner.po`, `kgpg/kgpg.po`, `kgraphviewer/kgraphviewer.po`, `kig/kig.po`, `klevernotes/klevernotes.po`.
- **Keyingi navbatdagi fayllar**:
  - `kmouth/kmouth.po`, `kmplot/kmplot.po`, `kmuddy/kmuddy.po`, `kmymoney/kmymoney.po`, `knights/knights.po`.

### Qolgan yirik fayllar (navbatdagilar):
- `digikam/digikam.po` (9251 ta)
- `krita/krita.po` (8633 ta)
- `kgeography/kgeography.po` (6536 ta)
- `labplot/labplot.po` (4066 ta)
- `gcompris/gcompris_qt.po` (4062 ta)
- `kmymoney/kmymoney.po` (3371 ta)
- `calligra/calligrasheets.po` (2870 ta)
- `marble/marble_qt.po` (2573 ta)
- `kunitconversion/kunitconversion6.po` (2434 ta)
- `skrooge/skrooge.po` (2358 ta)
- `amarok/amarok.po` (2123 ta)
- `kile/kile.po` (1961 ta)
- `ruqola/ruqola.po` (1914 ta)
- `kst-plot/kst_common.po` (1913 ta)
- `kleopatra/kleopatra.po` (1815 ta)
- `krusader/krusader.po` (1444 ta)
- `konversation/konversation.po` (1435 ta)

---

## 4. Kompilyatsiya va sinov kompyuteriga (`192.168.0.78`) o‘rnatish

Barcha `.po` fayllar `.mo` (va `*_qt.po` fayllar `/usr/lib/qt6/bin/lconvert` yordamida `.qm`) formatiga kompilyatsiya qilinadi.
`._desktop_.po`, `._json_.po`, `.appdata.po`, `.metainfo.po`, `_xml_mimetypes.po` fayllari `.mo`/`.qm` ga o‘tkazilmaydi.

1. Kompilyatsiya va arxivlash (Python skripti bilan `/tmp/uz_locale_build/LC_MESSAGES` ga yig‘ib, `/tmp/uz_locale_build.tar.gz` yaratiladi — oxirgi marta `1073` ta `.mo` va `59` ta `.qm` fayl yaratilgan).
2. `192.168.0.78` ga ko‘chirish va o‘rnatish:
   - Foydalanuvchi: `delionhp@192.168.0.78`
   - Maqsadli papka: `/usr/share/locale/uz/LC_MESSAGES/`
   ```bash
   scp /tmp/uz_locale_build.tar.gz delionhp@192.168.0.78:/tmp/uz_locale_build.tar.gz
   ssh -t delionhp@192.168.0.78 "sudo tar -xzf /tmp/uz_locale_build.tar.gz -C /usr/share/locale/uz/ && rm -f /tmp/uz_locale_build.tar.gz"
   ```

---

## 5. Yangi chatda (New Chat) ishni davom ettirish

Yangi chat ochganingizda quyidagi xabarni yozish kifoya:

> `/home/idiyevm/Documents/shablon/README.md` faylini o‘qi. Tarjima ishini davom ettiramiz — navbatdagi dastur/bo‘limni taklif qil va boshlaylik.
