# Etnografik globus / Этнографический глобус

Jahon xalqlarining interaktiv etnografik globusi — o'rnatiladigan veb-ilova (PWA).
Интерактивный этнографический глобус народов мира — устанавливаемое веб-приложение (PWA).

Muallif / Автор: T.G'. Babaraximov

## Fayllar / Файлы

- `globe.html` — globusning o'zi / сам глобус
- `index.html` — ilova qobig'i / оболочка приложения
- `manifest.webmanifest` — ilova nomi va ikonkasi / название и иконка
- `sw.js` — internetsiz ishlash / работа без интернета
- `icons/` — ikonkalar / иконки

## O'rnatish / Установка

- **Android:** Chrome → ⋮ → «Ilovani o'rnatish» / «Установить приложение»
- **iPhone / iPad:** Safari → «Ulashish» / «Поделиться» → «Bosh ekranga» / «На экран „Домой“»
- **Windows / Mac:** Edge yoki Chrome → manzil satridagi o'rnatish belgisi / значок установки в адресной строке

## Yangilash / Обновление

`globe.html` yangilanganda `sw.js` dagi `VERSION` raqamini o'zgartiring (masalan, `globus-v38-1` → `globus-v38-2`).
При обновлении `globe.html` измените номер `VERSION` в `sw.js`.
