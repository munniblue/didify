# Didify: build the APK
Needs Rust, Android Studio (SDK + NDK, with ANDROID_HOME, NDK_HOME, JAVA_HOME set).

    cargo install tauri-cli --version "^2"
    rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android
    cargo tauri icon your-logo.png   # square PNG
    cargo tauri android init
    cargo tauri android build --apk --debug

