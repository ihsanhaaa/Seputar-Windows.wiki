1. Download Visual Studio Code
2. Download dan install SDK Flutter terlebih dahulu, bisa download di [Download Flutter](https://flutter.dev/docs/get-started/install)
3. Download [Gradle](https://gradle.org/releases/), pilih yang binary download.
4. Download [SDK Android Studio](https://developer.android.com/studio/releases/platform-tools)
5. Download [OpenJDK](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases), download file yang bertipe .ZIP
6. Download [scrcpy](https://github.com/Genymobile/scrcpy), dipilih sesuai OS masing-masing
7. Ekstrak semua file yang di download tadi, simpan dalam satu folder, disini saya membuat folder baru yang bernama `Android`
8. Untuk sdk-tools-windows dibuat folder baru, disini saya membaut folder yang bernama `sdk`
9. Untuk namanya folder hasil ekstrak tadi versinya dihapus, jadi tinggal nama aplikasi saja.
10. Jika sudah selesai di ekstrak, pindahkan ke `Local Disk C (System C)`.
11. Lalu buka `cmd`, kemudian ketikan perintah berikut:

> `setx JAVA_HOME "C:\Android\openjdk"`

> `setx ANDROID_HOME "C:\Android\sdk"`

> `setx ANDROID_SDK_ROOT "C:\Android\sdk"`

> `setx path "%path%;"C:\Android\openjdk\bin;C:\Android\sdk\tools\bin;C:\Android\sdk\platform-tools;C:\Android\gradle\bin;C:\Android\scrcpy"`

> `sdkmanager --sdk_root=%ANDROID_HOME% "platform-tools"`

> `sdkmanager --sdk_root=%ANDROID_HOME% "system-images;android-29;default;x86_64"`

> `sdkmanager --sdk_root=%ANDROID_HOME% "build-tools;29.0.1"`

> `sdkmanager --sdk_root=%ANDROID_HOME% "platforms;android-29"`

> `sdkmanager --licenses`


> `sdkmanager --sdk_root=${ANDROID_HOME} for linux`


Sumber:

https://www.youtube.com/watch?reload=9&v=wuJyMkc86MU&feature=youtu.be


