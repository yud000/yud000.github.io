+++
title = 'vim: hareket ve operatörler'
date = 2026-11-28T10:00:00+03:00
draft = false
tags = ['vim']
teaser = "Vim komutlarını ezberlemek yerine birleştirmeyi öğrenmek."
+++

Vim'in komutları ezberlenecek uzun bir liste gibi görünür. Aslında küçük bir dilbilgisi var: **operatör + hareket**. Operatör ne yapılacağını, hareket nerede yapılacağını söyler. Az sayıda parçayı öğrenip hepsini birleştirebilirsiniz.

## Hareketler

- `h` `j` `k` `l`: sol, aşağı, yukarı, sağ
- `w`: sonraki kelimenin başı
- `b`: önceki kelimenin başı
- `0`: satırın başı
- `$`: satırın sonu
- `gg`: dosyanın başı
- `G`: dosyanın sonu

## Operatörler

- `d`: sil
- `c`: sil ve Insert moda geç (değiştir)
- `y`: kopyala

## Birleştirmek

- `dw`: bir kelime sil
- `d$`: imleçten satır sonuna kadar sil
- `cw`: kelimeyi değiştir
- `yy`, `dd`: operatör iki kere yazılırsa tüm satıra uygulanır
- `3dd`: önüne sayı koyarsanız tekrar eder, burada üç satır siler

Üç operatör ve on hareket öğrenmek, otuz ayrı komut ezberlemekten daha az iş. Yeni bir hareket öğrendiğinizde mevcut operatörlerin hepsiyle çalışır.
