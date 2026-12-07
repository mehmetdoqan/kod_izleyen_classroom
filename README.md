# Kod İzleyen Classroom

Kod İzleyen'in sınıf sürümü: [Compute It](https://compute-it.toxicode.fr/) tarzında, mBlock/Scratch bloklarıyla bir **kod okuma** oyunu. Eğitmen bir sınıf kodu oluşturur; öğrenciler kodu ve adlarını yazarak katılır, eğitmen herkesin ilerlemesini canlı izler.

**Oyna:** https://mehmetdoqan.github.io/kod_izleyen_classroom/

![Kod İzleyen Classroom ana menüsü: sınıfa katılma kutusu ve bölüm kartları](ekran-goruntusu.png)

Sınıfsız tek kişilik sürüm: https://github.com/mehmetdoqan/computeit_scratch

## Nasıl çalışır?
1. **Eğitmen** sağ üstteki "Eğitmen" düğmesiyle e-posta ve şifresiyle giriş yapar, "Sınıf oluştur" der. 6 karakterlik bir sınıf kodu ve bir katılım bağlantısı çıkar.
2. **Öğrenci** menüdeki "Sınıfa katıl" kutusuna sınıf kodunu, adını ve **soyadının yalnızca baş harfini** yazar (ör. "Ayşe Y.").
3. Öğrencinin her seviyesi, yıldızları ve hataları sınıfa kaydedilir. Aynı kod ve adla başka bir cihazdan devam edebilir.
4. Eğitmen panelinde canlı bir tablo vardır: kimin hangi seviyede olduğu, biten seviyeler, yıldız, hata sayısı, son etkinlik ve şu an aktif olanlar.
5. **3 hatada yeni kod:** öğrenci bir seviyede 3 hata yapınca aynı seviyede kalır ama aynı zorlukta yeni bir kod gelir. Tahta aynalanır ya da döndürülür, yönler ve renkler değişir; blok yapısı, adım sayısı ve kenar geçişleri aynı kalır. Böylece rastgele deneyerek ezberlemek işe yaramaz. Sayfa yenilense de aynı yeni kod kalır ve seviye 1 yıldızla tamamlanır.
6. **Şaşırtıcı renkler:** koşullu seviyelerde koşulun sorduğu renkten yol dışında birkaç kopya, yolun üstünde de koşulda geçmeyen renkler vardır. Öğrenci "renge git, orada dön" diye çözemez; kodda hangi rengin sorulduğunu okumak zorundadır. Bu kareler çözümü değiştirmez.

