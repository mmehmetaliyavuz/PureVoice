# PureVoice · Voice Focus

**Ücretsiz, açık kaynaklı, yerel çalışan Chrome eklentisi.** 🎙️

PureVoice, oynatılan bir sekmenin sesindeki stereo merkez bileşenine ve insan sesinin sıklıkla bulunduğu frekans aralığına odaklanan deneysel bir araçtır. Özellikle konuşma veya vokalin merkezde, eşlik eden seslerin stereo yanlarda olduğu kayıtlar için tasarlanmıştır.

> **Dürüst uyarı:** v0.1.0 yapay zekâ tabanlı vokal ayrıştırma DEĞİLDİR. Merkezdeki müzik aletleri, mono kayıtlar ve vokalle örtüşen sesler kalabilir. Bazı vokaller de zayıflayabilir. Tamamen enstrümansız bir çıktı garanti edilmez.

## Kurulum — Chrome 116 ve üzeri

1. [PureVoice-v0.1.0.zip](https://github.com/mmehmetaliyavuz/PureVoice/releases/download/v0.1.0/PureVoice-v0.1.0.zip) sürüm dosyasını indirin. Tam kaynak kodu, testler ve kurulum dosyaları bu pakettedir; GitHub’ın otomatik Source code ZIP’i yerine bu dosyayı seçin.
2. ZIP'i ayrı bir klasöre çıkarın. İçindeki `extension` klasöründe `manifest.json` olmalıdır.
3. Chrome adres çubuğunda `chrome://extensions` sayfasını açın.
4. Sağ üstten **Geliştirici modu**nu açın.
5. **Paketlenmemiş öğe yükle / Load unpacked** seçeneğini tıklayın ve `extension` klasörünü seçin.
6. Uzantılar menüsünden PureVoice'u araç çubuğuna sabitleyin.

## Kullanım

- YouTube'da veya başka bir normal web sekmesinde önceden erişim yetkiniz bulunan sesi açın.
- PureVoice simgesine tıklayıp **Vokal filtresini aç** düğmesine basın.
- **Bastırma seviyesi**ni ve **Ses profili**ni ayarlayın. %100 en güçlü filtrelemedir, mutlak enstrüman giderme oranı değildir.
- **Orijinal sese dön** düğmesi yakalamayı durdurur ve tarayıcı sesini normale döndürür. %0 filtreleme ise sekme yakalamayı sürdürür; stereo ses filtrelenmez ama küçük işlem gecikmesi kalır.
- Panel kapanınca işleme sürer. Aynı anda tek sekme işlenir. Başka sekmeye geçmek için filtreyi kapatıp yeni sekmede açın. İşlenen sekme gezinirken ses yakalama sürebilir; kapatmak için eklentideki durdurma düğmesini kullanın.
- Türkçe, İngilizce ve Arapça arayüz mevcuttur.

## Nasıl çalışır?

Kullanıcının başlattığı `tabCapture` ile yalnızca seçili sekmenin sesi alınır. Manifest V3 arka plan servisi akışı gizli ses işleme belgesine iletir. Web Audio API ve AudioWorklet, ses sinyalini RAM içinde işleyip hoparlöre yönlendirir.

`dsp.js`, 2048 örnekli FFT, %75 örtüşmeli sqrt-Hann pencereleme, orta/yan (M/S) enerji karşılaştırması ve yumuşak frekans filtrelemesi kullanır. Amaç stereo merkezini koruyarak yan bileşenleri azaltmaktır. 48 kHz örnekleme hızında algoritmanın kendi gecikmesi yaklaşık 42.7 ms'dir; ek tarayıcı ve donanım gecikmesi ölçülmemiştir.

- **Dengeli:** geniş vokal frekans aralığı.
- **Konuşma:** daha dar aralık, daha fazla bas/tiz azaltma.
- **Stereo merkez:** daha az frekans filtreleme, daha çok stereo merkez vurgusu.

Kaynak ayrıştırma için sinir ağı veya model ağırlıkları bulunmaz. İndirilen medya, harici API, analitik, üyelik, sunucu, CDN ya da bağımlılık yoktur. Ses dosyası kaydedilmez.

## Gizlilik ve izinler

- `activeTab` ve `tabCapture`: kullanıcının seçtiği sekmeye yalnızca kullanıcının başlattığı işlem için erişim.
- `offscreen`: panel kapalıyken yerel ses işleme.
- `storage`: dil ve filtre ayarlarının yerel cihazda saklanması.

Mikrofon, kamera, sayfa içerikleri, tarayıcı geçmişi ve kullanıcı hesaplarına erişilmez. Ses akışı hiçbir yere yüklenmez. Ayrıntı: [PRIVACY.md](PRIVACY.md).

## Testler ve sınırlamalar

```sh
npm test
```

Komutları tam kaynak ZIP’ini çıkardığınız PureVoice klasöründe çalıştırın. Node.js 20+ yeterlidir; npm paketi kurmaya gerek yoktur. Birim testler FFT doğruluğunu, işlem gecikmesini, mono/stereo davranışını, bastırmayı, ayarları, başlatma/durdurma iş akışını ve hata halinde kaynak temizliğini test eder. API testleri Chrome taklit nesneleri kullanır; gerçek Chrome/YouTube uçtan uca testi henüz yapılmamıştır.

| Deneysel sentetik sinyal | Ölçüm (v0.1.0, max. filtre) |
| --- | ---: |
| Merkezde 1 kHz | yaklaşık 0 dB değişim |
| Tek kanalda 2.3 kHz | yaklaşık -28.8 dB |
| 2 saniyelik sentetik ses | Node testinde ~48 ms işlem süresi (cihaza bağlı) |

Bu sonuçlar **müzik aletlerinin ayrıştırılma başarısı değildir**. Stereo merkezine yerleştirilmiş enstrümanlar kalabilir. Gerçek kayıt performansı ve algılanan ses kalitesi kullanıcı testleriyle değerlendirilmelidir.

### Sorun giderme

- Ses yoksa önce **Orijinal sese dön** düğmesine basın, gerekirse uzantıyı kapatıp açın.
- Başlatma hatasında normal bir web sekmesi kullanın, Chrome sürümünü kontrol edin ve başka bir ses yakalama eklentisini kapatın.
- Çok boğuk ses duyuyorsanız bastırmayı azaltın ya da Stereo merkez profilini seçin.
- Mono ve merkez ağırlıklı kayıtlar için iyileşme çok az olabilir.

### Yol haritası

1. Gerçek Chrome testleri ve gönüllü kullanıcı geri bildirimleri.
2. İşlemci yükü, gecikme ve ses kalitesinin cihazlar arasında ölçümü.
3. İleride uygun lisanslı, yerel çalışan ve dağıtımına izin verilen bir vokal ayrıştırma modeliyle gerçek kaynak ayrıştırma denemeleri. Model performansı ve lisansı doğrulanmadan gerçek AI özelliği olarak duyurulmayacaktır.

Proje MIT lisanslıdır. Katkılar, hata bildirimleri ve iyileştirmeler memnuniyetle karşılanır.

---

## English

PureVoice is a free, open-source audio-focus extension for Chrome 116+. It processes the audio of a user-selected tab **locally**, in real time, with stereo mid/side analysis and smooth frequency masks. It does not record, upload, download or store media.

**Experimental:** v0.1.0 is not an AI vocal separator. Instruments in the stereo center and mono recordings may remain, and some vocals may be attenuated. It cannot guarantee instrumental-free playback.

**Install:** Download and extract the [complete source and installation ZIP](https://github.com/mmehmetaliyavuz/PureVoice/releases/download/v0.1.0/PureVoice-v0.1.0.zip) from Releases (not the automatically generated archive); open `chrome://extensions`, enable Developer mode, and click **Load unpacked**. Pick the `extension` directory containing `manifest.json`. Pin the extension, play an authorized audio source in a normal web tab, then open the popup and select **Start voice focus**. Use the strength slider and profile for adjustment, and **Restore original audio** to stop capture completely. The active tab stream can continue across navigations until stopped or the tab closes.

Only local preferences are stored. There is no remote service and there are no runtime dependencies. See [PRIVACY.md](PRIVACY.md).

**Develop:** Extract the complete source ZIP first, then run `npm test` using Node.js 20+. The current tests use synthetic signals and mock Chrome APIs; real Chrome/YouTube integration testing is still pending. The roadmap includes evaluation of suitably licensed, offline AI source-separation models, but no model is shipped in this release.

Licensed under MIT. Contributions and bug reports welcome.
