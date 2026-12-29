+++
title = 'vim nedir ve ne işe yarar'
date = 2026-11-23T10:00:00+03:00
draft = false
tags = ['vim']
teaser = "Vim esasında fare kullanımıyla uğraşmaya gerek kalmadan düzenlemeler yapılabilen bir metin editörüdür"
+++


## Neden böyle?

Bilgisayar başındaysanız mutlaka metin editörlerinde yazılar yazmşısınızdır. Bunu yaparken belki farkettiğiniz üzere uzun uzadıysa metinler yazarken zamanın büyük bir kısmının metni yazmak kadar onun içinde gezinmek, bir yerleri seçip düzeltmek, veya silip yer değiştirmekle geçtiğini deneyimlemişsinizdir -özelikle kod yazımlarında-.    

İşte vim'de -daha doğrusu atası olan 'vi'- burada devreye girmiş, ve bu zaman alıcı işleri klayveden ayrılmadan yapmak adına geliştirilmiştir.  

## Ana modlar

Vim'de çoğu harf, moduna bağlı olarak birden fazla işleve karşılık gelir. Kimi zaman siler, düzenler, yer değiştirir: Örneğin modlardan biri olan insert'deyken klavyedeki her tuş olduğu gibi ekrana yazdırılır. C yazarsanız ekrana C basılır. Fakat aynı tuşa `normal` modda basarsanız satır boyunca imleçten sonraki tüm karakterleri silip sizi insert moduna sokarak orayı düzenlemeinzi sağlar.

- **Normal mod:** Vim bu modda açılır. Tuşlar komuttur: gezinme, silme, kopyalama.
- **Insert mod:** Normal bir editör gibi yazı yazarsınız. `i` ile girilir, `Esc` ile Normal moda dönülür.
- **Visual mod:** Metni seçersiniz. `v` ile girilir.
- **Komut satırı modu:** `:` ile girilir. 

## Bilmeden rahat edilmeyecek komutlar

- `h/j/k/l` : sırasıyla imleci sola/aşağıya/yukarıya/sağa götür
- `i` : imcelin olduğu yerden insert moda geçip yazdır
- `Esc`/`Ctrl+C/Ctrl+[` : Normal moda dön
- `:w` : kaydet
- `:q` : çık
- `:wq` : kaydet ve çık
- `:x` : kaydet ve çık
- `:q!` : kaydetmeden çık
