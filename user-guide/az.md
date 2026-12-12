# LunaReach: istifadəçi təlimatı

LunaReach Windows kompüterinə uzaqdan kömək etmək üçündür. Kömək alan şəxs hər qoşulmanı öz ekranında təsdiqləyir, texnik yalnız icazə verilən işləri görə bilir.

## Quraşdırma

1. `LunaReach_Setup_vX.Y.Z.exe` faylını lunasoft.az-dan və ya GitHub Releases səhifəsindən endirin.
2. Quraşdırıcının dilini seçin və addımları izləyin. "Nəzarətsiz giriş xidməti" seçimi yalnız kompüterə istifadəçi olmadan qoşulmaq lazımdırsa lazımdır (LunaReach Pro).
3. Quraşdırmadan sonra LunaReach açılır və 9 rəqəmli ID-nizi göstərir.

Bir dəfəlik kömək almaq üçün quraşdırma tələb etməyən `LunaReach.QuickSupport_vX.Y.Z.exe` faylı da var. O, yalnız ID və icazə pəncərəsini göstərir, kompüterdə heç nə saxlamır və hər açılışda yeni ID alır.

## Dəstək almaq

1. **Dəstək al** bölməsində **Sizin ID** altındakı rəqəmləri texnikə deyin və ya **Kopyala** ilə göndərin.
2. Texnik qoşulmaq istəyəndə **Qoşulma istəyi** pəncərəsi açılır. Orada kimin qoşulduğu və nə istədiyi görünür: ekranı görmək (həmişə), **Siçan və klaviatura ilə idarə**, **Fayllar və mübadilə buferi**, TCP tunel, birbaşa bağlantı.
3. **Doğrulama kodu**nu texnikin ekranındakı kodla müqayisə edin. Kodlar fərqlidirsə, **Rədd et** düyməsini basın.
4. Yalnız lazım olan icazələri saxlayın və **İcazə ver** düyməsini basın. Cavab verməsəniz, istək bir müddətdən sonra avtomatik rədd edilir.

Sessiya gedərkən ekranın yuxarısında "Ekranınız paylaşılır" paneli görünür. Oradan idarəni, faylları və ya tuneli ayrıca dayandıra, sessiyanı uzada və ya **Dayandır** ilə bitirə bilərsiniz. Ctrl+Alt+End də sessiyanı dərhal bitirir.

**Təhlükəsizlik:** ID-nizi yalnız özünüzün zəng etdiyiniz texnikə verin. Sizə "bank", "Microsoft" və ya "polis" adından zəng edib kompüterinizə qoşulmaq istəyən şəxs fırıldaqçıdır. Belə istəyi **Blokla** menyusundan **Blokla və fırıldaq kimi şikayət et** ilə bağlayın.

## Dəstək vermək

1. **Dəstək ver** bölməsində **Kompüterin ID-si** sahəsinə 9 rəqəmi yazın.
2. Lazım olan icazələri seçin: **İdarə**, **Fayllar və bufer**, **TCP tunel**.
3. **Qoşul** düyməsini basın və qarşı tərəfə ekranınızdakı doğrulama kodunu oxuyun.
4. Təsdiqdən sonra sessiya pəncərəsi açılır.

Sessiya pəncərəsində:

- **Monitor**: başqa monitora keçid, **Pəncərəyə sığdır**, **Real ölçü (1:1)**, böyütmə və kiçiltmə.
- **Xüsusi düymələr**: Tapşırıq meneceri, Win, Win+R, Alt+Tab, Alt+F4 və başqaları. Klaviatura düzümləri fərqlidirsə, **Simvolları yaz** rejimini seçin.
- **Fayllar**: faylı və ya qovluğu öz kompüterinizdə kopyalayın, uzaq kompüterdə yapışdırın (və əksinə). Ötürməyə fasilə vermək və onu ləğv etmək olar.
- **Çat**: şifrəli mesajlar, sessiya bitəndə silinir.
- **Tam ekran** (F11) və **Bitir**.

