# KDE Plasma — Özbekça mahalliylaştiriş (l10n)

Uşbu repozitoriy **KDE Plasma** iş stoli muhiti va uning dasturlarini **özbek tiliga** (yangi lotin alifbosi asosida) tarjima qiliş loyihasidir. Loyiha oçiq manbali bölib, barça köngilli tarjimon va dasturçilar uçun oçiq!

---

## 📁 Repozitoriy tuzilişi

* **`uz/trunk6/messages/`** — KDE tarjimalari (`.po`).
* **`qt6-uz/`** — Qt 6 tarjimalari (`.ts`).
* **`Template Özbekça luğat/`** — tarjima qilinişi kerak bölgan tayyor `.po` va `.pot` şablon fayllari jildi.
* **`kde-uz.lokalize`** — **Lokalize** dasturi uçun tayyor loyiha sozlamalari fayli.
* **`terms.tbx`** — atamalar bir xilligini saqlaş uçun umumiy glossariy (luğat) bazasi.

---

## ⚠️ Muhim eslatma (Diqqat bilan öqing!)

**`Template Özbekça luğat`** jildida tayyor tarjima şablonlari mavjud, biroq ularni **100% töğri deb bölmaydi**.

* Şablonlardan matnni nusxalaşda (**Copy / Paste**) juda ehtiyot böling!
* Har bir satrni manba matn (inglizça) bilan soliştirib, maʼno jihatidan töğriligini, şuningdek, maxsus belgilar (`%1`, `%s`, `&`, HTML teglar) joyida ekanligini tekşiring.
* Avtomatik yoki xato tarjimalarni şundayligiça qoldirmang.

---

## ✍️ Alifbo va imlo qoidalari

Loyihadagi barça tarjimalar **yangi özbek lotin alifbosi** qoidalariga qatʼiy amal qilgan holda yozilişi şart:

| Eski yozuv | Yangi alifbo | Misol |
| :---: | :---: | :--- |
| **O‘ / O'** | **Ö / ö** | *Özbekça, öçiriş, bölma* |
| **G‘ / G'** | **Ğ / ğ** | *Töğri, luğat, yoğdu* |
| **Sh / sh** | **Ş / ş** | *Şablon, qöşiş, iş stoli* |
| **Ch / ch** | **Ç / ç** | *Oçıq, tarjimonlar uçun* |
| **’** (tutuq belgisi) | **ʼ** | *Maʼlumot, sunʼiy* |

---

## 🤝 Loyihaga qanday hissa qöşiş mumkin?

Köngilli sifatida tarjima jarayoniga qöşiliş uçun quyidagi qadamlarni bajaring:

1. Omborni kompyuteringizga yuklab oling.

   ```bash
   git clone https://github.com/idiyevmh-cpu/kde-uz.git
   cd kde-uz
   ```

   Pull request yubormoqçi bölsangiz, GitHub’da **Fork** tugmasini bosing va buyruqdagi URL’ni öz forkingiz manziliga almaştiring.

2. `kde-uz.lokalize` faylini Lokalize’da oçing. Asl `.pot` şablonlari kerak bölsa, [KDE’ning trunk6 şablonlari](https://websvn.kde.org/trunk/l10n-kf6/templates/) içidagi `messages` jildini `l10n-templates/trunk6/messages/` manziliga joylang.
3. Tarjimani tekşirib, öz forkingizga yuboring va pull request oçing.

[KDE’ning rasmiy özbekça tarjimalari](https://invent.kde.org/localization/l10n-uz/-/tree/master/trunk6/messages)
