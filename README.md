# Nüfus Sayımı Gelir Verisi (Census-Income KDD) ile Gelir Tahmini

> BIL545 · Veri Madenciliğinde İleri Konular · 2026–2027 Güz · Üsküdar Üniversitesi

## Grup

| Üye | Öğrenci no |
|---|---|
| Yusuf Ekrem Ünlü | 254329042 |
| Ahmet Akkuş | 254329037 |
| Ahmet Doğukan Solak | 254329034 |

- **Grup adı:** GelirAnaliz
- **İletişim sorumlusu:** Yusuf Ekrem Ünlü, yusufekrem.unlu@st.uskudar.edu.tr
- **Grup tipi:** 1–3 kişi

## Sunum videosu

- **Proje 1:** https://drive.google.com/file/d/1_9ETFm3zicGkpEAZ0T7d4KAgpOGaNRJl/view?usp=sharing

## Soru

16 yaş ve üstü bir kişinin yıllık gelirinin 50 bin doları aşıp aşmadığını anket bilgilerinden ne kadar güvenilir tahmin edebiliriz? Bu tahmin, gelir beyanı olmayan kişiler için destek ya da inceleme önceliği belirleyen bir kamu kurumunun kararına girdi olabilir.

## Veri

| | |
|---|---|
| **Veri kümesi** | Census-Income (KDD) |
| **Kaynak** | https://archive.ics.uci.edu/dataset/117/census+income+kdd |
| **Lisans** | CC BY 4.0 |
| **Boyut** | 199.523 (eğitim) + 99.762 (test) satır × 42 sütun |
| **Hedef değişken** | `income`: yıllık gelir 50.000 $ üstünde mi (ikili) |

**Verinin indirilmesi:** Veri bu depoda yoktur. Defterin "Veri" hücresi `census+income+kdd.zip` dosyasını UCI'den indirir, açar ve `census-income.data` ile `census-income.test` dosyalarını okur. Ek bir adım gerekmez.

## Depo yapısı

```
.
├── README.md
├── proje1/
│   └── BIL545_Proje1_GelirAnaliz.ipynb
└── proje2/
    └── BIL545_Proje2_GelirAnaliz.ipynb
```

## Çalıştırma

1. Defteri Colab'da açın: https://colab.research.google.com/github/yusufekrembm/Census-Income-KDD/blob/main/proje1/BIL545_Proje1_GelirAnaliz.ipynb
2. Veri ilk hücrelerde otomatik indirilir.
3. **Çalışma Zamanı → Tümünü çalıştır.** Kütüphane sürümleri defterin ilk hücresinde yazdırılır. Bütün defter yaklaşık 10–15 dakika sürer; en uzun hücre 2.1.

## Sonuç özeti

### Proje 1 (vize)
- **Baseline:** Dummy (prior); AP 0,083 ± 0,000, ROC-AUC 0,500
- **En iyi model:** Gradyan artırma (HistGradientBoosting); AP 0,638 ± 0,019 (5×5 ÇD). Ayrı test dosyasında: AP 0,644 ± 0,005, ROC-AUC 0,929 ± 0,001
- **Sızıntı deneyi:** Azınlık sınıfı ÇD'den önce çoğaltılınca AP 0,920 (LR) ve 0,943 (ağaç); doğru kurulumda 0,592 ve 0,281. Ön işlemenin bütün veride yapılması tek başına küçük ama hep aynı yönde bir şişme yaratıyor (LR 0,594 → 0,601).
- **Önemli bulgular:**
  - 16 yaş altında hiç >50K yok; kapsamı 16+ ile sınırladık. `instance_weight`, `year` ve `tax_filer_stat` modele girmedi.
  - Gradyan artırma ile rastgele orman arasındaki AP farkı 5×2 ÇD t-testinde anlamlı değil (p = 0,32). 0,5 eşiğindeki kararlarda ise McNemar'a göre gradyan artırma anlamlı biçimde daha iyi.
  - Simpson paradoksu: Toplamda devlet çalışanlarının >50K oranı özel sektörden yüksek. Ama 5 eğitim grubunun 4'ünde özel sektör daha yüksek; fark grupların eğitim dağılımından geliyor.

### Proje 2 (final)
- **Proje 1'den düzeltilenler:**
- **Bölüm bulguları:**
- **Sınırlılıklar:**

## Katkı beyanı

| Üye | Çalıştığı alt başlıklar ve işler | Sunumda anlattığı alt başlık |
|---|---|---|
| Yusuf Ekrem Ünlü | Hazırlık ve veri indirme hücresi; 1.1 veri künyesi; 1.2 keşifsel analiz ve şüpheli öznitelikler; 1.3 eksiklik analizi (MCAR/MAR, add_indicator); 1.4 kategorik kodlama (sahte kimlik deneyi dahil); 1.5 sızıntı deneyi; Kaufman okuma notu; README (kod, analiz, yorum) | 1.2, 1.3, 1.5 |
| Ahmet Akkuş | 1.6 baseline ve duyarlılık analizi; 1.7 Weka ZeroR/J48 ve Python karşılaştırması; 2.1 model karşılaştırması; 2.2 karar ağacının yorumu; 2.3 iç içe ÇD ile iyimser yanlılık; Dietterich okuma notu (kod, Weka çalıştırma, yorum) | 1.7, 2.1, 2.3 |
| Ahmet Doğukan Solak | 2.4 5×2 ÇD t-testi ve McNemar; 2.5 son model ve kayıt; 3.1 veri küpü ve Simpson paradoksu; 3.2–3.3 ayrıklaştırma ve birliktelik kuralları; 3.4 Weka Apriori; Wu vd. okuma notu; varsayım defteri (kod, Weka çalıştırma, yorum) | 2.4, 3.1, 3.3 |

## Yapay zekâ beyanı

Claude (Anthropic) aracını yönergeyi özetlemek, kod iskeletini hazırlamak ve yorum taslakları yazmak için kullandık. Kodları kendimiz çalıştırdık, sonuçları ve yorumları kontrol edip düzenledik; Weka kontrollerini kendimiz yaptık.

## Kaynaklar

- Census-Income (KDD) [Dataset]. (2000). UCI Machine Learning Repository. https://doi.org/10.24432/C5N30T
- Kaufman, S., Rosset, S., Perlich, C. ve Stitelman, O. (2012). Leakage in data mining. *ACM TKDD*, 6(4).
- Dietterich, T. G. (1998). Approximate statistical tests for comparing supervised classification learning algorithms. *Neural Computation*, 10(7).
- Wu, T., Chen, Y. ve Han, J. (2010). Re-examination of interestingness measures in pattern mining. *DMKD*, 21(3).