Qoşulduğunuz kompüterlər **Ünvan kitabçası**nda qalır. Onlara ad verə, seçilmişlərə əlavə edə və ya silə bilərsiniz. Silmək saxlanmış parolu və etibarlı açarı da silir, növbəti qoşulma kompüteri yenidən yoxlayır.

## TCP tunel

Texnik şəbəkənizdəki bir cihaza (məsələn, PLC və ya veb panel) çatmalıdırsa:

1. Kömək alan kompüterdə: **Ayarlar** > **Şəbəkə** > **TCP tunelə icazə ver**, sonra **Tunelin ünvanı**na cihazın IP ünvanını və portunu yazın.
2. Texnikin kompüterində: **Tunel üçün yerli port** (məsələn 1502).
3. Texnik **TCP tunel** icazəsi ilə qoşulur və öz proqramını `127.0.0.1:1502` ünvanına yönəldir.

Tunel yalnız kömək alan şəxsin yazdığı ünvana açılır.

## Nəzarətsiz giriş (Pro)

Öz kompüterlərinizə və ya xidmət etdiyiniz kompüterlərə istifadəçi olmadan qoşulmaq üçün:

1. Hər iki kompüter əvvəlcə bir dəfə adi qaydada (təsdiq ilə) qoşulmalıdır.
2. Uzaq kompüterdə: **Ayarlar** > **Nəzarətsiz giriş** > **Parolla girişə icazə ver**, sonra ən azı 12 simvollu parol təyin edin. **Parolu kim istifadə edə bilər** sahəsində icazəli ID-ləri yazın.
3. **Siçan və klaviatura** və **Fayllar və mübadilə buferi** parolla açılan sessiyalar üçün ayrıca açılır.
4. Texnik qoşulanda parolu yazır. **Parolu yadda saxla** seçilibsə, növbəti dəfə soruşulmur.

Beş səhv paroldan sonra həmin cihaz müvəqqəti bloklanır. **Sessiya bitəndə kompüteri kilidlə** seçimi parolla açılan sessiyadan sonra kompüteri kilidləyir.

## Pulsuz versiya və LunaReach Pro

- **Pulsuz:** təsdiqli dəstək, dəstək verən kompüterdə gündə 30 dəqiqə. Limit bitəndə sessiya bağlanır, növbəti gün yenidən başlayır.
- **Pro:** vaxt limiti yoxdur, parolla nəzarətsiz giriş, fayl ötürmə, TCP tunel və bir neçə paralel sessiya.

Lisenziya hər kompüter üçündür. Açarı **Ayarlar** > **Ümumi** > **Lisenziya** sahəsinə yazın və **Aktivləşdir** düyməsini basın. Lisenziyanı başqa kompüterə keçirmək üçün onu lunasoft.az hesabınızda azad edin. Lisenziya internet olmadan da işləyir və vaxtaşırı onlayn yoxlanır.

## Ayarlar

- **Ümumi**: Windows ilə başlama, avtomatik yeniləmə, versiya, lisenziya, kömək və dəstək.
- **Təhlükəsizlik**: sessiyanın uzunluğu (15 dəqiqədən 8 saata qədər), bu kompüterin barmaq izi, saxlanmış parollar, bloklanmış kompüterlər.
- **Şəbəkə**: birbaşa bağlantı, TCP tunel.
- **Əlavə**: videonu ekran kartı ilə sıxmaq, administrator rejimi, diaqnostik hesabat, sessiya tarixçəsi (CSV).

## Problemlər

- **"LunaReach xidmətinə bağlantı yoxdur"**: internet bağlantısını və firewall-u yoxlayın. LunaReach HTTPS (443) istifadə edir.
- **Video yavaşdır**: sessiya pəncərəsində keyfiyyəti **Sürət** edin və ya video limitini azaldın.
- **Administrator proqramları idarə olunmur**: kömək alan kompüterdə **Ayarlar** > **Əlavə** > **Administrator rejimi** > **Yenidən başlat**.
- **Dəstək xidmətinə müraciət**: **Ayarlar** > **Əlavə** > **Diaqnostik hesabat** > **İxrac et**, faylı lunasoft.az/contact vasitəsilə göndərin. Hesabatda parol və ekran məzmunu yoxdur.
