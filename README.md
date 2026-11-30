# UzPunct 🇺🇿

**O'zbek tilida tinish belgilari va katta harflarni avtomatik tiklash modeli**

*Automatic punctuation and capitalization restoration for Uzbek (Latin script).*

> 🚧 Loyiha ishlab chiqilmoqda (work in progress)

---

## Muammo

Nutqni matnga aylantirish (ASR) tizimlari, Telegram botlar va avtomatik subtitrlar ko'pincha tinish belgisiz va faqat kichik harflarda matn chiqaradi. Bunday matnni o'qish qiyin, uni boshqa NLP modellariga (tarjima, qisqartirish, tahlil) berish ham sifatni pasaytiradi.

## Yechim

Tinish belgisiz matnni qabul qilib, kerakli joylarga tinish belgilarini qo'yadigan va katta harflarni tiklaydigan model.

| Kirish | Chiqish |
|---|---|
| `salom qalaysan men toshkentdan keldim` | `Salom, qalaysan? Men Toshkentdan keldim.` |

## Usul

- **Vazifa turi:** token classification (har bir so'z uchun bashorat)
- **Har bir so'z uchun 2 ta bashorat:**
  1. So'zdan keyin keladigan belgi: `O` (hech narsa) / `COMMA` / `PERIOD` / `QUESTION`
  2. So'zning yozilishi: `lower` / `Capital` / `UPPER`
- **Asos model:** [`FacebookAI/xlm-roberta-base`](https://huggingface.co/FacebookAI/xlm-roberta-base)

## Ma'lumotlar

- **Dataset:** [`MLDataScientist/Uzbek_news_dataset`](https://huggingface.co/datasets/MLDataScientist/Uzbek_news_dataset) (CC-BY-4.0)
- 512 750 ta yangilik maqolasi, taxminan 120 million so'z, lotin yozuvida
- **Self-supervised yondashuv:** matnlardan tinish belgilari va katta harflar olib tashlanadi, model ularni qayta tiklashni o'rganadi. Qo'lda belgilash shart emas.

## Texnologiyalar

Python · Hugging Face Transformers & Datasets · PyTorch · scikit-learn · pandas · Google Colab (T4 GPU) · Gradio

## Loyiha tuzilishi

```
uzpunct/
├── notebooks/   # EDA va o'qitish notebook'lari
├── src/         # ma'lumotni tayyorlash, o'qitish, inference kodlari
├── app/         # Gradio demo
└── data/        # lokal ma'lumotlar (git'ga yuklanmaydi)
```

## Yo'l xaritasi (Roadmap)

- [ ] 1. Datani yuklash va o'rganish (EDA)
- [ ] 2. Tozalash: apostroflarni bir xil ko'rinishga keltirish, havola va reklama qatorlarini olib tashlash, gaplarga bo'lish
- [ ] 3. Har bir so'z uchun label yasash
- [ ] 4. Tokenizatsiya va label'larni sub-token'larga moslashtirish
- [ ] 5. Modelni o'qitish
- [ ] 6. Baholash: Precision / Recall / F1 (har bir sinf uchun), confusion matrix
- [ ] 7. Bashoratlardan matnni qayta yig'uvchi funksiya
- [ ] 8. Hugging Face Hub'ga joylash, model card yozish
- [ ] 9. Gradio demo (Hugging Face Space)

## Natijalar

*Model o'qitilgandan keyin shu yerga qo'shiladi.*

## Qo'llanilish sohalari

- O'zbek tilidagi ASR modellari chiqishini tozalash
- Subtitr, intervyu va podkast transkriptlarini tartibga keltirish
- Chatbot va Telegram bot matnlarini qayta ishlash
- Boshqa NLP vazifalari uchun matnni oldindan tayyorlash

## Manbalar

Dataset asosi quyidagi ishga tayanadi:

```bibtex
@proceedings{kuriyozov_elmurod_2023_7677431,
  title     = {Text classification dataset and analysis for Uzbek language},
  author    = {Kuriyozov, Elmurod and Salaev, Ulugbek and Matlatipov, Sanatbek and Matlatipov, Gayrat},
  year      = 2023,
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.7677431}
}
```

## Litsenziya

Kod: [MIT](LICENSE). Dataset: CC-BY-4.0 (muallif: MLDataScientist).
