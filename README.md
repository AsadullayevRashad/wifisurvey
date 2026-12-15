# Wi-Fi Survey (Android)

Zebra (Android 8+) terminalda Wi-Fi siqnalını gəzərək ölçən, plan üzərində heatmap çəkən və zəif yerlərdə siqnal verən proqram.

## APK-nı qurmaq (bir dəfəlik, kompüterdə)
1. Android Studio qurun (pulsuzdur).
2. File > Open ile bu `WifiSurvey` qovluğunu açın. Gradle sinxronizasiyası bitsin (internet lazımdır).
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. APK `app/build/outputs/apk/debug/app-debug.apk` yolunda olacaq.
5. APK-nı terminallara kopyalayıb quraşdırın (USB, fayl paylaşımı və ya MDM/StageNow ilə). Zebra-da "naməlum mənbələr" icazəsi lazım ola bilər.

## İstifadə
1. Proqramı açın, Məkan (Location) icazəsini verin. Android Wi-Fi məlumatını yalnız bu icazə ilə verir.
2. Plan seç: binanın çertyoj şəklini (PNG/JPG) seçin.
3. Gəzintiyə başla basın, sonra planda dayandığınız yerə toxunun (başlanğıc).
4. Gəzin. İstiqamət dəyişəndə və ya dayananda planda olduğunuz yerə toxunun. İki toxunuş arasındakı ölçmələr düz xətt boyunca paylanır. Hər saniyə bir ölçmə alınır.
5. Siqnal "Zəif hədd"-dən aşağı düşəndə terminal vibrasiya və səs verir, yuxarıdakı panel qırmızı olur.
6. AP dəyişəndə planda "R" (roaming), bağlantı qopanda "X" işarəsi qoyulur.
7. Dayan, sonra Nəticə: xülasə, AP-lər üzrə statistika, zəif nöqtələr. "Göndər / saxla" heatmap şəklini (Qalereya > WifiSurvey), CSV və hesabatı saxlayır və mətn hesabatı paylaşır.

## Qeydlər
- Ölçmələr proqram açıq olduğu müddətdə yaddaşda saxlanır. Proqramı bağlamazdan əvvəl nəticəni saxlayın.
- Siqnal terminalın özünün aldığı siqnaldır (real istifadəçi təcrübəsi), ona görə hər model üçün ayrıca ölçmək daha dəqiqdir.
- Plan miqyası daxil edilmir: ölçülər faizlə (planın eni və hündürlüyünə nisbətdə) verilir.
