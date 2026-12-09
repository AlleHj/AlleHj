# 👋 Hej där! Jag är Alexander (AlleHj)

Välkommen till min utvecklarprofil. Jag är en hemautomations-entusiast som bygger skräddarsydda integrationer och verktyg för **Home Assistant**.

Mitt fokus ligger på att göra det smarta hemmet mer stabilt, energieffektivt och anpassat för nordiska förhållanden.

---

## 🚦 Integration Status Dashboard

Här kan du se realtidsstatus för mina integrationer. Alla projekt testas automatiskt mot både nuvarande och kommande versioner av Home Assistant för att garantera stabilitet.
<!-- START_TABLE -->
**[⚙️ Gå till Centralstyrning (ha-workflows)](https://github.com/AlleHj/ha-workflows)**

| Projekt | CI/CD (Current) | Test Next (Dev) |
| :--- | :---: | :---: |
| **[elnat_effekttoppar](https://github.com/AlleHj/elnat_effekttoppar)** | [![CI](https://github.com/AlleHj/elnat_effekttoppar/actions/workflows/ci.yaml/badge.svg)](https://github.com/AlleHj/elnat_effekttoppar/actions) | [![Next](https://github.com/AlleHj/elnat_effekttoppar/actions/workflows/next.yaml/badge.svg)](https://github.com/AlleHj/elnat_effekttoppar/actions) |
| **[elpris-kvart](https://github.com/AlleHj/elpris-kvart)** | [![CI](https://github.com/AlleHj/elpris-kvart/actions/workflows/ci.yaml/badge.svg)](https://github.com/AlleHj/elpris-kvart/actions) | [![Next](https://github.com/AlleHj/elpris-kvart/actions/workflows/next.yaml/badge.svg)](https://github.com/AlleHj/elpris-kvart/actions) |
| **[frame_art_calendar](https://github.com/AlleHj/frame_art_calendar)** | [![CI](https://github.com/AlleHj/frame_art_calendar/actions/workflows/ci.yaml/badge.svg)](https://github.com/AlleHj/frame_art_calendar/actions) | [![Next](https://github.com/AlleHj/frame_art_calendar/actions/workflows/next.yaml/badge.svg)](https://github.com/AlleHj/frame_art_calendar/actions) |
| **[knx_doubleclick](https://github.com/AlleHj/knx_doubleclick)** | [![CI](https://github.com/AlleHj/knx_doubleclick/actions/workflows/ci.yaml/badge.svg)](https://github.com/AlleHj/knx_doubleclick/actions) | [![Next](https://github.com/AlleHj/knx_doubleclick/actions/workflows/next.yaml/badge.svg)](https://github.com/AlleHj/knx_doubleclick/actions) |
| **[linux_updates](https://github.com/AlleHj/linux_updates)** | [![CI](https://github.com/AlleHj/linux_updates/actions/workflows/ci.yaml/badge.svg)](https://github.com/AlleHj/linux_updates/actions) | [![Next](https://github.com/AlleHj/linux_updates/actions/workflows/next.yaml/badge.svg)](https://github.com/AlleHj/linux_updates/actions) |
| **[mail_agent](https://github.com/AlleHj/mail_agent)** | [![CI](https://github.com/AlleHj/mail_agent/actions/workflows/ci.yaml/badge.svg)](https://github.com/AlleHj/mail_agent/actions) | [![Next](https://github.com/AlleHj/mail_agent/actions/workflows/next.yaml/badge.svg)](https://github.com/AlleHj/mail_agent/actions) |
| **[nameday](https://github.com/AlleHj/nameday)** | [![CI](https://github.com/AlleHj/nameday/actions/workflows/ci.yaml/badge.svg)](https://github.com/AlleHj/nameday/actions) | [![Next](https://github.com/AlleHj/nameday/actions/workflows/next.yaml/badge.svg)](https://github.com/AlleHj/nameday/actions) |
| **[power_cost_tracker](https://github.com/AlleHj/power_cost_tracker)** | [![CI](https://github.com/AlleHj/power_cost_tracker/actions/workflows/ci.yaml/badge.svg)](https://github.com/AlleHj/power_cost_tracker/actions) | [![Next](https://github.com/AlleHj/power_cost_tracker/actions/workflows/next.yaml/badge.svg)](https://github.com/AlleHj/power_cost_tracker/actions) |
| **[smart_ev_charging](https://github.com/AlleHj/smart_ev_charging)** | [![CI](https://github.com/AlleHj/smart_ev_charging/actions/workflows/ci.yaml/badge.svg)](https://github.com/AlleHj/smart_ev_charging/actions) | [![Next](https://github.com/AlleHj/smart_ev_charging/actions/workflows/next.yaml/badge.svg)](https://github.com/AlleHj/smart_ev_charging/actions) |
| **[sonos_assistant](https://github.com/AlleHj/sonos_assistant)** | [![CI](https://github.com/AlleHj/sonos_assistant/actions/workflows/ci.yaml/badge.svg)](https://github.com/AlleHj/sonos_assistant/actions) | [![Next](https://github.com/AlleHj/sonos_assistant/actions/workflows/next.yaml/badge.svg)](https://github.com/AlleHj/sonos_assistant/actions) |
| **[varmegolv_kontroll](https://github.com/AlleHj/varmegolv_kontroll)** | [![CI](https://github.com/AlleHj/varmegolv_kontroll/actions/workflows/ci.yaml/badge.svg)](https://github.com/AlleHj/varmegolv_kontroll/actions) | [![Next](https://github.com/AlleHj/varmegolv_kontroll/actions/workflows/next.yaml/badge.svg)](https://github.com/AlleHj/varmegolv_kontroll/actions) |
<!-- END_TABLE -->

## 🛠️ Teknisk Stack & Arbetsflöde

För att hålla hög kvalitet använder jag en centraliserad hantering av alla mina repon.

* **Språk:** Python 🐍, YAML
* **Plattform:** Home Assistant (Custom Components)
* **Automation:** GitHub Actions (Matrix strategies)
* **Kvalitetskontroll:** Ruff (Linting), Pytest (Enhetstester), Hassfest (Validering)

> *Dessa repon underhålls automatiskt via [ha-workflows](https://github.com/AlleHj/ha-workflows), vilket säkerställer att alla projekt alltid har de senaste testerna och inställningarna.*

---

### Vill du använda mina integrationer?
De flesta av mina komponenter är redo att installeras via **HACS** (Home Assistant Community Store) som "Custom Repositories".

1. Gå till HACS i din Home Assistant.
2. Välj "Integrations" -> Meny (tre prickar) -> "Custom repositories".
3. Klistra in länken till något av projekten ovan (t.ex. `AlleHj/smart_ev_charging`).
4. Välj kategori **Integration** och klicka på **Add**.

---
*Generated with ❤️ by AlleHj's Automation Bots*
