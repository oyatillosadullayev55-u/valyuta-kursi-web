# Valyuta kursi — veb-sayt

O'zbekiston Markaziy bankining rasmiy kurslari va konvertor. Bitta statik
`index.html`, hech qanday build talab qilinmaydi.

Sayt: https://oyatillosadullayev55-u.github.io/valyuta-kursi-web/

Kurslar to'g'ridan-to'g'ri brauzerdan [cbu.uz](https://cbu.uz/uz/arkhiv-kursov-valyut/json/)
API'sidan olinadi va har 5 daqiqada yangilanadi.

Mahalliy ko'rish:

```bash
python -m http.server 8000
```

Mobil ilova (Flutter): https://github.com/oyatillosadullayev55-u/valyuta-kursi-app
