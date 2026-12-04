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

3. Final Consistency Fix
Prompt:
- Проаналізуй код діаграми та spec.md на правильність і полагодь те, що неправильно. Потім узгодь усі файли (README, spec, diagram, prompt, DEFENSE) з виправленнями.
Outcome:
- Прибрано похідний атрибут Order.total_amount (порушення 3NF); суму замовлення обчислюють з OrderItem.
- Повністю описано зв'язок Order — Payment (1:0..1) і прибрано слово «completed», якого не було в діаграмі.
- Додано атрибути з типами до spec.md, кратності для Order — Set, бізнес-правило для Address — Order; виправлено одруківку «Entites».
- Аліаси Set та Order у діаграмі замінено на lego_set і customer_order, щоб уникнути збігу з ключовими словами SQL.
- Оновлено README.md
