# VisionAC 1.0.0 doğrulama raporu

JAR SHA-256 `03d7ceb049b32c0b2ef0dc3fed84f36807ff2b29d4d5bcee5f0b29360c56225b`

Maven 3.9.9, JDK 21 ve Java 8 hedefiyle derleme başarılı oldu. JAR sınıf sürümü 52. Paket içindeki komut, ayar ve mesaj dosyaları proje kaynaklarıyla aynı.

## Birim testleri

29 test geçti. Hata, başarısız veya atlanan test yok. Test senaryoları kurgusal verilerle çalışır. Yanlış alarm oranı ya da gerçek hile yakalama yüzdesi ölçülmedi.

- `alertCooldownIndependent`
- `angularAnomalyAndPreviousRotation`
- `ascendingFlight`
- `autoRequiresIndependentChecksAndPackets`
- `cancelledOrLateFallEvent`
- `descriptor`
- `disabledFallDamage`
- `discontinuity`
- `distinctAttacksSeparatedByMovement`
- `durationValidation`
- `hover`
- `increasedWalkAttribute`
- `invalidConfigRejected`
- `manualReviewByDefault`
- `multiTargetNeedsDistinctTargetsInOneMovementInterval`
- `networkStall`
- `noFallEvidence`
- `normalSprintAndJumps`
- `packetBatchingDoesNotLookLikeSpeed`
- `packetFreshnessAndCorrelation`
- `pointsExpire`
- `reachUsesEdge`
- `replacementIsLiteral`
- `shortFall`
- `sustainedSpeed`
- `targetRewindAndExpiry`
- `timedFreezePersistsAndExpires`
- `timer`
- `uuidBanAndRemovalSurviveRestart`

## Spigot sürümleri

Her satırda aynı eklenti JAR'ı, ilgili Spigot API'nin JavaPluginLoader ve SimplePluginManager sınıflarıyla yüklendi. Sunucu, dünya, envanter, kayıt defterleri ve oyuncular simüle edildi. PacketEvents kurulu olmadan açılış, durum, yeniden yükleme, yetkisiz ban girişimi, hız sinyali, otomatik cezanın kapalı kalması, dondurma, komut engeli, serbest bırakma, ban, giriş engeli, yasağın kaldırılması ve kapanış denendi.

Statik denetim, doğrudan başvurulan Bukkit metot ve alanlarının imzalarını sınıf dosyalarında arar. Yansıma ile seçilen özellikleri, gerçek paket zamanlamasını ve sunucuya özel yamaları kapsamaz. Tam Minecraft sunucusu, canlı Paper, ViaVersion, Floodgate veya gerçek oyuncu bağlantısı çalıştırılmadı.

| Spigot API | Depo sürümü | Statik başvuru | Simülasyon |
| --- | --- | --- | --- |
| 1.16.5 | 1.16.5-R0.1-20210611.041013-99 | 179/179 | Geçti |
| 1.17 | 1.17-R0.1-20210706.122143-68 | 179/179 | Geçti |
| 1.17.1 | 1.17.1-R0.1-20211121.234319-104 | 179/179 | Geçti |
| 1.18 | 1.18-R0.1-20211210.131639-28 | 179/179 | Geçti |
| 1.18.1 | 1.18.1-R0.1-20220228.150432-81 | 179/179 | Geçti |
| 1.18.2 | 1.18.2-R0.1-20220607.160742-53 | 179/179 | Geçti |
| 1.19 | 1.19-R0.1-20220725.090125-47 | 179/179 | Geçti |
| 1.19.1 | 1.19.1-R0.1-20220804.104059-10 | 179/179 | Geçti |
| 1.19.2 | 1.19.2-R0.1-20221207.161214-43 | 179/179 | Geçti |
| 1.19.3 | 1.19.3-R0.1-20230314.163538-56 | 179/179 | Geçti |
| 1.19.4 | 1.19.4-R0.1-20230607.155743-88 | 179/179 | Geçti |
| 1.20 | 1.20-R0.1-20230612.113428-32 | 179/179 | Geçti |
| 1.20.1 | 1.20.1-R0.1-20230921.163938-66 | 179/179 | Geçti |
| 1.20.2 | 1.20.2-R0.1-20231205.164257-71 | 179/179 | Geçti |
| 1.20.3 | 1.20.3-R0.1-20231207.085553-9 | 179/179 | Geçti |
| 1.20.4 | 1.20.4-R0.1-20240423.152506-123 | 179/179 | Geçti |
| 1.20.5 | 1.20.5-R0.1-20240429.101539-37 | 179/179 | Geçti |
| 1.20.6 | 1.20.6-R0.1-20240613.150924-57 | 179/179 | Geçti |
| 1.21 | 1.21-R0.1-20240807.214924-87 | 179/179 | Geçti |
| 1.21.1 | 1.21.1-R0.1-20241022.152140-54 | 179/179 | Geçti |
| 1.21.2 | 1.21.2-R0.1-20241023.084343-5 | 179/179 | Geçti |
| 1.21.3 | 1.21.3-R0.1-20241203.162251-46 | 179/179 | Geçti |
| 1.21.4 | 1.21.4-R0.1-20250325.160956-56 | 179/179 | Geçti |
| 1.21.5 | 1.21.5-R0.1-20250617.151721-44 | 179/179 | Geçti |
| 1.21.6 | 1.21.6-R0.1-20250630.141818-13 | 179/179 | Geçti |
| 1.21.7 | 1.21.7-R0.1-20250714.093637-4 | 179/179 | Geçti |
| 1.21.8 | 1.21.8-R0.1-20250930.150928-11 | 179/179 | Geçti |
| 1.21.9 | 1.21.9-R0.1-20251007.103132-3 | 179/179 | Geçti |
| 1.21.10 | 1.21.10-R0.1-20251209.161938-19 | 179/179 | Geçti |
| 1.21.11 | 1.21.11-R0.1-20251231.154832-9 | 179/179 | Geçti |

## PacketEvents

Beş API ile Spigot 2.15.1 dağıtımında doğrudan metot ve alan başvuruları incelendi. Ağ trafiği üzerinde bir entegrasyon denemesi yapılmadı.

```text
peapi2.11.2.jar  refs=23 errors=0
peapi2.12.0.jar  refs=23 errors=0
peapi2.13.0.jar  refs=23 errors=0
peapi2.14.0.jar  refs=23 errors=0
peapi2.15.1.jar  refs=23 errors=0
packetevents-release.jar  refs=23 errors=0
```

## Yeniden çalıştırma

Proje dizininde `mvn clean package` komutu JUnit testlerini ve derlemeyi çalıştırır. Ek testler için JDK 21, Spigot API 1.16.5 shaded JAR, sınanacak shaded API dosyaları ve ASM 9.8 kullanılır. Örnek Linux komutlarında bağımlılıkların deps dizininde bulunduğu varsayılır. Windows'ta sınıf yolu ayıracı noktalı virgüldür.

```bash
mkdir -p test-bin
javac -d test-bin -cp deps/1.16.5.jar test-tools/Smoke.java
javac -d test-bin -cp deps/asm.jar test-tools/ApiMatrix.java
java -cp test-bin:deps/asm.jar ApiMatrix target/VisionAC-1.0.0.jar deps/1.*.jar deps/peapi*.jar
for f in deps/1.*.jar
do
  java -Dapi="$(basename "$f" .jar)" -cp "test-bin:$f" Smoke target/VisionAC-1.0.0.jar || exit 1
done
```
