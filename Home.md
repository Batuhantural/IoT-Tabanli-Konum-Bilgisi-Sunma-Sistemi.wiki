**IoT Tabanlı Konum Bilgisi Sunma Sistemi**

***

**Proje Özeti**
IoT Tabanlı Konum Bilgisi Sunma Sistemi, denizlerde uzun süre görev yapan gemilerin konumunu ve hareketini hassas bir şekilde takip etmek için geliştirilmiş projedir. Sistem, GPS modülünden alınan verilerin ayıklanarak enlem ve boylam şeklindeki konum bilgilerinin MQTT haberleşme protokolü kullanılarak, protokole üye olan abonelere konum bilgilerinin aktarımı ve bu bilgilerin bir dosyaya kaydedilmesi şeklinde açıklanabilir. Günümüzde teknoloji alanında yaşanan büyük gelişmeler ile denizlerde görev yapan gemilerin güvenlik ihtiyaçlarının daha da artmasına neden oldu. IoT tabanlı konum bilgisi sunma sistemi ile oluşan bu ihtiyacın karşılanması amaçlanmaktadır. Bu sistem gemilerin gerçek zamanlı olarak izlenebilmesini sağlar ve güvenlik açıklarının erken tespit edilmesine yardımcı olur. Bu sayede, gemilerin riskleri önceden tespit edilebilir ve gerektiğinde müdahale edilebilir.

***

**Sistem Donanımı**

***
[Raspberry Pi 4 Model B](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#raspberry-pi-4-model-b)

***
Proje kapsamında kullanılacak olan Raspberry Pi 4 Model B, Raspberry Pi tarafından geliştirilen ve üretilen bir tek kartlı bilgisayardır. Broadcom BCM2711, dört çekirdekli ARM Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz işlemci, 2GB, 4GB veya 8GB LPDDR4-3200 SDRAM, 2.4 GHz ve 5.0 GHz IEEE 802.11ac kablosuz, Bluetooth 5.0, BLE desteği, Gigabit Ethernet, iki adet USB 3.0 bağlantı noktası, iki adet USB 2.0 bağlantı noktası, iki adet micro-HDMI bağlantı noktası (desteklenen maksimum çözünürlük: 4Kp60), 2 adet MicroSD kart yuvası, 3.5mm ses jakı, MIPI DSI ekran bağlantı noktası, MIPI CSI kamera bağlantı noktası, 4 pol pinli stereo ses ve kompozit video çıkışı, 5V DC via USB-C konektör (minimum 3A) veya GPIO başlığından besleme (minimum 3A), 40-pin GPIO başlığı (BCM GPIO işlevleri, I2C, SPI, UART, PCM, PWM), 56 mm x 88 mm x 19.5 mm boyutlarında, 46 g ağırlığa sahiptir.

![](https://github.com/Batuhantural/IoT-Tabanli-Konum-Bilgisi-Sunma-Sistemi/assets/130915222/86609e1a-3d08-4451-b31c-00a2b8585bc0)

***
[NEO-6 GPS Modülü](https://content.u-blox.com/sites/default/files/products/documents/NEO-6_DataSheet_%28GPS.G6-HW-09005%29.pdf)

***

GY-GPS6MU2 GPS modülü, Arduino, Raspberry Pi ve diğer mikro kontrolörlerle kullanılabilecek uygun bir modüldür. Modülün küçük boyutları, düşük güç tüketimi ve yüksek hassasiyeti, özellikle dronlar, araç takibi, navigasyon sistemleri, hava koşulları istasyonları ve diğer benzer uygulamalar için idealdir.

![](https://github.com/Batuhantural/IoT-Tabanli-Konum-Bilgisi-Sunma-Sistemi/assets/130915222/e4107ee9-f2cd-43a1-8c1a-96a0d06e3e0e)


**IoT Tabanlı Konum Bilgisi Sunma Sistemi Blok Diyagramı**

***
![](https://github.com/Batuhantural/IoT-Tabanli-Konum-Bilgisi-Sunma-Sistemi/assets/130915222/f2105624-5761-4193-8ee2-c0deb44e1ef7)




























