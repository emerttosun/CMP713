# Kendini sınama: 6 soru ve cevap anahtarı

Önce cevaplara bakmadan kendin dene, sonra karşılaştır. Her cevapta önce "**Kısaca**" kısmı var, onu söyleyebiliyorsan temel tamam demektir.

## Sorular
1. `wind_ms` için neden düz lm yetmedi? Aynı gün düzeltmesi ne yapıyor?
2. gen_temp'te neden tek tek günleri değil 7 günlük blokları gizledik?
3. `pmax(tahmin, 9)` neden 9? Bunu 8 ile nasıl test ettik?
4. Neden rastgele bölmedik? Atılan 84 satır ne işe yarıyor?
5. STL'de kalıntının ACF'sinde lag 12'nin negatif çıkması ne anlama geliyor?
6. Korelasyon tüm veride −0,37, her model içinde +0,65 ve +0,67. Neden ters dönüyor?

---

## Cevap anahtarı

### 1. `wind_ms` için neden düz lm yetmedi? Aynı gün düzeltmesi ne yapıyor?

**Kısaca:** Aynı gün bütün türbinler aynı rüzgârı görüyor. lm'in o günkü hatası da bütün türbinlerde benzer çıkıyor. Bu hatayı diğer türbinlerden öğrenip tahmine ekliyoruz.

**Detay:**
- lm, rüzgârı aynı satırdaki diğer sütunlardan tahmin ediyor: enerji, rotor hızı vb. RMSE 0,56 çıktı. Median 2,07 verdiği için bu zaten iyi bir sonuç.
- Ama lm her satıra tek başına bakıyor ve "bugün bütün çiftlikte rüzgâr ne kadardı" bilgisini kullanmıyor.
- **Artık (residual)** = gerçek değer − tahmin. Bir türbinin rüzgârı eksikse, aynı gün rüzgârı bilinen diğer türbinlerin artıklarının ortalamasını alıp bu türbinin tahminine ekliyoruz. Mesela o gün lm bütün türbinlerde rüzgârı 1 m/s düşük tahmin ettiyse, eksik türbinin tahminini de 1 m/s yukarı çekiyoruz.
- Sonuçta RMSE **0,56'dan 0,34'e** düştü.
- Bu yöntem burada işe yarıyor, çünkü eksikler MCAR (her ayda %5 civarı). Bu yüzden bir günde neredeyse her zaman rüzgârı bilinen başka türbinler var.

### 2. gen_temp'te neden tek tek günleri değil 7 günlük blokları gizledik?

**Kısaca:** Test, gerçek eksiklere benzemeli. Gerçek eksikler günler boyu süren bloklar hâlinde geliyor.

**Detay:**
- gen_temp eksikleri MAR: soğuk günlerde ortaya çıkıyor (dış hava 6,9 °C, dolu günlerde 15,4 °C). Ocak'ta %22, Haziran'da %0. Sensör birkaç gün üst üste susuyor.
- Yöntemimiz artığı zamana göre enterpole ediyor: eksik günün iki yanındaki bilinen günlerin artıkları arasına düz bir çizgi çekiyor (`approx`).
- Tek tek gün gizleseydik, gizlenen günün dünü ve yarını hep bilinir olurdu. Enterpolasyon çok kolay olur ve yöntem olduğundan iyi görünürdü. Daha önce denediğimizde tek gün gizleyince RMSE yaklaşık **0,54**, blok gizleyince yaklaşık **0,9** çıkmıştı.
- Gerçekte eksik bir bloğun ortasındaki gün, bilinen komşusundan 3–4 gün uzakta. Dürüst bir test için bunu taklit ettik: 150 rastgele başlangıç × 7 gün. Çakışan günleri `unique` ile bir kez saydık, sadece gerçekten bilinen değerleri gizledik.
- Sonuçlar: seçilen yöntem **0,90**, sadece regresyon 1,22, kNN 1,84, median 7,00.

### 3. `pmax(tahmin, 9)` neden 9? Bunu 8 ile nasıl test ettik?

**Kısaca:** Sensör en fazla 9 ölçebiliyor. Eksik değerlerin gerçeği 9'un üstünde, bu yüzden 9'dan küçük bir tahmin kesinlikle yanlış olur.

**Detay:**
- **Kanıtlar:**
  - Sözlükte sensör aralığı 0–9 mm/s yazıyor.
  - Gözlenen en büyük değer tam 9.
  - Eksikler yüksek üretim günlerinde çıkıyor (40 MWh, dolu günlerde 18 MWh).

  Yani titreşim sınırı aşınca değer kaydedilmiyor. Bu **MNAR**: eksik olma nedeni değerin kendisi.
- lm, 9'la kesilmiş veriden öğreniyor. Bu yüzden yüksek değerleri olduğundan **düşük** tahmin ediyor. `pmax(tahmin, 9)` şunu yapıyor: tahmin 9'dan küçükse 9 yazıyor, büyükse olduğu gibi bırakıyor.
- **Test sorunu:** 9'un üstündeki gerçek değerleri hiç görmüyoruz, yani karşılaştıracak bir doğru cevap yok.
- **Çözüm, simülasyon:** "Sensör 8'de kesilseydi ne olurdu?" diye sorduk. 8'in üstündeki bilinen değerleri gizledik, artık gerçeklerini biliyoruz. Kalan veriyle lm kurup tahmin ettik:
  - düz lm: **0,90**
  - `pmax(tahmin, 8)`: **0,45**, hata yarıya indi
  - median: **1,88**
- Aynı mantığı gerçek sınır olan 9'a taşıdık.

### 4. Neden rastgele bölmedik? Atılan 84 satır ne işe yarıyor?

