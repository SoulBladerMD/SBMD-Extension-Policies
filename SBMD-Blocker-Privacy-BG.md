# Политика за поверителност — SBMD Blocker

В сила от: 27 август 2026 г.

SBMD Blocker е Manifest V3 Chrome разширение на SBMD / SoulBladerMD.

## Данни, обработвани от разширението

За content blocking и потребителските контроли разширението може да обработва локално:

- URL и domain на активния или новоотворен tab;
- домейни, записани в site profiles и popup allowlist;
- page elements и CSS selectors за cosmetic filtering или ръчно стартиран picker/zapper;
- скорошно време на user gestures за различаване на поискан прозорец от нежелан popup;
- URL на блокирани popup-и и локални session броячи;
- настройки, custom filters, subscriptions и компилирани filter caches.

## Съхранение и изтриване

Настройките, site profiles, custom filters, subscription caches и общият popup брояч се пазят в локалния Chrome профил. Скорошните popup събития са в Chrome session storage. Данните остават до премахване, изчистване или деинсталиране. SBMD не получава дистанционно копие.

## Filter subscriptions

При update на включен built-in или custom filter list разширението прави директна HTTPS заявка към доставчика с `credentials: omit`. Доставчикът може да получи нормални connection metadata като IP адрес, user agent и време на заявката. Заявката не съдържа browsing history или site profiles.

Списъците се третират като данни и се парсват локално до ограничен набор Manifest V3 DNR правила и безопасни cosmetic selectors. Remote JavaScript, scriptlets, procedural правила, executable redirects, CSS `url()`/`@import` и неподдържани команди не се изпълняват.

## Споделяне и продажба

SBMD не продава, отдава или споделя browsing данни и не ги използва за реклама, профилиране, кредитоспособност или несвързани цели. Няма analytics или telemetry SDK и човек от SBMD няма достъп до browsing данните.

При доброволно отваряне на support линка браузърът посещава PayPal и важи политиката на PayPal; към линка не се добавят browsing или extension данни.

## Limited Use

Информацията от Chrome APIs се използва само за предоставяне и подобряване на единствената потребителска цел. Тя не се прехвърля освен когато е необходимо за функцията, законово задължение, сигурност или позволено прехвърляне на активи; не се използва за персонализирана реклама и не се предоставя за човешко четене.

## Контакт

Въпроси могат да бъдат изпратени през Chrome Web Store support канала или на https://github.com/SoulBladerMD.

