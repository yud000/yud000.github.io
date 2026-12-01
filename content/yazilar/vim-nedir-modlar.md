+++
title = 'vim nedir, modlar neden var'
date = 2026-11-23T10:00:00+03:00
draft = false
tags = ['vim']
teaser = "Vim'in neden modlu çalıştığını anlarsanız geri kalanı daha kolay oturur."
+++

Vim, `vi` editörünün geliştirilmiş hali (Vi IMproved). Terminalde çalışır, fare gerektirmez. Başlangıçta herkesin takıldığı yer: açınca harflere basıyorsunuz ama yazı çıkmıyor.

## Neden böyle?

Kod yazarken zamanın büyük kısmı yeni karakter yazmakla değil, metnin içinde gezmek ve onu değiştirmekle geçer. Normal bir editörde bunun için `Ctrl` gibi tuşları basılı tutmanız gerekir. Vim ise harfleri komut olarak kullanır. Aynı harf hem yazılsın hem komut olsun denemez. Bu yüzden ikisi ayrı **modlara** bölünmüştür.

## Ana modlar

- **Normal mod:** Vim bu modda açılır. Tuşlar komuttur: gezinme, silme, kopyalama.
- **Insert mod:** Normal bir editör gibi yazı yazarsınız. `i` ile girilir, `Esc` ile Normal moda dönülür.
- **Visual mod:** Metni seçersiniz. `v` ile girilir.
- **Komut satırı modu:** `:` ile girilir. Kaydetmek ve çıkmak burada yapılır.

## Hayatta kalma komutları

- `i`: yazmaya başla
- `Esc`: Normal moda dön
- `:w`: kaydet
- `:q`: çık
- `:wq`: kaydet ve çık
- `:q!`: kaydetmeden çık
