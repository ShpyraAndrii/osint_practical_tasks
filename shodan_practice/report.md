# Звіт: практичне завдання Shodan

**Мета:** познайомитися з Shodan CLI — пошуковою системою для пристроїв, підключених до інтернету.
**Середовище:** Kali Linux (VM), Python venv, shodan 1.31.0. **Ціль:** `softserveinc.com` (із завдання).

## Що я зробив

1. **Встановлення у віртуальному середовищі:**
   ```bash
   python3 -m venv my_shodan_env
   source my_shodan_env/bin/activate
   pip install shodan
   ```
2. **Ініціалізація API-ключем:** `shodan init <api_key>` → `Successfully initialized`. Ключ на скриншоті замальований, бо це секрет.
3. **Підрахунок результатів:** `shodan count apache` → **13 549 533** пристроїв з Apache.
4. **Перевірка кредитів:** `shodan info` → 0 query credits, 0 scan credits (безкоштовний акаунт).
5. **Статистика з фільтром:** `shodan stats http.html:Apache google.com` → топ країн (US 163, FR 54, DE 51) та організацій (Hetzner, OVH, Amazon).
6. **Порти сайту цілі:** знайшов IP через `ping -c 2 softserveinc.com`, далі `shodan stats --facets port net:<ip>`.

![Встановлення](screenshots/Screenshot%202026-12-20%20at%2000.50.48.png)
![Ініціалізація](screenshots/Screenshot%202026-12-20%20at%2000.57.04.png)
![count](screenshots/Screenshot%202026-12-20%20at%2000.59.33.png)
![info](screenshots/Screenshot%202026-12-20%20at%2001.00.06.png)
![stats](screenshots/Screenshot%202026-12-20%20at%2001.01.47.png)
![Порти](screenshots/Screenshot%202026-12-20%20at%2001.06.55.png)

## Результати

На IP сайту Shodan показав відкриті порти: **25** (SMTP), **43** (WHOIS), **80/81–84/88** (HTTP), **135** (MS RPC), **443** (HTTPS).
Така кількість HTTP-портів, імовірно, означає, що сайт стоїть за CDN/WAF, а не на окремому сервері.

## Проблеми та рішення

| Проблема | Рішення |
| --- | --- |
| `shodan: command not found` | активувати venv: `source my_shodan_env/bin/activate` |
| `No such option: -f` | правильно `--facets` (два дефіси) |

## Висновки

- Shodan сам сканує інтернет, тому я отримую дані про порти та сервіси, не надсилаючи трафік на ціль. Це пасивна розвідка.
- Безкоштовний акаунт має обмеження (0 кредитів), але базові `count` і `stats` працюють.
- API-ключ — це секрет: не можна показувати його на скриншотах чи комітити в git.
