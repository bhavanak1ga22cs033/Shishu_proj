# Shishu-Sneh

Shishu-Sneh is an Android Studio project for a baby's first year healthcare guide.

## What the app includes

- Kotlin + Jetpack Compose UI.
- Baby profile with date of birth, village or area, and preferred language.
- Six-month starter growth chart using MPAndroidChart inside Compose.
- Monthly weight and height entry stored locally in Room.
- Immunization calendar generated automatically from date of birth.
- WorkManager reminders for future vaccine due dates, including Polio drops.
- Feeding guide for exclusive breastfeeding, return-to-work support, and nutrition.
- Development milestone checklist with yes/no tracking.

## How to run

1. Open this folder in Android Studio.
2. Let Gradle sync and download dependencies.
3. Run the `app` configuration on an emulator or Android phone.
4. On Android 13+, allow notifications so vaccine reminders can appear.

## GitHub upload notes

Push the project root folder, not only the `app` folder. The project root is the folder that contains `settings.gradle`, `build.gradle`, `gradlew`, `gradlew.bat`, and the `app` directory.

Do not upload generated folders such as `.gradle`, `.idea`, `.kotlin`, `build`, `app/build`, or `local.properties`. They are ignored by `.gitignore`.

Useful commands from the project root:

```bash
git init
git add .
git commit -m "Initial Shishu-Sneh Android app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

## Technical stack

- Kotlin Android app
- Jetpack Compose for the UI
- Room database for private local baby records
- WorkManager for scheduled vaccination alerts
- MPAndroidChart for growth trend visualization

## Student success criteria mapping

- Growth chart shows six months of clear progress on first launch.
- Saving a baby profile generates vaccine dates from the baby's date of birth.
- Future vaccine reminders are automatically scheduled with WorkManager.
- UI uses soft colors, simple language, and mother-friendly flows.
