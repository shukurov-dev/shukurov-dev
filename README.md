![Rustam Shukurov](./header.svg)

**🇺🇿 O‘zbekcha** · [🇬🇧 English](./README.en.md)

## Tarmoq boshqaruvi va IT yordami

Tarmoqdagi ulanish muammolarini aniqlayman, Windows kompyuterlarini sozlayman va takroriy ishlarni avtomatlashtiraman. Amaliyot davomida **Uztelecom**da tarmoq ulanishlarini tekshirdim, **IT TIME AKADEMIYA**da esa dasturiy nosozliklarni aniqladim.

### Amaliyot

| Tashkilot va davr | Vazifalarim |
| --- | --- |
| **IT TIME AKADEMIYA** · Toshkent<br>2026-yil fevral–aprel | IT amaliyotchisi sifatida kompyuterlarni sozladim va dasturiy ta’minotdagi nosozliklarni aniqladim. |
| **Uztelecom** · Samarqand<br>2025-yil iyul–avgust | Tarmoq administratori amaliyotchisi sifatida tarmoqni sozlash va ulanish muammolarini aniqlashda qatnashdim. |

### Amaliy misol · Windows’da tarmoq diagnostikasi

**Kompyuter Wi-Fi’ga ulangan, lekin saytlar ochilmayapti.** Avval shu tarmoqdagi boshqa qurilmalarda ham muammo bor-yo‘qligini tekshiraman.

<details>
<summary>Muammo sababini qanday aniqlayman?</summary>

1. `ipconfig /all` buyrug‘i orqali faol adapterning IPv4 manzili, tarmoq niqobi, asosiy shlyuzi va DNS serverlarini tekshiraman.
2. Agar DHCP yoqilgan kompyuter o‘ziga `169.254.x.x` manzilini bergan bo‘lsa, DHCP serveri bilan aloqani tekshiraman va `ipconfig /renew` orqali qayta manzil so‘rayman.
3. Sozlamalar to‘g‘ri bo‘lsa, avval shlyuzga, keyin tashqi IP manzilga `ping` yuboraman. Ayrim qurilmalar ICMP so‘rovlarini bloklaydi, shuning uchun javob kelmasa, qo‘shimcha tekshiruv o‘tkazaman.
4. Tashqi IP manzildan javob kelsa, `nslookup example.com` orqali DNS domen nomini IP manzilga aylantira olayotganini tekshiraman. Muammo bartaraf etilgach, avval ochilmagan saytni qayta ochib ko‘raman.

</details>

### Loyiha · Telegram orqali video yuboruvchi bot

**JavaScript**da foydalanuvchi kiritgan kodga mos videoni yuboradigan bot yaratdim. Uni **Cloudflare Workers**’ga joyladim. Har bir kod va unga mos Telegram video identifikatorini **Workers KV**’da saqlayman. Xato kod kiritish urinishlarini chekladim va administrator uchun barcha obunachilarga xabar yuborish funksiyasini qo‘shdim.

### Texnik ko‘nikmalar

- **Tarmoqlar** — IP manzillash, marshrutizator va kommutatorlarni sozlash, Wireshark
- **Dasturlash** — Dart, Flutter, JavaScript, Python, C++, C#
- **Ma’lumotlar bazalari** — MySQL, PostgreSQL
- **Versiyalarni boshqarish** — Git, GitHub
- **Multimedia va dizayn** — Unity, Figma

### Ta’lim

**Muhammad al-Xorazmiy nomidagi Toshkent axborot texnologiyalari universiteti**  
Kompyuter injiniringi fakulteti, Multimedia texnologiyalari yo‘nalishi · Bakalavr · 2022–2026

Tarmoq administratorligi kursi · 2025-yil aprel
