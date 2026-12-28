# Mevzuat paketi

Resmî oran, had ve endekslerin imzalı paketi. Programlar `paket.json` dosyasını günde bir kez okur.

- Yalnızca resmen yayımlanan değerler yer alır; tahmin ve taslak yer almaz. Her değerin yanında dayanağı, bağlantısı ve geçerlilik günü yazar.
- `content` alanı base64 biçiminde JSON, `signature` alanı bu içeriğin Ed25519 imzasıdır. İmzası doğrulanmayan paket kullanılmaz.
- Yayımlanmış değer değişmez; düzeltme, daha yüksek numarayla yanına eklenir.
- Kaynaklar: Resmî Gazete, TÜİK, TCMB, Hazine ve Maliye Bakanlığı, GİB.

Açık anahtar (`2026-1`):

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAOpxv473TIhTh4Isj3ffcMF0cdW9/frX21ys2+oNlCBw=
-----END PUBLIC KEY-----
```
