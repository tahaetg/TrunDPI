# TrunDPI

Windows 10/11 (64 bit) için hafif, VPN'siz DPI aşma aracı.

TrunDPI, internet sağlayıcınızın DPI (derin paket inceleme) yöntemiyle engellediği sitelere erişmenize yardımcı olur. VPN değildir: IP adresinizi değiştirmez ve sizi gizlemez.

## Kurulum
1. **Releases** bölümünden `TrunDPI.zip` dosyasını indirin.
2. Tüm dosyaları aynı klasöre çıkarın.
3. `TrunDPI.exe` dosyasını açıp yönetici iznini onaylayın. Program pencere açmaz, arka planda çalışır.
4. Sağ altta, saatin yanındaki **"T"** ikonunu bulun. Görünmüyorsa **^** (gizli simgeleri göster) okuna tıklayın; ikon orada olabilir. Hep görünmesini isterseniz ikonu görev çubuğuna sürükleyin.
5. Siteler açılmazsa "T" ikonu > **Mod Seç** menüsünden diğer modları deneyin.

## Bilinmesi gerekenler
- Exe imzasızdır, SmartScreen uyarı verebilir.
- Bazı antivirüsler WinDivert için uyarı verebilir. Antivirüsünüzü kapatmayın.
- IPv6 desteklenmez. QUIC (UDP 443) engellenir.
- **Anti-cheat kullanan oyunlar:** TrunDPI, ağ paketlerini düzenlemek için WinDivert adlı bir sürücü kullanır. FACEIT AC ve Riot Vanguard gibi anti-cheat sistemleri bu tür sürücülere izin vermeyebilir; oyun açılmayabilir veya bağlantınız kesilebilir. Bu oyunları açmadan önce "T" ikonu > **Çıkış** ile programı tamamen kapatın. "Duraklat" yeterli değildir, çünkü sürücü yüklü kalır. Oyundan sonra programı yeniden açabilirsiniz.
- **Vanguard kullanıyorsanız:** Vanguard bilgisayar açılırken başlar. Sorun yaşarsanız TrunDPI'de "Windows ile Başlat" seçeneğini kapatıp programı yalnızca ihtiyaç duyduğunuzda açın.
## Kaldırma
1. "T" ikonu > **Windows ile Başlat** işaretliyse tikini kaldırın.
2. "T" ikonu > **Çıkış** ile programı kapatın.
3. Zip'i çıkardığınız klasörü, varsa `C:\Program Files\TrunDPI` klasörünü ve `%APPDATA%\TrunDPI` klasörünü silin.

Dosya kullanımda uyarısı alırsanız bilgisayarı yeniden başlatıp tekrar deneyin.

## Lisans
TrunDPI © 2026 Muhammed Taha Ertuğrul. Tüm hakları saklıdır.
[WinDivert 2.2.2](https://github.com/basil00/WinDivert) kullanır (LGPLv3 / GPLv2).
Lisans metni: `LICENSE_WinDivert.txt`
