# OpenMP Mini Görev — Ortalama ve En Büyük Değer

Bilgisayar Mühendisliğinde Özel Konular Laboratuvarı, "C ve OpenMP ile Paralel Programlamaya Giriş" deneyi, Adım 8.

`10_mini_gorev.c` dosyasındaki seri döngü tek bir OpenMP yönergesiyle paralelleştirildi:

```c
#pragma omp parallel for reduction(+:toplam) reduction(max:enb)
for (long i = 0; i < N; i++) {
    toplam += a[i];
    if (a[i] > enb) enb = a[i];
}
```

- `toplam` → `reduction(+)`: her thread kısmi toplamını özel kopyasında biriktirir, sonda toplanır.
- `enb` → `reduction(max)`: her thread kendi en büyüğünü bulur, sonda en büyükler karşılaştırılır.

## Derleme ve çalıştırma

```bash
gcc -O2 -fopenmp 10_mini_gorev.c -o mini_gorev
for p in 1 2 4 8; do OMP_NUM_THREADS=$p ./mini_gorev; done
```

## Sonuçlar

Intel Core i5-12450H (4P + 4E, 12 mantıksal işlemci), WSL2 + Ubuntu 26.04, GCC 15.2, güç planı "Yüksek performans" (şarjda), `OMP_PROC_BIND=close OMP_PLACES=cores`. 3 çalıştırmanın en iyisi.

| p (thread) | Süre (s) | Hızlanma |
|---:|---:|---:|
| 1 | 0,0656 | 1,00 |
| 2 | 0,0351 | 1,87 |
| 4 | 0,0228 | 2,88 |
| 8 | 0,0254 | 2,58 |

Tüm thread sayılarında `ortalama = 49.950000`, `enbuyuk = 99.9`: seri sürümle aynı.
Hızlanmanın ~2,9× ile sınırlı kalması (8 thread'de 4'ten bile yavaş), işin bellek-sınırlı olmasından kaynaklanır (400 MB dizi, eleman başına 1 toplama + 1 karşılaştırma).
Ortalamanın son basamakları (`%.15f` ile bakıldığında) thread sayısına göre ~10⁻¹⁴ düzeyinde değişebilir: kayan nokta toplaması birleşmeli olmadığından birleştirme sırası yuvarlamayı etkiler; bu bir hata değildir.
