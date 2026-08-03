# Xavfsizmi — landing

[@XavfsizmiBot](https://t.me/XavfsizmiBot) uchun landing sahifa.

- `index.html` — asosiy sahifa (scroll-hikoya: soxta xabar → tahlil → hukm)
- `demo.html` — muqobil variant, brauzerda ishlaydigan demo-tekshiruv bilan
- `.nojekyll` — GitHub Pages Jekyll'ni o'tkazib yuborsin (fayllar shundayligicha berilsin)

## GitHub Pages'ga qo'yish

```bash
cd ~/xavfsizmi-landing/site
git init -b main
git add -A
git commit -m "Xavfsizmi landing"
gh repo create xavfsizmi-landing --public --source=. --push
```

Keyin repoda **Settings → Pages → Source: Deploy from a branch → main / (root)**.

Bir necha daqiqadan so'ng sahifa shu manzilda ochiladi:
`https://<github-username>.github.io/xavfsizmi-landing/`

## Sahifani qayerga havola qilish

Landing faqat odam bor joydan havola qilinsa ish beradi:

1. **Bot `/start` xabari** — yangi foydalanuvchi hozir kontekstsiz keladi
2. **Kanal tavsifi va pinlangan post** — `Matirzayev Sanjar | CyberBlog`
3. **Bot profili** — BotFather → Edit Bot → Edit Description

## Bot manzilini o'zgartirish

`index.html` da havola uch joyda uchraydi (tugma, eyebrow, futer).
`demo.html` da esa bitta JS konstantasi boshqaradi:

```js
const BOT = "XavfsizmiBot";
```

## Eslatma

Ikkala sahifadagi tekshiruv animatsiyasi — ko'rgazmali demo, real skanerlash emas.
`demo.html` buni sahifada ochiq yozadi; `index.html` ga ham shunday izoh qo'shish
tavsiya etiladi, chunki u aniq raqamlar ko'rsatadi ("94 antivirusdan 7 tasi").
