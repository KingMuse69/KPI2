AI interaction log

This is the list of all interactions with my AI that were used to assist me with this lab work.

1. Proof-Read
Prompt:
- Проаналізуй мій початковий опис домену онлайн-магазину LEGO (README.md та spec.md). Перевір, чи всі сутності мають мінімально необхідні атрибути, чи немає зайвих зв'язків та чи правильно виділено асоціативну сутність OrderItem.
Outcome:
- Підтверджено доцільність асоціативної сутності OrderItem, оскільки вона зберігає власні атрибути (quantity, unit_price) для фіксації історичної ціни набору.
- Виявлено незавершений зв'язок Order — Payment та відсутність секції Acceptance Criteria у spec.md.

2. Normalization & Consistency Audit
Prompt:
- Перевір узгодженість spec.md та diagram.puml: чи збігаються назви й типи всіх атрибутів, чи дотримано 3NF та чи немає фізичних зовнішніх ключів у діаграмі.
Outcome:
- Уніфіковано типи всіх ідентифікаторів (int).
- Додано критерії прийняття (3NF, відсутність DDL/FK, відповідність назв полів) до spec.md перед генерацією фінального рендеру diagram.png.
