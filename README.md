# Şantiyede Baret (KKD) Uyum Kontrolü

DL501 Uygulamalı Derin Öğrenme – Dönem Projesi (Konu 3)
Berkay Şahin (24lemu046), Hazar Emre Oral (24lemu021) · İstanbul Ticaret Üniversitesi, Endüstri Mühendisliği

Şantiye fotoğraflarından kırpılan baş görüntülerini **baretli / baretsiz** olarak sınıflandırır.
Kaçırılan bir baretsiz çalışan iş kazası riski olduğu için asıl ölçüt doğruluk değil,
**baretsiz sınıfının duyarlılığıdır (recall)**.

## Karşılaştırılan yöntemler

| Yöntem | Açıklama |
|---|---|
| Küçük CNN (temel model) | Sıfırdan eğitilen 3 evrişim bloklu ağ |
| ResNet18 | ImageNet ön-eğitimli, transfer öğrenme (ince ayar) |
| ResNet18 + ağırlıklı kayıp | Sınıf dengesizliğine karşı ağırlıklı çapraz entropi |
| MobileNetV2 + ağırlıklı kayıp | Daha hafif ön-eğitimli model |
| CLIP (eğitimsiz) | `openai/clip-vit-base-patch32`, hiç eğitim yapmadan metin istemleriyle |

Bütün yöntemler aynı test setinde karşılaştırılır. Karar eşiği, kaçırmanın yanlış alarmdan
10 kat maliyetli olduğu varsayımıyla doğrulama setinde seçilir.

## Sonuçlar

Test seti: 732 fotoğraf, 3.048 baş (721 baretsiz). Ölçütler baretsiz sınıfı içindir; eşikler doğrulama setinde
10 × kaçırılan + 1 × yanlış alarm maliyetini en aza indirecek şekilde seçilmiştir.

| Model | Eşik | Duyarlılık | Kesinlik | F1 | Kaçırılan | Yanlış alarm |
|---|---|---|---|---|---|---|
| Küçük CNN (temel) | 0,50 | %93,2 | %89,5 | %91,3 | 49 | 79 |
| Küçük CNN (temel) | 0,19 | %96,9 | %79,3 | %87,2 | 22 | 183 |
| ResNet18 | 0,50 | %97,4 | %94,9 | %96,1 | 19 | 38 |
| **ResNet18** | **0,04** | **%99,4** | **%89,7** | **%94,3** | **4** | **82** |
| ResNet18 + ağırlıklı kayıp | 0,50 | %97,1 | %96,3 | %96,7 | 21 | 27 |
| ResNet18 + ağırlıklı kayıp | 0,06 | %99,2 | %90,4 | %94,6 | 6 | 76 |
| MobileNetV2 + ağırlıklı kayıp | 0,50 | %96,3 | %96,4 | %96,3 | 27 | 26 |
| MobileNetV2 + ağırlıklı kayıp | 0,04 | %98,9 | %90,4 | %94,4 | 8 | 76 |
| CLIP (eğitimsiz) | 0,50 | %96,8 | %58,1 | %72,6 | 23 | 504 |
| CLIP (eğitimsiz) | 0,57 | %95,0 | %62,3 | %75,2 | 36 | 415 |

Bu sayılar Colab T4 GPU'da tek bir çalıştırmanın çıktısıdır (`sonuclar/sonuclar.json`). GPU'daki rastgelelik
nedeniyle yeniden çalıştırmada birkaç örneklik farklar görülebilir. Ayrıntılı yorum ve hata analizi teknik rapordadır.

## Çalıştırma (Google Colab, önerilen)

1. `baret_kkd.ipynb` dosyasını Colab'da açın
   (GitHub'da dosyaya girip adresin başındaki `github.com` yerine `colab.research.google.com/github` yazabilirsiniz).
2. **Çalışma zamanı → Çalışma zamanı türünü değiştir → T4 GPU** seçin.
3. **Çalışma zamanı → Tümünü çalıştır**.

Defter veriyi kendisi indirir (Kaggle hesabı gerekmez), kafaları kırpar, bütün modelleri eğitir ve
sonuçları üretir. T4 GPU ile yaklaşık 20-30 dakika sürer. Sonunda `sonuclar.zip` indirilir.

## Çalıştırma (kendi bilgisayarınızda)

```bash
pip install -r requirements.txt
jupyter notebook baret_kkd.ipynb
```

GPU yoksa eğitim uzun sürer.

## Depo yapısı

```
baret_kkd.ipynb     Projenin tamamı: veri hazırlığı, modeller, değerlendirme, hata analizi
requirements.txt    Gerekli paketler
sonuclar/           Defterin ürettiği tablo ve grafikler
  sonuc_tablosu.csv, sonuclar.json
  sinif_dagilimi.png, ornek_kirpimlar.png, kayip_egrileri.png,
  karisiklik_matrisleri.png, pr_egrisi.png, esik_maliyet.png,
  boyuta_gore_duyarlilik.png, hatalar_kacirilan.png, hatalar_yanlis_alarm.png
```

## Veri

[Hard Hat Detection](https://www.kaggle.com/datasets/andrewmvd/hard-hat-detection) (Kaggle, CC0):
yaklaşık 5.000 fotoğraf; `helmet` (baretli baş), `head` (baretsiz baş) ve `person` kutuları.
`helmet` ve `head` kutuları 96×96 kırpılır, 16 pikselden küçük kutular atılır.
Eğitim / doğrulama / test ayrımı (%70 / %15 / %15) **orijinal fotoğraflara göre** yapılır;
böylece aynı sahnenin kafaları hem eğitimde hem testte yer almaz.

## Yapay zekâ araçlarının kullanımı

Defterdeki kodun yazımında, README'nin ve raporun hazırlanmasında Claude (Anthropic) kullanılmıştır.
Deneyler tarafımızdan Colab'da çalıştırılmış, sonuçlar ve hata örnekleri tarafımızdan incelenmiştir.