## Eğitmen paneli
- **Sınıf oluştur / sil**, sınıfı **katılıma aç / kapat**
- **"Herkes en az şu bölümden başlasın":** bütün sınıf için bölüm açar (ör. herkes Kaşif'ten başlasın)
- **Cihaz değiştir:** öğrenci başka bir cihazdan aynı adla devam edecekse eski cihazın bağını koparır
- **Çıkar:** öğrenciyi sınıftan çıkarır
- **Katılım bağlantısı:** `…/Kod_izleyen_Classroom/#sinif-KOD` biçiminde; açan öğrencinin kod alanı dolu gelir
- Eğitmen girişindeyken bütün bölümler açıktır ve "Çözümü izle" görünür

## Canlı sınıf yarışması

Eğitmen, sınıf ekranındaki **Canlı yarışma** kutusundan bir seviye seçip **Yarışmayı başlat**'a basar. Sınıftaki her öğrencinin ekranında 3-2-1 geri sayımı başlar ve herkese aynı seviye açılır (kilitli bölümden olsa bile). Öğrenci bitirince süresi ve hata sayısı eğitmene gider.

**Yarışma ekranı** akıllı tahta için tam ekran bir tablodur: büyük sayaç, bitiren sırası (ilk üç madalya renginde), süre ve hata. Yarışmada "yeni kod" gelmez; her hata süreyi uzatır. **Yarışmayı bitir** ile yarışma kapanır ve öğrenciler kaldıkları seviyeye döner.

## Rozetler

Öğrenciler oynadıkça 14 rozet kazanır: İlk adım, Hatasız 10, Hatasız 50, Seri (arka arkaya 5 hatasız seviye), Yıldız avcısı (100 yıldız), Pes etmeyen (yeni kod gelen seviyeyi bitirmek), Mükemmel bölüm, Yarışmacı, her bölüm finali için bir rozet ve İlk denemede Efsane (Efsane finalini hatasız bitirmek). Yeni rozet ekranda kısa bir bildirimle görünür; tüm rozetler menüdeki **Rozetlerim** bölümündedir. Eğitmen tablosunda her öğrencinin rozet sayısı, öğrenci ayrıntısında da kazandığı rozetler görünür.

## Excel'e aktarma

Sınıf ekranındaki **Excel'e aktar** düğmesi `KodIzleyen-<KOD>-<tarih>.xlsx` dosyasını indirir:

- **Özet:** her öğrencinin şu anki yeri, biten seviye, yıldız, hata, rozet sayısı, son etkinlik ve bölüm bölüm biten/yıldız/hata
- **Seviyeler:** öğrenci, bölüm, seviye, yıldız ve hata (oynanmış her seviye için bir satır)
- **Yarışma:** son yarışmanın süreleri ve hataları

## Kişisel veri
- Öğrenciden yalnızca **ad ve soyadın baş harfi** istenir; e-posta, hesap veya başka bilgi yoktur. Öğrenciler Firebase'e anonim olarak bağlanır.
- Sınıf kaydında yalnızca ad, baş harf ve oyun ilerlemesi (seviye, yıldız, hata sayısı, son etkinlik zamanı) tutulur.
- Sınıf verisini dönem sonunda eğitmen panelinden "Sınıfı sil" ile kalıcı olarak silin.

## Kurulum (kendi kopyanızı yapacaksanız)
Oyun GitHub Pages'te çalışır; sınıf verisi Firebase'in ücretsiz Spark planındaki Firestore veritabanında tutulur.
1. [Firebase konsolunda](https://console.firebase.google.com/) proje oluşturun, bir **Web** uygulaması ekleyin ve `firebaseConfig` bloğunu alın.
2. **Authentication**'da **Anonymous** ve **Email/Password** yöntemlerini açın; kendi e-postanızla bir kullanıcı ekleyip **User UID** değerini alın. **Authorized domains** listesine GitHub Pages adresinizi (`kullanici.github.io`) ekleyin.
3. **Firestore**'da veritabanını **Production mode** ile oluşturun ve [`firestore.rules`](firestore.rules) dosyasını **Rules** sekmesine yapıştırıp yayınlayın (içindeki UID'yi kendinizinkiyle değiştirin).
4. `index.html` içinde `FBC` (firebaseConfig) ve `TUID` (eğitmen UID) değerlerini kendinizinkilerle değiştirin.

`firebaseConfig` gizli bir bilgi değildir; güvenliği Firestore kuralları sağlar: sınıfları yalnızca eğitmen hesabı oluşturup görebilir, öğrenci yalnızca kendi kaydını yazabilir.

## Nasıl oynanır
1. Soldaki blok programını yukarıdan aşağıya oku.
2. Programın karakteri hangi yöne götüreceğini bul ve o yönün ok tuşuna bas. Her tuş bir kare ilerletir.
3. Döngüler ve koşullar tuş gerektirmez; yalnızca “… git” bloklarının ürettiği hareketleri girersin.
4. Koşul bloğu (ör. “zemin turuncu mu?”) karakterin **o an durduğu** karenin rengine bakar.
5. Karakter kenardan çıkarsa karşı kenardan girer.
6. Yanlış tuşa basarsan karakter başa döner. Bütün yolu doğru yürütünce bölüm biter.

## Öğretmenler için
- **Kurulum yok (öğrenci için):** bağlantıyı paylaşın ya da akıllı tahtada açın. Sınıfa katılmak isteğe bağlıdır; katılmayan öğrenci sınıfsız oynar ve ilerlemesi yalnızca kendi tarayıcısında kalır.
- **Süre:** Çırak ve Kaşif yaklaşık birer ders saati, Usta 45 dakika, Efsane bir ders saatinden uzun sürer.
- **İpuçları:** cevap vermek yerine "şu an hangi bloktasın?" ve "karakter hangi renkte duruyor?" diye sorun. Uzun bölümlerde yolu kâğıda çizdirmek işe yarar.

## Bölümler

### Çırak (30 seviye)

| # | Konu | Seviye | Tahta | Adım |
|---|---|---|---|---|
| 1 | Sıralı | İlk adımlar | 8×6 | 3 |
| 2 | Sıralı | Köşeyi dön | 8×6 | 5 |
| 3 | Sıralı | Geri geri | 8×6 | 7 |
| 4 | Sıralı | Kare çiz | 8×6 | 7 |
| 5 | Sıralı | Uzun yol | 8×6 | 9 |
| 6 | Tekrarla | Beş adım | 8×6 | 5 |
| 7 | Tekrarla | Merdiven | 8×6 | 8 |
| 8 | Tekrarla | Önce ve sonra | 8×6 | 9 |
| 9 | Tekrarla | Sayıya dikkat | 8×6 | 7 |
| 10 | Tekrarla | Geri sayım | 8×6 | 9 |
| 11 | Tekrarla | Üçlü paket | 8×6 | 9 |
| 12 | Tekrarla | Dünya yuvarlak | 5×1 | 7 |
| 13 | Tekrarla | Alttan çık, üstten gir | 3×4 | 7 |
| 14 | İç içe | Basamaklar | 8×6 | 9 |
| 15 | İç içe | Testere | 8×6 | 16 |
| 16 | İç içe | Kale duvarı | 10×6 | 15 |
| 17 | İç içe | Sarmal | 8×6 | 20 |
| 18 | İç içe | Üç katlı | 8×6 | 14 |
| 19 | İç içe | Dalga | 8×6 | 18 |
| 20 | İç içe | Uzun basamak | 8×6 | 10 |
| 21 | Eğer | Kırmızıda in | 8×6 | 6 |
| 22 | Eğer | Mavi zıplatır | 8×6 | 8 |
| 23 | Eğer | Tersini düşün | 8×6 | 6 |
| 24 | Eğer | Değil değil | 8×6 | 5 |
| 25 | Eğer | Üç yol | 8×6 | 7 |
| 26 | Eğer | İki renk | 8×6 | 8 |
| 27 | Eğer | Mavi geri iter | 8×6 | 11 |
| 28 | Eğer | Döngüde karar | 8×6 | 9 |
| 29 | Eğer | Turuncu çeker | 5×2 | 13 |
| 30 | Eğer | Gel git | 2×5 | 12 |

### Kaşif (30 seviye)

| # | Konu | Seviye | Tahta | Adım |
|---|---|---|---|---|
| 1 | İç içe | Çift testere | 10×6 | 16 |
| 2 | İç içe | Kutu içinde kutu | 8×6 | 12 |
| 3 | İç içe | Üçlü merdiven | 8×6 | 21 |
| 4 | İç içe | Dağ ve vadi | 10×6 | 16 |
| 5 | Eğer | Renkli testere | 10×6 | 12 |
| 6 | Eğer | Döngüde üç yol | 10×6 | 10 |
| 7 | Eğer | Yeşilde değil | 8×6 | 12 |
| 8 | Eğer | Karar zinciri | 8×6 | 10 |
| 9 | Olana kadar | Yeşili bul | 8×6 | 6 |
| 10 | Olana kadar | Engelden kaç | 8×6 | 8 |
| 11 | Olana kadar | Aşağı kay | 8×6 | 5 |
| 12 | Olana kadar | Çapraz | 8×6 | 8 |
| 13 | Olana kadar | Zıplayarak | 8×6 | 8 |
| 14 | Olana kadar | Döngü içinde döngü | 8×6 | 7 |
| 15 | Olana kadar | Paket paket | 8×6 | 6 |
| 16 | Olana kadar | Mora ulaş | 6×9 | 15 |
| 17 | Bloklar | Kendi bloğun | 8×6 | 7 |
| 18 | Bloklar | Zikzak | 8×6 | 13 |
| 19 | Bloklar | Blok içinde blok | 8×6 | 9 |
| 20 | Bloklar | Kare blok | 8×6 | 14 |
| 21 | Bloklar | Döngülü blok | 8×6 | 8 |
| 22 | Bloklar | Tırmanış | 8×6 | 10 |
| 23 | Bloklar | Akıllı blok | 8×6 | 6 |
| 24 | Özyineleme | Yeşile kadar | 8×6 | 5 |
| 25 | Özyineleme | Koyu yol | 9×5 | 12 |
| 26 | Özyineleme | Tırman | 8×6 | 6 |
| 27 | Özyineleme | Yeşilde dur | 8×6 | 7 |
| 28 | Özyineleme | Kat kat | 8×6 | 8 |
| 29 | Usta | Son görev | 8×6 | 11 |
| 30 | Usta | Final | 10×6 | 13 |

### Usta (33 seviye)

| # | Konu | Seviye | Tahta | Adım |
|---|---|---|---|---|
| 1 | Değişkenler | Sayaç | 8×6 | 3 |
| 2 | Değişkenler | Değiştir | 8×6 | 6 |
| 3 | Değişkenler | Büyüyen adım | 8×6 | 9 |
| 4 | Değişkenler | Sıfıra kadar | 8×6 | 5 |
| 5 | Değişkenler | Eşik | 8×6 | 6 |
| 6 | Değişkenler | Renk sayacı | 8×6 | 8 |
| 7 | Değişkenler | İki değişken | 8×6 | 11 |
| 8 | Değişkenler | Değişkenli blok | 8×6 | 9 |
| 9 | Değişkenler | Ve | 8×6 | 7 |
| 10 | Değişkenler | Sayarak git | 8×6 | 9 |
| 11 | Değişkenler | Yeşili say | 10×6 | 12 |
| 12 | Değişkenler | Ve koşulu | 8×6 | 6 |
| 13 | Değişkenler | Adım bloğu | 8×6 | 9 |
| 14 | Değişkenler | Karar bloğu | 8×6 | 8 |
| 15 | Değişkenler | Git gel | 8×6 | 15 |
| 16 | Usta | Sayan robot | 8×6 | 8 |
| 17 | Usta | Sarı hızlandırır | 8×6 | 13 |
| 18 | Usta | Merdiven ve iniş | 8×6 | 9 |
| 19 | Usta | Topla ve dön | 8×6 | 9 |
| 20 | Usta | Ya da | 8×6 | 7 |
| 21 | Usta | Fibonacci merdiveni | 8×6 | 11 |
| 22 | Usta | Pembe say | 8×6 | 8 |
| 23 | Usta | Büyüyen kareler | 8×6 | 24 |
| 24 | Usta | Büyük final | 8×6 | 8 |
| 25 | Efsane | Tek mi çift mi | 8×6 | 8 |
| 26 | Efsane | Üçte bir | 8×6 | 10 |
| 27 | Efsane | Çarpım merdiveni | 8×6 | 10 |
| 28 | Efsane | Rakam yürüyüşü | 10×6 | 9 |
| 29 | Değişkenler | Zar at | 8×4 | değişir |
| 30 | Değişkenler | Büyük mü küçük mü | 8×7 | değişir |
| 31 | Değişkenler | İki zar | 8×6 | değişir |
| 32 | Değişkenler | Rastgele merdiven | 8×6 | değişir |
| 33 | Efsane | EBOB | 8×6 | 7 |

### Efsane (25 seviye)

| # | Konu | Seviye | Tahta | Adım |
|---|---|---|---|---|
| 1 | Efsane | Fibonacci | 10×8 | 26 |
| 2 | Efsane | Kare sayılar | 10×6 | 10 |
| 3 | Efsane | İki sayaç | 8×6 | 8 |
| 4 | Efsane | Collatz | 12×8 | 16 |
| 5 | Efsane | İkili sayı | 10×8 | 20 |
| 6 | Efsane | Kesirli dönüş | 12×6 | 19 |
| 7 | Efsane | Kenar ustası | 4×4 | 30 |
| 8 | Efsane | İkiye katla | 5×5 | 19 |
| 9 | Efsane | Büyük sarmal | 10×10 | 42 |
| 10 | Efsane | Dönen yön | 10×10 | 28 |
| 11 | Efsane | İçe sarmal | 8×8 | 30 |
| 12 | Efsane | Pembe zinciri | 10×6 | 10 |
| 13 | Efsane | Hız ve fren | 12×8 | 15 |
| 14 | Efsane | Gizli harita | 12×8 | 18 |
| 15 | Efsane | Gizli harita 2 | 12×8 | 15 |
| 16 | Efsane | Sayı labirenti | 12×8 | 13 |
| 17 | Efsane | Renkli labirent | 10×8 | 28 |
| 18 | Efsane | Sayan labirent | 12×8 | 28 |
| 19 | Efsane | Dört renk labirenti | 12×10 | 33 |
| 20 | Efsane | Açık kapalı merdiven | 10×8 | 10 |
| 21 | Efsane | Çarpım tablosu | 6×10 | 12 |
| 22 | Efsane | Toplam büyüyor | 10×8 | 21 |
| 23 | Efsane | Yaklaşan sayılar | 10×8 | 30 |
| 24 | Efsane | Usta labirenti | 12×10 | 33 |
| 25 | Efsane | Efsane final | 12×10 | 35 |

### Bonus: Dallanan Yollar (10 seviye)

| # | Konu | Seviye | Tahta | Adım |
|---|---|---|---|---|
| 1 | Dallanan | Tek ve çift | 10×6 | 8 |
| 2 | Dallanan | Ping pong | 8×6 | 9 |
| 3 | Dallanan | Kat sayısı | 12×6 | 14 |
| 4 | Dallanan | Merdiven (n) | 8×6 | 11 |
| 5 | Dallanan | Basamak toplamı | 12×6 | 18 |
| 6 | Dallanan | İki parametre | 10×6 | 10 |
| 7 | Dallanan | Üç blok halkası | 8×6 | 10 |
| 8 | Dallanan | Yarıya böl | 10×6 | 11 |
| 9 | Dallanan | Biriktir | 10×8 | 9 |
| 10 | Dallanan | Renkli zincir | 10×6 | 10 |

### Yeni bölüm: Robot Labirenti (25 seviye)

Efsane finalini bitirince açılır. mBlock'taki gerçek bloklar:

- **Yön ve adım:** "90 yönüne dön", "sağa / sola 90 derece dön", "1 adım git". Robot bir yöne bakar (90 sağ, 180 aşağı, -90 sol, 0 yukarı); öğrenci yönü kafasında takip eder, ekranda "yön" kutucuğu da gösterilir.
- **Döngüler:** "sürekli tekrarla" + "tümünü durdur", "… olduğu sürece tekrarla".
- **Konum:** "x konumu", "y konumu". Sol alt kare (1, 1); tahtanın kenarında koordinat sayıları görünür.
- **Can:** böceğe dokununca can azalır, yıldız puan verir, can bitince program durur.
- **ve / veya / değil:** "önüm duvar değil ve zemin kırmızı değil olduğu sürece" gibi birleşik koşullar.
- **Labirent:** koyu kareler duvar. "önüm duvar mı?" koşuluyla "önce maviye, sonra kırmızıya" gibi labirent görevleri.

| # | Konu | Seviye | Tahta | Adım |
|---|---|---|---|---|
| 1 | Yön | Pusula | 6×5 | 7 |
| 2 | Yön | Sağa dön | 7×5 | 8 |
| 3 | Yön | Kare | 6×6 | 14 |
| 4 | Yön | Merdiven robotu | 6×6 | 8 |
| 5 | Yön | Geri dön | 8×5 | 8 |
| 6 | Yön | Büyüyen sarmal | 8×8 | 21 |
| 7 | Döngüler | Kırmızıda dur | 8×5 | 5 |
| 8 | Döngüler | Mavi olmadığı sürece | 8×6 | 9 |
| 9 | Döngüler | Küçülen adımlar | 8×6 | 9 |
| 10 | Döngüler | Tabelalar | 8×6 | 11 |
| 11 | Döngüler | Sürekli sarmal | 8×8 | 15 |
| 12 | Döngüler | Üç adımda dön | 6×6 | 10 |
| 13 | Konum | Koordinat | 8×6 | 9 |
| 14 | Konum | Koordinat avı | 8×6 | 13 |
| 15 | Konum | Köşegen merdiven | 8×8 | 8 |
| 16 | Can | Böcek tuzağı | 10×6 | 11 |
| 17 | Can | Can bitince dur | 8×7 | 11 |
| 18 | Can | Yıldız ve böcek | 9×7 | 13 |
| 19 | Labirent | Duvara kadar | 8×6 | 10 |
| 20 | Labirent | Önce mavi, sonra kırmızı | 8×7 | 16 |
| 21 | Labirent | Koridor | 8×6 | 26 |
| 22 | Labirent | Ne duvar ne kırmızı | 8×6 | 7 |
| 23 | Labirent | Mavi veya böcek | 8×6 | 10 |
| 24 | Labirent | Can mı kırmızı mı | 7×6 | 10 |
| 25 | Labirent | Labirent finali | 9×7 | 17 |

### Rastgele sayı (Usta)

Usta'daki 4 seviyede "1 ile 6 arasında bir sayı tut" bloğu var. Sayı seviye her açıldığında ve her hatada yeniden tutulur, bloğun yanında yazar. Böylece öğrenci yolu ezberleyemez, her denemede kodu yeniden okur.

## Dosyalar
- `index.html`: oyunun tamamı (HTML, CSS ve JavaScript tek dosyada)
- `firestore.rules`: Firestore güvenlik kuralları

## Teşekkür ve lisans
Oyun fikri [Toxicode](https://compute-it.toxicode.fr/) ekibinin *Compute It* oyunundan esinlenmiştir. Bu proje Toxicode ile bağlantılı değildir; kodu ve görselleri sıfırdan yazılmıştır.

[MIT lisansı](LICENSE) ile paylaşılmıştır.
