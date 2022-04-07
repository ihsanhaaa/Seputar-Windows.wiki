# File yg harus didownload :

1. Download SDK Flutter, link download https://docs.flutter.dev/get-started/install

2. Download Command Line Tools, link download https://developer.android.com/studio?hl=id&gclid=CjwKCAjw9LSSBhBsEiwAKtf0nyDor4h6F4Pi8cEK2gDfVz32o8UlWNEl3s8r0tFhs7orgT6t-zKBWRoCcBEQAvD_BwE&gclsrc=aw.ds

3. Download Open JDK, link download https://adoptium.net/temurin/releases/

4. Download Visual Studio Code, link download https://code.visualstudio.com/download

# Konfigurasi Directory File :

1. Buat folder `**Android **`di partisi C:

2. Buat folder `**sdk **`di dalam folder `Android`

3. Buat folder `**cmdline-tools/latest**` didalam folder `sdk`

4. Ekstrak **`SDK Flutter`** ke folder Android

5. Ekstrak `**Command Line Tools**` ke dalam folder **`latest `**


# Setting Environment, Flutter dan SDK :

## 1. Set system environtment variable

   Buka CMD lalu ketik :

   a. `setx ANDROID_HOME C:\Android`

   b. `setx Path C:\Android\flutter\bin;C:\Android\sdk\cmdline-tools\latest\bin`

   Close CMD

## 2. Instal Open JDK

   a. Buka CMD

   b. Ketik `java -version` 

      kemudian enter (untuk melihat versi java yg sudah terinstal)


## Untuk step 3-9 Pastikan PC/Laptop terkoneksi ke internet...!! 

3. Ketik `sdkmanager “platform-tools”`

4. Ketik `sdkmanager “platforms;android-30”`

5. Ketik `sdkmanager “build-tools;30.0.0”`

6. Ketik `sdkmanager --licenses`

7. Ketik `flutter doctor --android-licenses`

8. Ketik `flutter doctor` untuk mengecek konfigurasi

9. Instal VS Code

   a. Instal Extension Flutter dan Dart

10. Selesai


Sumber:

https://www.youtube.com/watch?v=SE4s8ewcL0I


