# Есеп · Esep

**[Веб-нұсқа · Open in browser](https://esep-calculator.vercel.app/) · [Android APK](https://github.com/Suleyman18987/Esep/releases/latest/download/Esep.apk) · [Web setup](web/README.md) · [Test report](web/QA.md)**

Есеп — қазақ және орыс тілдерінде жұмыс істейтін сегіз қаржы калькуляторы. Әр есептің формуласын қарап, бастапқы мәндерді өзгертіп, нәтижелерді салыстыруға болады. Тіркелу қажет емес.

## English

Esep is a bilingual set of eight financial calculators for Android and the web. Users can switch between Kazakh and Russian, inspect the formulas and try a worked example without creating an account. The web app works offline after the first visit. Amounts stay in the current tab.

**Try the interest calculator.** Open **Пайыздар** and choose **Мысал**. Compare a ₸100,000 deposit at 10% per year over two years. After switching modes, tap **Мысал** again.

| Mode | Interest earned | Final balance |
| --- | ---: | ---: |
| Жай · Simple | ₸20,000.00 | ₸120,000.00 |
| Күрделі · Compounded monthly | ₸22,039.10 | ₸122,039.10 |

The extra ₸2,039.10 comes from earning interest on earlier interest payments. These examples illustrate the formulas and do not represent a bank offer.

### Testing and contributions

Run the web calculation tests from the repository root with Node.js 18 or later.

```sh
cd web
node --test tests/engine.test.js
```

For a calculation issue, include the platform, language, calculator, sample inputs, expected result and actual result. Use fictional amounts. For a translation issue, include the current wording and a suggested correction. When changing a formula, add a regression test and check the same example on Android and the web.

## Русский

Финансовые калькуляторы для Android на русском и казахском языках. Работают офлайн, без регистрации.

## Установить приложение

**[Скачать Есеп для Android](https://github.com/Suleyman18987/Esep/releases/latest/download/Esep.apk)**

1. Откройте ссылку на Android-телефоне и скачайте `Esep.apk`.
2. Откройте скачанный файл. Если Android попросит, разрешите установку приложений из выбранного браузера или файлового менеджера.
3. Нажмите «Установить», затем «Открыть».

Нужен Android 7.0 или новее. Скачивание само по себе не устанавливает приложение. ZIP с исходниками для обычной установки не нужен. Это Android-приложение: на iPhone APK не устанавливается.

## Қазақша

**[Android үшін Есеп жүктеу](https://github.com/Suleyman18987/Esep/releases/latest/download/Esep.apk)**

`Esep.apk` файлын жүктеп, ашыңыз. Android сұраса, осы браузерден не файл менеджерінен орнатуға рұқсат беріңіз. «Орнату» түймесін басыңыз. Android 7.0 немесе жаңарақ нұсқасы қажет. Интернет пен тіркелгі қажет емес.

## Возможности

- Бюджет и распределение остатка 50/30/20.
- Накопления, простые и сложные проценты.
- Кредит, долговая нагрузка, доходность вложений.
- Упрощённое сравнение ставки с инфляцией и финансовая цель.
- Три интерфейса: Волна, Orbit и Prism. У каждого свой 3D-набор и три цветовых акцента.
- Формулы с обозначениями, разделители тысяч, встроенная или системная клавиатура.

![Три интерфейса](docs/images/Esep-2.4-families.jpg)

[Все девять сочетаний интерфейса и цвета](docs/images/Esep-2.4-nine-colors.jpg).

## Собрать из исходников

Откройте корневую папку в Android Studio. Используются JDK 17, Android SDK 35 и Gradle Wrapper. Создайте локальный `local.properties` с путём к вашему Android SDK либо выберите SDK в Android Studio.

```shell
./gradlew :app:assembleDebug
```

Windows: `gradlew.bat :app:assembleDebug`. Результат: `app/build/outputs/apk/debug/app-debug.apk`. Первый запуск сборки может загрузить зависимости.

## Условия расчётов

Кредит использует месячную ставку. Регулярные взносы в накоплениях — годовые, в конце года. Доли бюджета считаются от остатка. Сравнение ставки с инфляцией — упрощённая разница в процентных пунктах. Финансовая цель считает разовый вклад сегодня. Условия отмечены в интерфейсе.

## Автор и ресурсы

[Instagram · @solomon_19__](https://www.instagram.com/solomon_19__/) · [TikTok · @suleyman_0805](https://www.tiktok.com/@suleyman_0805)

Линейные служебные иконки: Lucide, ISC. Лицензия — в `licenses/` и ресурсах приложения. 3D-изображения включены в приложение и не требуют загрузки из сети.

## Веб-версия и iPhone

**[Открыть Есеп в браузере](https://esep-calculator.vercel.app/)** — на iPhone откройте в Safari → Поделиться → На экран «Домой».

В папке [web](web/README.md) находится PWA с теми же восемью калькуляторами, тремя интерфейсами и RU/KK. Работает без базы данных; после первой загрузки доступна офлайн. [Проверки](web/QA.md).

## License scope

The [MIT License](LICENSE) applies to the original Esep source code only. Images, 3D artwork, screenshots and branding are excluded. Third-party components, including Lucide icons, retain their own licenses. See [Lucide notices](web/assets/Lucide-LICENSE.txt).
