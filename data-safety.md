# Play Console — Data safety formu için notlar

Uygulama: **naVoge** (`com.riderlab.navoge`)

## Toplanan / işlenen veriler

| Kategori | Toplanıyor mu? | Paylaşılıyor mu? | Amaç | Zorunlu? |
|---|---|---|---|---|
| Konum (yaklaşık + hassas) | Evet | Hayır* | Uygulama işlevi (navigasyon, kayıt) | Zorunlu |
| Bluetooth cihaz bilgisi | Evet (yerel) | Hayır | Uygulama işlevi (SR3 bağlantısı) | Zorunlu |
| Uygulama içi arama/rota sorguları | Evet | Evet (Google Maps Platform) | Uygulama işlevi | Zorunlu |
| Medya bilgisi (parça/sanatçı) | Hayır (sadece gösterim) | Hayır | — | İsteğe bağlı izin |
| Uygulama etkinliği (Firebase Analytics) | Evet | Evet (Google) | Analitik | Otomatik |
| Cihaz kimlikleri (Firebase App Instance ID) | Evet | Evet (Google) | Analitik | Otomatik |

\* Rota/adres sorguları Google Maps Platform'a HTTPS ile gönderilir; bu "paylaşım" olarak
işaretlenebilir (Google işleyici). Sunucumuzda saklanmaz.

## Güvenlik
- Veriler cihazda uygulama özel depolamasında tutulur
- Aktarım HTTPS
- Hesap yok → "Hesap silme" formu gerekmez

## Diğer beyanlar
- Reklam yok, üçüncü taraf reklam SDK'sı yok
- Firebase Analytics var (anonim kullanım istatistikleri; reklam kimliği kullanılmaz)
- Çocuklara yönelik değil (18+)
- Veri silme: uygulama içinden kayıt silme + uygulamayı kaldırma

## Play Console adımları
1. **App content → Privacy policy** → `https://demirciberkan.github.io/navoge/privacy.html`
2. **Data safety** → yukarıdaki tabloya göre doldur
3. **Ads** → "No ads"
4. **Content rating** → anket doldur (şiddet/cinsellik yok; konum izni var)
5. **Target audience** → 18+ (araç/motosiklet kullanımı)