**Kısaca:** Satırlar birbirinden bağımsız değil. Rastgele bölersek test kopya çekmeye dönüşür. 84 satır, eğitimin geleceğe "bakmasını" engelleyen boşluk.

**Detay:**
- `fault_next7 = 1`, "önümüzdeki 7 gün içinde arıza var" demek. Yani bir arıza art arda 7 pozitif gün üretiyor. T01'in hedef ACF'si lag 1'de **0,86**, lag 7'de yaklaşık **0**.
- Rastgele bölünce aynı arızanın günleri hem eğitime hem teste düşer. Model "dün 1'di, bugün de 1" diye komşu günü kopyalar ve test skoru gerçekte olduğundan iyi çıkar. Buna **sızıntı (leakage)** deniyor.
- Ayrıca türbinler aynı havayı paylaşıyor: T01 ile T03'ün günlük enerji korelasyonu **0,93**. Aynı günün türbinleri ayrı setlere düşmemeli.
- **Zamana göre böldük:**
  - eğitim: 2020-01-01 – 2023-12-24, 17.448 satır
  - test: 2024'ün tamamı, 4.392 satır, %20,1. Bütün mevsimleri kapsıyor.
- **84 satır:** 2023'ün son 7 günü × 12 türbin. Bu günlerin etiketi 7 gün ileriye, yani **2024'e (test dönemine)** bakıyor. Eğitimde kalsalardı, test dönemindeki arızaların bilgisi etikete gizlice girmiş olurdu. Bu yüzden attık.
- **Kontrol:** İki sette de 12 türbin var ve tarih çakışması yok. Pozitifler eğitimde 374 (%2,14), testte 70 (%1,59). 2024'te arıza sadece biraz daha az olmuş; gerçek gelecek de böyle olabilir.

### 5. STL'de kalıntının ACF'sinde lag 12'nin negatif çıkması ne anlama geliyor?

**Kısaca:** Sabit mevsim kalıbı yıldan yıla değişen farkları yakalayamıyor. Bu farklar kalıntıda kalıyor, yani kalıntı tam rastgele gürültü değil.

**Detay:**
- `s.window = "periodic"` her yıl **aynı** mevsim kalıbını kullanıyor. Bu kalıp aslında 5 yılın ortalaması gibi. Beş yıl, değişen bir mevsimi tahmin etmek için kısa.
- Lag 12, bir ayın kalıntısının **geçen yılın aynı ayının** kalıntısıyla korelasyonu demek.
- Mesela bir yaz ortalamadan güçlüyse kalıntısı pozitif çıkıyor. Kalıp ortalama olduğu için, başka yazların kalıntıları bunu dengelemek üzere negatif çıkıyor. Yıllar artı ve eksi diye birbirine karşı durunca lag 12 korelasyonu **negatif (−0,40)** oluyor.
- Ham seride lag 12'de güçlü bir **pozitif** tepe vardı. Kalıntıda o tepe kayboldu, yani STL mevsimselliğin çoğunu ayırdı. Kalan şey, yılların birbirinden farkı.
- Lag 2 ve 3 de negatif (−0,37 ve −0,26) ve mavi bandın dışında. Güçlü bir aydan iki üç ay sonra daha zayıf aylar geliyor.
- **Sonuç:** Kalıntı beyaz gürültü değil. Bu seriyi modellerken trend ve mevsimin yanında geçmiş ayları da (lag'leri) kullanmak gerekir.

**Ek bilgi, sorulursa:** Mevsimsellik en büyük bileşen. Standart sapmalar: mevsimsel 66,4, trend 25,5, kalıntı 35,1. Temmuz +118, Aralık −85. Trendin yıllık ortalamaları 189 → 245 → 251 MWh/gün, yani önce yüzde 30 kadar arttı, sonra yatay gitti.

### 6. Korelasyon tüm veride −0,37, her model içinde +0,65 ve +0,67. Neden ters dönüyor?

**Kısaca:** **Simpson paradoksu.** Türbin modeli üçüncü bir değişken olarak iki grubu farklı seviyelere koyuyor. Gruplar karışınca eğim ters dönüyor.

**Detay:**
- **Model içinde:** Rotor hızlı dönüyorsa rüzgâr ve yük fazla demek, dişli kutusu yağı da ısınıyor. Bu yüzden iki modelde de ilişki pozitif.
- **Gruplar arasında:**
  - Büyük model (T02, T05, T06, T09, T11) yavaş dönüyor **ama** sıcak çalışıyor: ortalama 6,8 rpm, yağ 66,5 °C.
  - Küçük model hızlı dönüyor **ama** serin çalışıyor: ortalama 10,9 rpm, yağ 39,4 °C.
- Hepsini tek grafiğe koyunca sol üstte sıcak ve yavaş büyükler, sağ altta serin ve hızlı küçükler kalıyor. Bu iki bulutu birleştiren çizgi aşağı iniyor, yani −0,37. Grafikteki kesikli çizgi bu.
- **Büyük modeli nasıl tanıdık:** Günlük enerjinin tavanı nominal gücü gösteriyor. Beş türbin 64–70 MWh/gün'e çıkıyor, diğer yedisi 43–48'de kalıyor ve arada hiç türbin yok. Rotor hızı da aynı beşini ayırıyor (6,6–6,9 rpm, diğerleri 10,7–11,1).
- **Mühendislere öneri:** Yağ sıcaklığı için tek bir çiftlik sınırı kullanılmasın, her model için ayrı alarm sınırı konsun, tercihen rotor hızına göre. Tek sınırla büyük türbinler hep "fazla sıcak" görünür, aşırı ısınan küçük bir türbin ise fark edilmez.
