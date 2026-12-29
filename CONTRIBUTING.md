# Contributing to Aegis Mirror

[Project overview](README.md) · [Android guide](apps/android/README.md) · [Open issues](https://github.com/rafia22110/aegis-private/issues)

Issues and pull requests are welcome in English or Hebrew. You can contribute documentation, translations, accessibility feedback or a failing test without configuring an Android device.

## Start with a reproducible case

Include the commit or version, operating system or Android API level, steps, expected result and actual result. State whether you used a unit test, an emulator or a physical device. A timeout is an observation, not proof of blocking.

For example: “At 200% font size on an API 35 emulator in Hebrew, the last word of the action label is clipped. At 100% it is readable.” A cropped screenshot with synthetic data helps. For a major change to permissions, routing or storage, discuss scope and recovery in an issue first.

## Submit a change

1. Fork [the public repository](https://github.com/rafia22110/aegis-private), clone your fork and create a branch from the latest `main`, for example `git switch -c docs/clarify-self-test`.
2. Keep the change focused. Update the relevant test or guide and run the checks for the files you changed.
3. Push to your fork and open a pull request against `rafia22110/aegis-private:main`. Describe the behavior before and after, list the commands you ran and note any checks you skipped. Link the issue if there is one.

## Pick the relevant checks

Run commands from the repository root. For documentation-only changes, preview the Markdown, check links and run `git diff --check`. No phone is required.

### Policy, storage and web

Use Python 3.12 in a virtual environment. Pillow is needed to decode the actual web image assets.

```sh
python -m unittest discover -s tests/engine -p 'test_*.py' -v
python -m unittest discover -s tests/storage -p 'test_*.py' -v
python -m unittest discover -s tests/web -p 'test_*.py' -v
python -m pip install Pillow==11.3.0
python scripts/verify_web_build.py
```

### Android

Follow the [toolchain guide](apps/android/README.md). Use Gradle 8.11.1 with JDK 17. Run the debug build, unit tests and lint together:

```sh
gradle -p apps/android --no-daemon :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
```

For behavior changes, use a disposable emulator, an endpoint you control and synthetic data. Explain what changes on cancellation or loss of permission. Report a working build separately from evidence of filtering. Never ask someone to disable a critical connection to reproduce a bug.

## Protect private information

Issues, pull requests and CI logs are public. Keep signing material, tokens, environment files, device identifiers, real databases, traffic captures and personal data out of them. Replace addresses, package names and logs with synthetic examples. If a report involves sensitive information, request a private contact method without posting the details.

## License and attribution

Submit only contributions you are entitled to share under the project's [MIT license](LICENSE). You retain copyright in your own work. Preserve existing notices and identify the origin and license of third-party material. Do not include code or assets if their redistribution terms are unclear.

## תרומה בעברית

אפשר לפתוח דיווח או בקשת משיכה בעברית. ציינו גרסה, סביבת הרצה, צעדי שחזור, מה ציפיתם שיקרה ומה קרה בפועל. לתיקון תיעוד מספיק לבדוק את התצוגה והקישורים. אין צורך להתקין דבר בטלפון. השתמשו בנתונים בדויים בלבד ושמרו על תנאי [רישיון MIT](LICENSE).
