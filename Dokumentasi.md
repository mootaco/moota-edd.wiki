#### Minimum Requirements

- PHP version: `5.6.0`

#### Instalasi

Plugin `moota-edd` merupakan extension (tambahan fungsionalitas)  
untuk plugin [Easy Digital Downloads](https://wordpress.org/plugins/easy-digital-downloads/).

Baik `Easy Digital Downloads` maupun `moota-edd` merupakan plugin Wordpress,  
sehingga ada dua cara untuk instalasi plugin ini:

  1. Download & Extract
      - Unduh versi terbaru file `moota-edd.zip` [disini](https://github.com/mootaco/moota-edd/releases/latest)
      - Extract menggunakan ZIP Extractor pilihan anda
      - Hasil extract merupakan folder dengan nama: `moota-edd`
      - Salin (copy) folder ini ke folder `/wp-content/plugins` pada folder  
        teratas instalasi Wordpress anda.
      - [Konfigurasi](#konfigurasi) plugin ini ada didalam konfigurasi 
        Plugin Easy Digital Downloads

  2. Melalui Wordpress Plugins Marketplace
      - Belum di-publish, menyusul

#### Konfigurasi
  1. Di sidebar pada `wp-admin` anda, cari menu `Downloads > Settings`,  
     lalu masuk ke halaman tersebut.  
     ![Easy Digital Downloads Setting di sidebar menu](https://i.imgur.com/EqCkV2X.png)

  2. Buka tab: `Payment Gateways`  
     ![tab: Payment Gateways](https://i.imgur.com/lxlPDK5.png)

  3. Tepat dibawah tab `Payment Gateways`, anda akan melihat minimal tiga  
     section:

        - General
        - Paypal Standard (akan selalu muncul, walaupun belum di-enable)
        - MootaPay (akan selalu muncul, walaupun belum di-enable)  

     masuk ke section `MootaPay`  
     ![section: MootaPay](https://i.imgur.com/pYVyfIv.png)
  4. Anda hanya perlu mengisi `*Api Key`, dan API Key ini dapat anda dapatkan  
     di url berikut: https://app.moota.co/settings?tab=api  
     ![settings: MootaPay](https://i.imgur.com/Z4Dr3wK.png)

---

#### Penjelasan
Saat ini Plugin Moota EDD hanya dapat meng-handle ketika ada transaksi  
keuangan baru pada sistem Moota (Push Notification), tetapi untuk kedepannya  
akan ada penambahan berbagai fitur lainnya.
