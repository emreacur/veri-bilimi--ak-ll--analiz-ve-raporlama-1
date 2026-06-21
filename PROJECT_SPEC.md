# Uzmanlık Proje Tanımı

## Konu

veri bilimi: Akıllı Analiz ve Raporlama 1

## Problem ve Değer Önerisi

"veri bilimi" odağında çalışan bu uygulama, Kullanıcının yüklediği örnek verileri özetler, anomali adaylarını işaretler ve indirilebilir rapor üretir. Kullanıcı için teslim biçimi API olarak seçilmiştir; sonuçlar yerel örnek veriyle ölçülebilir biçimde üretilir.

## Uygulama Kapsamı

Bu dikey dilim; yerel veri toplama, doğrulama, kalıcı SQLite saklama, metrik üretimi ve operasyon dashboardunu uçtan uca çalıştırır. Bir sonraki geliştirme aşaması alanınıza özgü veri bağlayıcıları, rol tabanlı erişim, raporlama ve model entegrasyonu için bu sağlam çekirdeği genişletir.

## Teslimat Kontrol Listesi

- Çalışan web arayüzü ve sağlık uç noktası
- Doğrulamalı REST API
- Kalıcı veri katmanı
- Otomatik testler
- Güvenli `.gitignore` ve kurulum dokümantasyonu
