# icons-ai — Android Wrapper

## Konfiguracja
- **URL:** https://icons.relume.ai/
- **Pakiet:** com.example.app
- **Wersja:** 1.0.0 (code: 1)
- **compileSdk:** 34 | **targetSdk:** 34 | **minSdk:** 26

## Szybki start

### GitHub Actions (zalecane)
1. Wrzuć ten folder na GitHub (jako nowe repo lub istniejące).
2. Zakładka **Actions** → poczekaj na build (~2 min).
3. Pobierz **app-release.apk** z sekcji Artifacts.
4. Zainstaluj na telefonie (USB lub wyślij plik).

### Android Studio
1. **File → Open** → wskaż ten folder.
2. Poczekaj na synchronizację Gradle.
3. **Build → Generate Signed Bundle / APK** → wybierz APK → podpisz.
4. Plik `.apk` w: `app/build/outputs/apk/release/`

## Ważne
- Plik `gradle-wrapper.jar` jest wymagany — bez niego build zawiedzie.
  Jeśli go nie ma, uruchom: `gradle wrapper --gradle-version 8.7`
- Folder `.github/` zaczyna się od kropki — Windows go ukrywa.
  Użyj 7-Zip lub dodaj ręcznie na GitHub.

## Wersje (zamrożone)
- Android Gradle Plugin: 8.5.0
- Kotlin: 2.0.0
- Gradle: 8.7
- androidx.core: 1.12.0
